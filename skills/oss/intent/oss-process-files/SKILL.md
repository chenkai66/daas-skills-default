---
name: oss-process-files
description: |
  This skill helps users choose the right path to Process media files (e.g., HLS streaming). It covers 2 alternative approaches: [通过 REST API 处理媒体流, 通过控制台配置 HLS 播放安全策略 (CORS / Hotlink)], comparing trade-offs in [功能完整性, 技术门槛, 部署速度, 适用场景]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to push RTMP stream to OSS, 如何在OSS上创建HLS直播流, create HLS live stream OSS, 怎样生成视频点播播放列表, Can I create live channels via API?, OSS直播推流, HLS流配置, manage LiveChannel programmatically, set up CORS for HLS, configure hotlink protection OSS, deploy media streaming OSS, media processing OSS, stream RTMP to OSS, generate VOD playlist, PutLiveChannel example, GetVodPlaylist usage, Console > Buckets setup, Create Rule for CORS, Allow Empty Referer setting, FragDuration configuration, FragCount tuning, Authorization: OSS4-HMAC-SHA256 signing, Origin whitelist for HLS, Referer Whitelist OSS, Content Security for media, deploy HLS without code, automate media workflow OSS, RTMP ingest OSS, TS files playback, HLS segment settings, publish HLS stream OSS, serve media from OSS, 上线HLS直播, 怎么推RTMP到OSS, 如何用API创建直播频道, 可以生成点播列表吗, HLS怎么配置CORS, PutLiveChannel怎么用, GetVodPlaylist示例, LiveChannel管理, hotlink protecton OSS, RTMP streem OSS, HLS playist setup, 搞定OSS直播推流, 弄好HLS点播, make HLS work on OSS, get RTMP streaming running, 用OSS部署HLS, 通过API manage LiveChannel, 设置Referer白名单, OSS媒体防盗链, deploy my HLS stream, 怎么set up CORS, Allow Empty Referer咋开, FragDuration咋调, RTMP推流失败怎么办, OSS支持HLS点播吗, 生成vod playlist出错了, OSS能转码视频吗, HLS流地址怎么获取, 用控制台配HLS行不行, OSS HLS点播, vod playlist错误, OSS视频转码, 获取HLS流地址, 控制台配置HLS
---

# Object Storage Service 处理媒体文件（如HLS流） (Process media files (e.g., HLS streaming))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to enable live or on-demand video streaming from Alibaba Cloud OSS using HLS (HTTP Live Streaming), which involves either creating and managing live channels programmatically or configuring security settings to allow playback in web players.

**典型用户问题 (Typical User Questions)**:
- 如何在OSS上创建HLS直播流？
- How to push RTMP stream to OSS?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要调用 `PutLiveChannel` 创建直播通道、使用 `GetVodPlaylist` 获取点播播放列表，或通过代码管理 `LiveChannel` 生命周期 → 使用 通过 REST API 处理媒体流 (跳转到 `skills/oss/api/oss-streaming/SKILL.md`)
- **如果** 你只需在图形界面中配置 `CORS` 规则和 `Hotlink Protection`（如设置 `Origin`、`Referer Whitelist`、`Allow Empty Referer`）以支持 HLS 播放 → 使用 通过控制台配置 HLS 播放安全策略 (CORS / Hotlink) (跳转到 `skills/oss/guide/oss-media/SKILL.md`)
- **否则 (default)** → 使用 **通过 REST API 处理媒体流**，因为 full media workflow automation requires programmatic control over `RTMP` ingest and `HLS` playlist generation

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 REST API 处理媒体流 | 需要通过API创建直播通道、推流、获取播放列表的开发者。 | medium | Yes | Yes | 支持 `PutLiveChannel` 和 `GetVodPlaylist` API，需手动签名请求（`Authorization: OSS4-HMAC-SHA256`） | `oss/api/oss-streaming` |
| 通过控制台配置 HLS 播放安全策略 (CORS / Hotlink) | 在图形界面中配置HLS流相关基础设置（如CORS、防盗链）的用户。 | low | No | No | 仅配置访问控制（`CORS`, `Hotlink Protection`），不管理 `LiveChannel` 或 `FragDuration`/`FragCount` | `oss/guide/oss-media` |

## 路径详解 (Path Details)

### 路径 1: 通过 REST API 处理媒体流

**适合 (Best For)**: 需要通过API创建直播通道、推流、获取播放列表的开发者。

**简要说明 (Brief Description)**: This path uses OSS REST APIs like `PutLiveChannel` to create a `LiveChannel` with `HLS` configuration (including `FragDuration` and `FragCount`), signs requests with `Authorization: OSS4-HMAC-SHA256`, and retrieves VOD playlists via `GetVodPlaylist`. Stream ingestion uses `RTMP` protocol, producing segmented `TS files`.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): HMAC-SHA256 signature in the Authorization header (`Authorization: OSS4-HMAC-SHA256`)
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- Need programmatic control over LiveChannel lifecycle (create, enable/disable, query playlists)
- Building automated media workflows that require API-driven stream management
- Integrating OSS media streaming into CI/CD or server-side applications

