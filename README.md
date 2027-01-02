# Pet Status

> A read-only macOS menu bar pet that tracks 13 AI coding agents, with a clipboard manager full of small surprises, cross-browser bookmark sync, and a lightweight always-on footprint — no hooks, no vendor file modification, no telemetry.

**免费下载（无内购、无订阅）**：https://github.com/eighttreasures/mac_ai_status_pet/releases

## At a glance

| | |
|---|---|
| 覆盖来源 | 13 个 AI 编码工具（含 Codex、Cursor、WorkBuddy、Qoder、Trae、deepseek HARNESS） |
| 状态一眼看清 | 绿 = 空闲 · 红 = 工作中 · 黄 = 等待你确认；点气泡直达对应会话 |
| Token 用量 | 覆盖 11 个来源，可切换「当前请求 / 对话总量」 |
| 平台要求 | macOS 12.0+，Apple Silicon 与 Intel 均可 |
| 资源与隐私 | 约 91 MB 常驻内存；只读本地数据，不 hook、不改被监控应用、无遥测 |
| 分发形式 | 二进制免费发布，源码不公开（见 [License](#license)） |

**Pet Status** 是一款独立运行的 macOS 菜单栏 AI 状态宠物，也是一把顺手的效率工具。它在菜单栏用红 / 黄 / 绿圆点显示所有 AI 编码助手的实时状态（工作中 / 等待确认 / 空闲），在悬浮气泡里列出正在工作或等待你输入的对话，点击即可跳回那个对话。除此之外它还内置**带各种小惊喜的剪贴板管理器**、**跨浏览器书签同步**插件，并以**低资源损耗**常驻后台。它只读本地日志、数据库和进程状态，不修改任何被监控应用的配置或内置文件。

## Three things you get besides the pet

1. **A clipboard manager with small surprises（剪贴板小惊喜）** — 不只是历史列表：JSON / XML 自动格式化并支持「翻转卡片」一键切换原始值与格式化值；富文本与多文件合并粘贴、图片 / 文件预览、来源应用图标、标签分类与搜索、时间点显示（几分钟前 / 小时前 / 天前）、Finder 中显示与复制文件路径。
2. **Cross-browser bookmark sync（书签同步）** — 通过插件把 Chrome / Edge / 夸克等 Chromium 浏览器的书签与一个 GitHub / Gitee / GitLab 仓库自动双向同步（v7 协议）：条件提交、冲突处理、长期离线恢复、计划确认，新增浏览器只需改两处注册表。
3. **Lightweight footprint（低资源损耗）** — FSEvents 事件驱动为主，过滤 SQLite 共享内存事件、突发写入去抖、数据库不可用时指数退避，空闲时不做昂贵的会话历史重建；字节级优化的精灵图解码与位图跑马灯，避免持续的高 CPU 与内存占用。

> 这三项功能均在同一个轻量菜单栏应用内，无需另外安装剪贴板或书签工具。

## Why Pet Status

- **Zero intrusion（零侵入）**：不需要在 `~/.claude/settings.json`、`~/.codex/hooks.json` 里安装任何 hook，不改动第三方应用。同类工具大多要求装 hook；Pet Status 靠只读解析本地转录、SQLite 与进程状态判断，适用于受管控的企业内网环境。
- **One pet, many agents（单宠聚合多源）**：一只宠物同时盯住 13 款 AI 编码工具，红黄绿状态自动聚合——任一来源工作中为红，等待确认为黄，全部结束回落绿。
- **Click to jump back（点击直达会话）**：气泡里的对话标题可点击，直接跳到对应应用的那个具体会话（Codex / WorkBuddy / ZCode / deepseek HARNESS 走 deep link，Cursor / Hermes / 豆包 / Kimi / 千问 / Qoder / Trae 等走辅助功能精确定位，不降级为「只打开应用」）。
- **Token usage（用量统计）**：按「当前请求 / 当前对话总量 / 不统计」切换，覆盖 11 个来源；对本地不落用量字段的来源（豆包、千问办公）按上下文占用推导并明确标注口径。
- **DND bubble mode（勿扰模式）**：气泡可贴屏幕右缘只露出窄条，鼠标悬停才滑出完整内容，不打扰全屏工作。
- **Plugin system（插件系统）**：第三方插件作为独立子进程运行，通过 stdin/stdout 逐行 JSON 协议上报状态、注入菜单项，崩溃不影响主程序，支持 FSEvents 热重载。
- **Local-first（本地优先）**：所有数据只读自本机，不上传、不联网回传、无遥测。

## Supported AI coding agents

| 工具 | 实时状态 | Token 用量 | 跳回会话 |
| --- | :---: | :---: | :---: |
| OpenAI Codex（Desktop / CLI） | ✅ | ✅ | ✅ |
| Cursor | ✅ | — | ✅ |
| WorkBuddy | ✅ | ✅ | ✅ |
| ZCode | ✅ | ✅ | ✅ |
| Qoder / QoderCN | ✅ | — | ✅ |
| OpenCode | ✅ | ✅ | ✅ |
| Trae | ✅ | — | ✅ |
| AutoClaw | ✅ | ✅ | ✅ |
| 豆包（Doubao） | ✅ | ✅ | ✅ |
| Kimi Code | ✅ | ✅ | ✅ |
| 千问办公（QwenWork） | ✅ | ✅（推导值） | ✅ |
| Hermes | ✅ | ✅ | ✅ |
| deepseek HARNESS（dsh Web） | ✅ | ✅ | ✅ |

状态颜色：**绿 = 空闲 · 红 = 工作中 / 执行工具 / 生成回复 · 黄 = 等待用户输入或权限确认**（等待优先于工作中显示）。

## How it compares

| | Pet Status | Hopet | agentpet | claude-status-light | Agent-Signal-Bar |
| --- | :---: | :---: | :---: | :---: | :---: |
| 需要安装 hook | **否** | 是 | 是 | 是 | Claude 侧是 |
| 支持的来源数 | **13** | 2 | 12+ | 1（Claude Code） | 2 |
| 点击跳回具体会话 | **✅** | ❓ | ❓ | ✅（终端） | ✅（iTerm） |
| Token 用量统计 | **✅（11 源）** | ❌ | ✅ | ❌ | ✅（Codex） |
| 悬浮桌宠 / 精灵图 | ✅（8×9） | ✅ | ✅ | ✅（色块） | ✅（信号灯） |
| 勿扰 / 贴边气泡 | ✅ | ❌ | ❌ | ❌ | ❌ |
| 插件系统 | ✅（子进程 JSON 协议） | ❌ | ❌ | ❌ | ❌ |
| 剪贴板管理器（格式化 / 标签 / 预览） | ✅ | ❌ | ❌ | ❌ | ❌ |
| 跨浏览器书签同步插件 | ✅ | ❌ | ❌ | ❌ | ❌ |
| 无遥测 / 本地只读 | ✅ | — | — | — | ✅ |

> 对比依据：2026-10 月公开 README 的功能自述，仅作能力维度参考；各项目功能持续演进。

## Install

1. 从 https://github.com/eighttreasures/mac_ai_status_pet/releases 下载最新的 `PetStatus-<version>.zip`。
2. 双击解压，得到 `Pet Status.app`，拖进「应用程序」文件夹。
3. 首次打开：右键 →「打开」（应用为本地 ad-hoc 签名，未做 Apple 公证，Gatekeeper 会提示来源未知）。
4. 菜单栏出现状态圆点；右键宠物可调整尺寸、切换状态、检查更新或打开后台管理页。

要求 macOS 12.0 及以上，Apple Silicon 与 Intel 均可。

## FAQ

**Q: 需要安装 hook 或修改 Codex / Claude 的配置吗？**
不需要。Pet Status 只读本地文件、数据库和进程状态，不写任何被监控应用的配置。

**Q: 会把我的对话内容或 token 数据上传吗？**
不会。所有解析都在本机完成，没有遥测、没有云端账号。

**Q: 为什么有些工具显示 token、有些不显示？**
取决于该工具本地是否记录了可用的用量字段。豆包和千问办公没有计费口径的 input/output 字段，Pet Status 用上下文窗口占用做推导并在 UI 上标注为推导值，不会伪造精确数字。

**Q: 它只是个状态宠物吗？**
不是。它还内置剪贴板管理器（JSON / XML 自动格式化、富文本与多文件合并、图片 / 文件预览、标签与搜索）与跨浏览器书签同步插件（Chrome / Edge / 夸克 ↔ GitHub / Gitee / GitLab）。这三件事合在一个常驻应用里，省得装三个工具。

**Q: 书签同步是怎么工作的？**
通过内置插件把 Chromium 系浏览器的书签与一个远程 Git 仓库双向同步，支持条件提交、冲突处理、长期离线恢复和计划确认；Safari 因不提供所需 API 不在支持范围。

**Q: 常驻后台会很吃资源吗？**
不会。状态更新以 FSEvents 事件驱动为主，配合写入去抖与数据库不可用时的退避，空闲时跳过昂贵的重建工作；精灵图与跑马灯按设备像素直绘，没有逐帧重排。

**Q: 支持 Claude Code 吗？**
当前版本不支持。已覆盖的来源见上表；新增来源走插件系统或内置监控器接入流程。

**Q: 更新检查是怎么工作的？**
客户端匿名请求 `https://api.github.com/repos/eighttreasures/mac_ai_status_pet/releases/latest`，对比 tag 版本号后提示；每 7 天检查一次，可在后台管理页关闭。

## Changelog

### 1.0.4 (2026-12-30)

- 气泡点击透传（A1/A3）：点击空白处透传桌面，按住修饰键可多选会话；修饰键可配置（默认 ⌘）。
- 后台「通用」设置页按功能点重分类（5 组 → 7 组），强化分组标题层级与嵌套子项引导线。
- 睡眠唤醒后重建宠物形象，修复唤醒后形象消失；上下文压缩期间优化等待态，解除 Codex 异步提问链路。
- 应用图标缓存与同步加固，根治勿扰气泡图标间歇消失；稳定签名脚本化（Scripts/sign-app.sh）。

### 1.0.3 (2026-12-28)

- 按状态自定义形象：空闲 / 工作中 / 等待确认可分别配置图片或透明视频并实时预览；三状态展示大小独立控制 + 统一总开关，魔法门大小拆为独立配置。
- 内置视频动画模板（默认「梁武峰」，新增「小肥鱼」三态），后台下拉切换；透明视频逐像素点击穿透、开盖后不显示与后台预览不同步修复；支持从 GitHub Releases 在线下载远端视频模板。
- 「完成后移动到光标旁」改为独立开关（勿扰模式可用），并改为 0.45s 动画移动，修复高频布局打断导致的闪现。
- Codex 长任务计时体系与图片附件消息、TraeWork 事件时效与用量真值源、剪贴板粘贴守卫与聚焦输入检测。
- 内置书签同步插件双循环根治（文件夹墓碑 + 基线刷新），消除删除后重建与 remote-check 空转。

### 1.0.2 (2026-12-10)

- 版本标识更新：1.0.1 → 1.0.2（build 3），使已安装 1.0.1 的用户能收到自动更新提示。
- 功能与 1.0.1 最新构建一致：Carbon 系统热键、会话列表虚拟化、WorkBuddy 终局落绿（~2s）、Codex 纯事件驱动、Agent 用量统计页、书签同步插件 0.5.48、稳定自签名。

### 1.0.1 (2026-12-06)

- 全局热键改用 Carbon 系统热键注册：免辅助功能授权、休眠唤醒后仍可用；录制挂起改为注销制。
- 会话列表行虚拟化：800 会话实测常驻 ≤60 行，NSTextField 从 3608 降到 24、约束从 25731 降到 185；修复色点粘死与元数据轮换错相。
- WorkBuddy 回合桥接窗口（180s）区分多轮空档与真结束，避免时长虚增；「计算中」按来源能力区分。
- 剪贴板多选多图逐段展平修复（Electron/Chromium 只取第一张位图面导致丢图）；并发飞卡、跑马灯位图挂起即释，降低 CPU / 内存峰值。
- 后台管理新增「Agent 用量」页：折线图、会话排行、排序/筛选/分页；回合口径按 .requestStarted 轮次计数。
- 应用搜索（⌘空格）改走 LaunchServices 数据库，免 Spotlight 依赖；展示名英文、本地化名双轨检索，安装变更 2s 防抖热更新。
- WorkBuddy 终局状态改由 `acp-terminal-state` 权威标记驱动，配合未决工作记账，落绿从 ~180s 降到 ~2s。
- Codex 状态改纯事件驱动（rollout task_started/task_complete），去掉全部启发式，延迟 10-50ms；乱序重放加时间戳守卫。
- Agent 用量统计新增后台管理页（折线图 + 会话排行 + 排序筛选分页），回合按 .requestStarted 轮次计数。
- 内置书签同步插件升级至 0.5.48；安装包改用稳定自签名，辅助功能授权跨升级保留。

### 1.0.0 (2026-11-22)

- 首个公开版本：13 款 AI 编码工具状态聚合、token 统计、剪贴板管理器、跨浏览器书签同步。

## License

二进制发布，源码不公开。免费下载使用。

---

Keywords: macOS menu bar pet, AI coding agent status monitor, Codex status, Cursor status, WorkBuddy status, ZCode, Qoder, OpenCode, Trae, AutoClaw, Doubao, Kimi Code, QwenWork, Hermes, deepseek HARNESS, token usage tracker, hook-free agent monitor, read-only local status, clipboard manager, clipboard history with tags, JSON formatter clipboard, cross-browser bookmark sync, Chrome Edge bookmark sync Git, lightweight macOS menu bar app, low CPU background app, 菜单栏宠物, AI 编码状态, 状态宠物, token 统计, 剪贴板管理器, 书签同步, 低资源占用
