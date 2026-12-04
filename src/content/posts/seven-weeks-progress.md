---
title: "七周，从 libuvcpp 1.8 到 1.13，外加五个新仓库"
published: 2026-12-05
image: "/images/posts/covers/seven-weeks-progress.webp"
description: "上一次更新站点是 10 月 19 日。这七周里 libuvcpp 发了 19 个版本，uvp 升到 0.10，还多了 moLink、moLink Server、UvNVR、uvscope、MyMD 五个新仓库。这篇按时间线把这段时间的进展整理一遍。"
tags: ["libuvcpp", "开源", "项目进展"]
category: "开源项目"
lang: "zh_CN"
author: "Antruly"
comment: true
---

上一次给这个站更新内容是在 10 月 19 日。之后的一个多月里，大部分时间都花在了代码上，站点这边自然就荒了。这篇把这段时间的进展补上——主要是项目页没有跟上的部分。

下面这些数字都来自各仓库的 Releases 页面，截止 2026-12-05。

## libuvcpp：19 个版本，从「能用」到「能托付」

10 月 19 日之后，libuvcpp 从 1.8.0 一路发到了 **1.13.1**，这七周一共 19 个版本。拆开看，大致是四个阶段：

**1.8.x（10/19 – 10/28）三个新模块 + 打包稳住**：1.8.0 本身是功能版，加了三个新模块，共同边界是「要么零外部依赖，要么可以完全缺席」——内置 Redis 不借 hiredis，MongoDB 只 `dlopen` 使用者自己装的那份客户端库，SOCKS5 只用 libuv。之后的 1.8.1 – 1.8.10 主要是六平台预编译包和补丁。

**1.9.x（10/28 – 10/29）上线 HTTP 一致性**：h2/h3 响应方向的 `content-length` 校验、h1 尾随头改走 chunked、1xx/204/304 不再补 `content-length: 0`、客户端跟随重定向。同时把 h3 的 webapp 能力收尾（尾随头、流式响应、WebTransport 的建立时序与 capsule），服务端 TLS 加了 SNI 多证书，服务端 WebSocket 支持子协议选择。

**1.10 – 1.11（11/23）补长期运行的服务缺的拼图**：异步事务（`uvcpp_db_pool::transaction()`，成功自动提交、失败自动回滚）、`uvcpp_cron`、`uvcpp_process_supervisor`、`uvcpp_job_queue`。到 1.11.0 又把「留给后续」的那几块补齐——`uvcpp_service_run()` 一行接入 Windows 服务 / 前台优雅停机、基于 Redis pub/sub 的跨进程 WebSocket 广播、进程重启策略、作业队列持久化、共享会话与登录限流。

**1.12 – 1.13（11/27 – 12/01）数据库与性能**：1.12.0 交付单表 ORM 核心（`UVCPP_ORM_MODEL` / `UVCPP_ORM_FIELD` 声明模型，`select<T>()` / `insert<T>()` 生成 SQL）。1.13.0 加了查询参数的零分配视图 `query_param_view()`——未编码的查询串直接返回指向 `query_string()` 的视图，不建 vector、不为键值各建 `std::string`。

值得单独说一处的，是 1.13.0 里被**撤回**的功能。PostgreSQL prepared statement 缓存做完实现和正确性测试之后，在 50 核机器上的 A/B 交替三轮里，中位回退 19.3%，于是没有进 Release。一个回退 19% 的优化，如果只是「测试通过」就发出去，等别人在自己的负载上撞到，代价比晚发一版大得多。

同样如实标注的还有性能数字的口径。1.13.0 里那次 50 核 A/B 是本机读数，release note 里明确写了「非官方成绩」。HttpArena 上的排名归排名，自己机器上跑出来的数归自己，两回事。

## uvp：0.3 → 0.10，补齐证据链

uvp 在上次更新时还在 0.3 阶段。这七周里一路升到了 **0.10.0**，npm 包名 `uvp-agents`。

它做的事没有变：把「构建 → 运行 → 验证」收进一个 CLI 和一个 MCP server。变化在于**证据变得可查**。uvp 现在把每个结论分成三类——观察到的、推导出来的、没能确立的，报告里分开写。对 AI agent 来说这很关键：一个 agent 说「我验证过了」，和它给出「我发了哪些请求、拿到了什么响应、哪几个断言通过」，是两种可信度。

23 个 MCP 工具契约同时支撑 CLI 和 MCP server，所以 shell 脚本和 agent 得到的行为与证据是一致的。生成出来的代码不是 uvp 的产物，就是普通的 libuvcpp C++，`cmake -S . -B build && cmake --build build` 就能构建——随时可以脱离 uvp。

## 五个新仓库

上次列出的项目里，最大的缺口是 10 月下旬以后开的一批仓库，一个都没上项目页。这次补上五个。

