---
title: "moLink Server"
published: 2026-10-24
draft: false
order: 72
description: "moLink 的设备目录与自托管管理服务：设备注册、心跳、按 ID 互相发现，带 Web 管理控制台、账号权限和安全策略。"
image: "images/molink-server.webp"
status: "developing"
tags: ["C++", "libuvcpp", "自托管", "设备目录"]
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Antruly/molink-server"
---

[moLink](/projects/molink/) 客户端之间要互相找到对方，就得有个地方登记「我在哪」。这个仓库就是那块登记处。

它做的是**寻址**，不做媒体转发：设备在这里注册、每 30 秒心跳一次、按 ID 查到对方的地址，然后两边直接连。真正的中继是另一条路（P2P 打洞失败时的兜底），不在这个仓库的职责里。

## 能力

- **设备目录**：注册、心跳、在线状态、按 ID 查询地址、注销，支持 `ids` 批量查询
- **域组码**：注册时服务端签发唯一的 9 位码，可以复制给别人加入；同组设备能互相列出，码的所有者一更新，旧码立刻失效
- **管理控制台**：首次初始化、仪表盘、设备、管理员、安全策略、封禁、审计、设置，亮/暗主题
- **账号与权限**：admin / operator / viewer 三档；密码走 PBKDF2-HMAC-SHA256（60 万轮），HttpOnly 会话 + CSRF
- **安全策略**：私有 / 中国大陆 / 海外 + 自定义 CIDR，请求限速、临时封禁、可信代理的 `X-Forwarded-For` 解析
- **存储**：默认 SQLite（WAL、连接池、事务化迁移），可选 PostgreSQL

## 一个独立版本线

服务端从客户端仓库里拆出来单独发布，用自己的一套 `v*` 标签（当前 0.3.x）。原因很实在：客户端改一次 UI 就要发版，但服务端的迁移脚本没必要跟着动。拆开之后两边的发版节奏互不干扰。

安装包覆盖 Linux（`.deb` / `.rpm` 自动注册 systemd、`.tar.gz`）、Windows（Inno Setup 安装器或便携 `.zip`）、macOS（`.pkg` 带 LaunchDaemon）。

::github{repo="Antruly/molink-server"}
