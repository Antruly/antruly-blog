---
title: "uvscope"
published: 2026-10-19
draft: false
order: 105
description: "本地优先的多协议 Web 调试工作台与网关：HTTP/1.1、HTTP/2、WebSocket、TCP/UDP、SOAP 和反向代理，收在一个界面里。"
image: "images/uvscope.webp"
status: "published"
tags: ["C++", "调试工具", "网关", "libuvcpp"]
link:
  - label: "文档"
    icon: "material-symbols:menu-book"
    value: "https://antruly.github.io/uvscope/"
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Antruly/uvscope"
---

调试网络请求的工具大多停在「发出去、看回来」这一步。uvscope 的想法是把**整个握手过程**摊开：一个 C++ 守护进程独占事件循环、SQLite 存储、鉴权和所有出站流量，浏览器只负责渲染状态、下命令。

## 一个工作台，管所有协议

HTTP/1.1、HTTP/2、WebSocket、裸 TCP/UDP、X.509、WSDL 驱动的 SOAP，共用一套历史记录、遥测和导出模型。不用在 Postman、某个 WS 工具、某个抓包器之间来回切。

请求侧该有的都有：multipart 表单、cURL / HAR 导入导出、`{{变量}}` 环境、Postman / OpenAPI 导入、前置/后置脚本与断言、gzip / deflate / brotli 解码、大响应流式下载（带 Range 续传）。

## 网关不是摆设

反向代理支持精确 / 前缀 / 正则规则、重定向与改写、按请求头方法主机的条件、加权上游、重试、主动健康检查、逐上游熔断、QPS 与延迟指标，配置可以热重载，WebSocket 也能穿透。配好之后可以直接在旁边看实时流量。

长生命周期的东西——TCP/UDP 监听器、SOCKS5 服务端、反向代理、终端 PTY——可以放进受监管的子进程，由一个期望状态 supervisor 统一拉起和重启。

## 本地优先

SQLite、服务端会话、PBKDF2 密码哈希、RBAC、首次启动的管理员流程。没有遥测，没有云账号，不需要外部数据库。所有出站连接都由 [libuvcpp](/projects/libuvcpp/) 驱动，从 socket 到界面是一套网络栈。

::github{repo="Antruly/uvscope"}