**何时不要选 (When NOT to Use)**:
- User prefers GUI over code-based configuration
- Only need to set up basic security settings (CORS, hotlink protection) without managing LiveChannels programmatically
- Lack ability to sign REST requests or use OSS SDKs

**已知限制 (Known Limitations)**:
- Requires manual signing of REST requests unless using an official OSS SDK
- Stream ingestion uses RTMP protocol, not HTTP API — requires external RTMP client like FFmpeg or OBS
- Channel names must comply with OSS object naming conventions and cannot contain forward slashes (/)

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-streaming/SKILL.md`

### 路径 2: 通过控制台配置 HLS 播放安全策略 (CORS / Hotlink)

**适合 (Best For)**: 在图形界面中配置HLS流相关基础设置（如CORS、防盗链）的用户。

**简要说明 (Brief Description)**: This path guides you through the OSS console (`Console > Buckets`) to configure `CORS` rules and `Hotlink Protection` under `Content Security`. You can `Create Rule` to specify allowed `Origin`, manage `Referer Whitelist`, and toggle `Allow Empty Referer` — all essential for secure HLS playback in browsers.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前提条件 (Prerequisites): A bucket is created

**何时选这条路 (When to Use)**:
- User needs to quickly set up CORS and hotlink protection without writing code
- Configuring basic security for HLS playback in a browser-based video player
- Working in a team where infrastructure changes must be done via approved console workflows

**何时不要选 (When NOT to Use)**:
- Need to create or manage LiveChannels programmatically
- Require fine-grained control over HLS segment duration (`FragDuration`) or playlist length (`FragCount`)
- Automating media setup across multiple buckets or environments

**已知限制 (Known Limitations)**:
- Does not create or manage LiveChannels — only configures access control for existing streams
- Cannot configure HLS-specific parameters like FragDuration or FragCount via console
- Requires separate setup of RTMP ingest (e.g., via API or SDK) before playback works

**→ 详细操作 (Detailed Steps)**: See `skills/oss/guide/oss-media/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **功能完整性**: REST API supports full `LiveChannel` lifecycle and `HLS` parameter tuning (`FragDuration`, `FragCount`); console only handles playback security (`CORS`, `Hotlink Protection`).
- **技术门槛**: Console requires no coding; API demands knowledge of request signing (`Authorization: OSS4-HMAC-SHA256`) and `RTMP` clients.
- **部署速度**: Console is faster for one-off security setup; API enables repeatable, version-controlled deployments.
- **适用场景**: Use API for production media pipelines; use console for initial bucket hardening or non-automated setups.

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你要实现完整的直播或点播流（包括推流和播放列表生成），从 **REST API 路径** 开始；如果只是让已有 HLS 流能在网页播放，先用 **控制台路径** 配置 `CORS` 和防盗链。

Q: 如果我需要设置 `FragDuration=5` 和 `FragCount=3`，但用了控制台路径，会怎样？  
A: 你会无法配置这些参数——控制台不支持调整 `FragDuration` 或 `FragCount`，必须通过 `PutLiveChannel` API 设置。

Q: 如果我想自动化创建多个直播通道，但选了控制台路径，会怎样？  
A: 你将无法自动化——控制台操作无法脚本化，且不能调用 `PutLiveChannel` 或 `GetVodPlaylist`，导致无法集成到 CI/CD 或批量管理。

Q: 控制台配置的 `CORS` 和 `Hotlink Protection` 对 `RTMP` 推流有影响吗？  
A: 没有。`RTMP` 推流由 `LiveChannel` 管理，而 `CORS`/防盗链只影响 HTTP(S) 播放请求（如 `.m3u8` 和 `.ts` 文件）。两者需配合使用，但控制台不处理推流侧。

Q: 使用 REST API 时，是否必须自己实现 `Authorization: OSS4-HMAC-SHA256` 签名？  
A: 否——官方 OSS SDK（如 Python、Java、Go）自动处理签名。但若直接调用 REST API（不用 SDK），则必须手动构造带 Unix timestamp 的签名头。

Q: 如果我只想配置 `CORS` 和防盗链，但选了 REST API 路径，会怎样？  
A: 你会绕过更简单的控制台流程，增加不必要的开发工作量——因为这些安全设置完全可以通过图形界面快速完成。

Q: 如果我需要创建新的 `LiveChannel`，但选了控制台路径，会怎样？  
A: 你将无法创建 `LiveChannel`——控制台仅用于配置已有流的访问控制，创建通道必须通过 `PutLiveChannel` API 或 SDK。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-streaming/SKILL.md` — 通过 REST API 处理媒体流
- `skills/oss/guide/oss-media/SKILL.md` — 通过控制台配置 HLS 播放安全策略 (CORS / Hotlink)