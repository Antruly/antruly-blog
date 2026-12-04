---
title: "moLink"
published: 2026-10-21
draft: false
# 与 uvp 生态同属「置顶档」的下沿：uvscope(105) → uvnvr(103) → molink(100)，
# 都高于原来的最高档 95（desk2onvif）。见 homeCarouselConfig.featuredProjectMinOrder。
order: 100
description: "跨平台远程桌面：C++ / libuvcpp 核心加三个平台的原生 WebView 壳层，浏览器就是客户端。桌面直连已完整，移动端与 TURN 兜底在二阶段。"
image: "images/molink.webp"
status: "developing"
tags: ["C++", "远程桌面", "libuvcpp", "跨平台"]
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Antruly/molink"
---

把一台机器的桌面搬到另一台机器上，这件事本身不新鲜。moLink 想换个做法：**客户端不是一个专门写的原生 App，而是一个浏览器。**

核心（`molink-core`）是 C++ 写的后台，负责抓屏、编码、输入注入和会话管理；界面是 React 写的网页，跑在三个平台各自的原生 WebView 壳层里。因为两边走的是同一套 HTTP / WebSocket 接口，所以「用壳层连」和「用浏览器连」看到的是同一个东西——远端机器不需要装两套客户端。

## 现在做到哪了

一阶段（桌面直连）已经完整：Linux、Windows、macOS 各有自己的抓屏、输入注入、光标和剪贴板后端。

| 平台 | 抓屏 | 输入 / 剪贴板 |
|---|---|---|
| Linux | X11 + XShm + XDamage | XTEST · XFixes |
| Linux（Wayland） | xdg-desktop-portal ScreenCast / PipeWire | RemoteDesktop 键鼠注入 |
| Windows | DXGI Desktop Duplication，Win7 x86 回退 GDI BitBlt | SendInput · CF_UNICODETEXT |
| macOS | CoreGraphics | CGEvent · NSPasteboard |

几个值得记的点：

- **自己的瓦片帧协议（MOLK）**：画面按瓦片切分，只传变化的块，增量帧 + 关键帧恢复，36 项协议测试。
- **zlib 压缩**：真实桌面实测从 94 Mbps 降到 7.4 Mbps。
- **AV1 大区域编码**：SVT-AV1（CPU）或 NVIDIA NVENC（GPU），逐矩形独立 intra。
- **HTTP/2 WebSocket（RFC 8441）**：和 h1、QUIC、TCP 并列，走同一套会话状态机。

传输层刻意做成了抽象：`session_controller` 只认一个 `session_transport` 接口，WebSocket、ICE/UDP 和 QUIC 各自实现它，鉴权、帧回放、输入和剪贴板逻辑只写一遍。

## 按设备 ID 连接

浏览器不能自己开 UDP，所以「按 ID 连接」由本机核心代理：先经 [moLink Server](/projects/molink-server/) 建一条中继会话保证秒开，同时后台用 libjuice 的 external-socket 模式在自己的 `uvcpp_udp` 上打 ICE 洞，成功后切到 P2P，失败就留在中继。

中继 / TURN 兜底、WebRTC、移动端属于二阶段，还没接。

::github{repo="Antruly/molink"}