**[uvscope](/projects/uvscope/)**（10/19 起）——本地优先的多协议 Web 调试工作台和网关。HTTP/1.1、HTTP/2、WebSocket、TCP/UDP、TLS、SOAP/WSDL 和托管反代收在一个 Vue 3 控制面后面，一个 C++ 守护进程独占事件循环、SQLite、鉴权和全部出站流量。从 0.1.0 到 v1.0.2 一共 21 个版本，前后不到三周，现在发布的是 v1.0.2。

**[UvNVR](/projects/uvnvr/)**（10/20 起）——开源软件 NVR。ONVIF / RTSP 接入、计划录像、无缝回放、RTSP 转出，一套服务一个 Web 界面。媒体路径刻意不做转码，录像永远是 stream copy。发到 0.20.1，这期间补了 GB28181 的 SIP 信令走 GM/T 0024 TLS、车牌识别接在 HyperLPR3 后面。

**[moLink](/projects/molink/)**（10/21 起）——跨平台远程桌面。客户端不是原生 App 而是浏览器，三个平台各一个 WebView 壳层。桌面开发版从 v0.10.x 推到 v0.12.60，Android 端另有一条 `android-*` 标签线（到 0.12.76）。瓦片帧协议、zlib 压缩（94 → 7.4 Mbps）、AV1 大区域编码、HTTP/2 WebSocket 都在这个阶段落地。

**[moLink Server](/projects/molink-server/)**（10/24 起）——moLink 的设备目录和管理服务。服务端从客户端仓库拆出来单独发版，用自己的一套 `v*` 标签（已到 0.3.x），服务端和客户端的发版节奏不再互相牵制。

**[MyMD](/projects/mymd/)**（12/03 起）——本机 Android 媒体工作台，加一个加密保险箱。不联网、不上传、不需要账号。这个项目刚起步（0.3.x / 0.4.0），但方向很明确：大多数「私密相册」只是做个隐藏标记，文件还是明文躺在目录里；MyMD 宁可牺牲一点随机读性能，也要在没有密钥和密码时，打开目录只看得到一堆认不出的文件。

## Desk2ONVIF 也在长

Desk2ONVIF 从 0.1.9 发到了 **0.3.3**，五个版本。它是 [libuvcpp + AI](/posts/desk2onvif-libuvcpp-ai/) 那个验证案例的主角——一个把 Windows 桌面伪装成标准 ONVIF 摄像机的项目。

这期间的重点是「像个正经设备一样运维」：0.2.0 改成 NVR 式的通道管理（默认一个通道绑定本机，其他显示器 / USB 摄像头显式添加，每路独立画质、码率、OSD），0.3.0 装成 Windows 服务（Session 0 看门狗 + Session 1 worker 拉起采集进程），补完整 ONVIF 单设备多通道。后面三个 0.3.x 都是补丁：服务日志的 MinGW 宽字符坑、控制台 UTF-8 与服务启停参数。

顺带一提，0.3.3 的二进制改成 **GPL-3.0-or-later** 了，不再是 MIT。

## 站点这边改了什么

除了上面这些内容更新，站点本身也动了两个地方：

- **项目页新增 5 个项目**，首页「项目」轮播的上限从 8 调到 13。其中 uvscope (105) / UvNVR (103) / moLink (100) 排在 libuvcpp (130) / uvp (120) / uvp-templates (110) 这一档之下、desk2onvif (95) 之上；moLink Server (72) 和 MyMD (68) 按落成时间往后放。
- **star 数**全部刷新了一遍：libuvcpp 16 → 19，Desk2ONVIF 2 → 7，uvp 2 → 4，uvp-templates 0 → 2；新加的 moLink 3、uvscope 2。构建期抓的数字是兜底，浏览器打开后还会再向 GitHub 取一次最新值。

另外动态页也跟着刷新了——从上次的 20 条变成了 73 条，主要是 moLink、MyMD、UvNVR 这几个仓库最近的提交。

## 接下来

libuvcpp 1.13 的功能面已经铺得很开：HTTP/1.1、HTTP/2、HTTP/3/QUIC、WebSocket、WSDL/SOAP、DB、ORM、cron、进程监管、作业队列、服务化部署、跨进程广播。这些能力背后是上面那几个仓库在真刀真枪地用——moLink、UvNVR、uvscope 的缺陷报告，基本就是 libuvcpp 的下一轮 TODO。

站点这边欠下的还是文章：moLink 的瓦片协议怎么设计、uvscope 的 supervisor 怎么处理进程重启、MyMD 的分块容器格式怎么定下来的，这些技术细节都还没写。慢慢来。

---

*本文由 AI 协助整理，项目数据（版本号、发布日期、star 数）经人工核对。按本站的标注口径，它属于 AIGC 内容。*