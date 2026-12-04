---
title: "UvNVR"
published: 2026-10-20
draft: false
# 新项目统一放在 95 之上、110 之下：uvscope(105) → uvnvr(103) → molink(100)。
order: 103
description: "开源软件 NVR：ONVIF / RTSP 接入、计划录像、无缝回放、RTSP 转出，一套服务配一个 Web 界面。"
image: "images/uvnvr.webp"
status: "developing"
tags: ["C++", "NVR", "ONVIF", "libuvcpp"]
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Antruly/uvnvr"
---

面向中小规模摄像头部署的软件 NVR。一台服务做完全部：发现 ONVIF 摄像头、把每一路 RTSP 拉一次、扇出给多个浏览器客户端、按关键帧切 MPEG-TS 录像并用 SQLite 建索引、同时提供无缝回放和 RTSP 转出。

它替代的是那种「每台摄像头配一个专用录像机」的做法——多路摄像头共用一块磁盘、一套账号、一个时间轴。

## 媒体路径刻意不做转码

录像永远是 **stream copy**，不解码不重编码。这条约束决定了整个架构：

```
Browser (Vue 3)
   │ HTTPS / REST / WebSocket(MPEG-TS)
libuvcpp 1.x service
   ├─ HTTP/2、WebSocket、REST API、鉴权、审计
   ├─ RTSP server（转出）
   ├─ ONVIF discovery / client
   ├─ MediaCore：每路只拉一次 RTSP → 时间戳归一 → TS 封装
   │    ├─ LiveHub（压力大时丢到关键帧）
   │    ├─ RecordingSpool（可靠写，带背压）
   │    └─ Decoder tap（截图 / 移动侦测）
   └─ StorageCore：分段索引、环形缓冲、io_uring / uv_fs、LRU 缓存、预读
SQLite (WAL)
```

FFmpeg 只作为隔离子进程用于 RTSP 抓流、解封装、截图和可选的兼容性转码，**不链接进主程序**。

## 当前状态

已经可用的一档：首次初始化、ONVIF 发现与一键添加、通道树与主/子码流、凭据 AES-256-GCM 加密、1/4/8/16/32 分屏、计划与事件录像、回放时间轴与倍速、RTSP 转出、截图与移动侦测告警、SMTP 邮件通知、用户角色与审计日志、中英文界面、Windows / Linux / macOS 安装包。

ONVIF PullPoint 事件（移动 / 人员 / 篡改 / 越线）会映射成告警；海康 ISAPI、大华 CGI 作为没有 ONVIF 时的降级路径。最新的 v0.20.1 把 GB28181 的 SIP 信令接到 GM/T 0024 TLS 上，车牌识别也接在了 HyperLPR3 后面。

::github{repo="Antruly/uvnvr"}
