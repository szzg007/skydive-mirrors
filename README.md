# Skydive 开源平替镜像集（Conaeon）

> OpenAI Skydive（2026-12-14 发布）发布后 48h 内生态爆出的主要开源平替，逐一 fork 镜像于此，防原作删库/改名，供 ConDive 项目长期对标研究。
> 镜像方式：GitHub fork（保留上游关联，可随时 `git fetch upstream`）。建立：2026-12-17 · by main/dev

| 镜像 | 上游 | ★(00:20实测) | License | 语言/形态 | 一句话定位 |
|---|---|---|---|---|---|
| [freefall](https://github.com/szzg007/freefall) | walidboulanouar/freefall | 15.6k | MIT | Swift壳+Python brain | 「#1 平替」，⌃Space 按住说话，4fps差分门控+决策分流，我们 ConDive 的主要架构蓝本（只读思路未并库） |
| [opensky](https://github.com/szzg007/opensky) | saadkamal/opensky | 1.9k | MIT | 跨平台(Tauri系) | 最完整发行形态：Apple 公证 DMG+签名 EXE+AppImage，Gemini/ChatGPT Live 语音 |
| [altitude](https://github.com/szzg007/altitude) | carbongotfound/altitude | 19 | Apache-2.0 | macOS local-first | 12月新建，本地优先电脑操控助手 |
| [localdive](https://github.com/szzg007/localdive) | EschatiaLabs/localdive | 273 | Apache-2.0 | Ollama 全本地 | 零 API key 纯本地路线代表（0.12.11+ first-token logprobs 决策） |
| [opendive](https://github.com/szzg007/opendive) | zicojiao/opendive | 131 | MIT | macOS | 同名两库之一（另一 BOT-HARI-01/opendive ★30 跨平台，未镜像，需要可补） |
| [OpenSkydive](https://github.com/szzg007/OpenSkydive) | UllrAI/OpenSkydive | 13 | Apache-2.0 | SwiftUI+AppKit | on-device 模型路线 |
| [openskydive-1](https://github.com/szzg007/openskydive-1) | wr-web/openskydive | 11 | Apache-2.0 | Python | 实时流式电脑操控 agent（注：wr-web 同名库 210MB 体积大） |

## 同名歧义备案（诸总报名 "Opensky / Opendive / OpenSkydive" 各有多家）
- opensky：取 **saadkamal**（★1.9k，Awesome-SkyDive 榜上有名）；另有 Abhishek764/opensky（★39）未镜像
- opendive：取 **zicojiao**（★131）；另有 BOT-HARI-01/opendive（★30）
- OpenSkydive：取 **UllrAI**（描述精准匹配）；另有 obangw/OpenSkydive（已404，疑删库——镜像价值实证）、Valen-Team/open-skydive（★146,Apache-2.0,含 MCP server+画布标注,值得关注）、Steelman-Labs/open-skydive（★132）
- 周边未镜像可后续补：**DeskDive**(lymvista, ★572, 16MB 单 Rust 二进制, <6ms 采集, 内置 MCP) / **icode-dive**(★493, Go sidecar+浮窗) / colonelpanic8/freefall(★85, 同名先行者)

## 同步脚本
```bash
# 定期把上游最新推入镜像（挑一个跑批即可）
gh repo sync szzg007/freefall --source walidboulanouar/freefall
```
