<p align="center">
  <a href="https://github.com/kizemo/kizemo"><img src="assets/banner.jpg" alt="kizemo — 精益求精，做完美交付的工具。SHANGHAI · TOOLS &amp; AGENT SKILLS。桌面应用 · Windows 原生 · Agent Skills —— 本地优先 / 规则可机检 / 问题可复现。github.com/kizemo" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/kizemo?tab=repositories"><img src="https://img.shields.io/badge/public_repos-27-141413?style=flat-square" alt="26 public repos"></a>
  <img src="https://img.shields.io/badge/since-2021--10-141413?style=flat-square" alt="since 2021-10">
  <img src="https://img.shields.io/badge/location-Shanghai-141413?style=flat-square" alt="Shanghai">
  <a href="https://pypi.org/project/media-to-doc/"><img src="https://img.shields.io/pypi/v/media-to-doc?style=flat-square&label=PyPI%20media_to_doc&color=d97757" alt="PyPI media_to_doc"></a>
  <img src="https://img.shields.io/badge/MCP_servers-2-d97757?style=flat-square" alt="2 MCP servers">
</p>

**把不顺手的部分，做成能交付的工具。** 一个持续学习者、工具制造者：开发桌面应用、Windows 原生程序，并沉淀 AI 落地经验为可复用的 Agent Skill。

坚守原则：**本地优先 · 规则可机检 · 问题可复现**

---

## 精选项目

### FIG.01 · [ecclaw](https://github.com/kizemo/ecclaw)

**装在你自己电脑上的电商 AI 桌面端**（**Electron + TypeScript + React**，基于上游 OpenClaw 内核，原版未改一行）。

盯竞品、拆报价、出日报，一气呵成 —— 内嵌浏览器 + 无限画布 + 淘宝 / 1688 / 抖音技能包，装上就知道怎么干电商。

- **真能干活**：AI 自己开网页、翻商品页、读报价单表格，把结论摊成一张能拖着看的画布，再存回文件库；从「看十个竞品」到「出一张对比表」一个窗口走完
- **敢让它干**：写操作一律先开票据（要做什么、对哪个站点、什么范围），点同意才执行；拒绝 / 超时 / 执行报错分成三种终态落盘，可回放
- **全是你的**：模型接入**不设白名单**（任意 OpenAI / Anthropic 兼容端点、本地推理 Ollama / LM Studio / vLLM），数据落本机，不做账号 / 计费 / 遥测
- **能力覆盖达笔（dabi-desktop）的电商工作台**：平台包协议、内嵌浏览器（标签分组 / 拖拽 / 历史 / 下载）、无限画布、文档预览、远程包仓库灰度发布
- 27 个 MCP 工具、宿主写操作票据化护栏；在这套能力基线上持续补充新功能

<p align="center">
  <a href="https://github.com/kizemo/ecclaw"><img src="assets/card-ecclaw-v2.png" alt="ecclaw 宣传卡：盯竞品、拆报价、出日报，一气呵成 —— 内嵌浏览器 + 无限画布 + 淘宝 / 1688 / 抖音技能包" width="100%"></a>
</p>

### FIG.02 · [FluxFile](https://github.com/kizemo/FluxFile)

基于 Sigma File Manager 二次开发的开源文件管理器，现已更名为 **FluxFile**。

- 技术栈：**Tauri 2 + Rust + Vue 3 + TypeScript**
- 目录双击直达、快速切换、批量重命名——把文件管理里最不顺手的手感重做一遍
- 内置 **MCP server**，文件操作可以直接交给 Agent
- 可注册为 **Windows 默认资源管理器**；卸载时自动把默认资源管理器还给系统
- 远程与网盘：SFTP / FTP / FTPS，百度网盘 · 夸克网盘 · 阿里云盘 · OneDrive
- 两栏并排、同步浏览、递归目录比较、批量改名、压缩解压

<p align="center">
  <a href="https://github.com/kizemo/FluxFile"><img src="assets/card-fluxfile-v2.jpg" alt="FluxFile 海报：让海量资料管理，像呼吸一样自然 —— 真实界面截图" width="100%"></a>
</p>

### FIG.03 · [actlog 知行日志](https://github.com/kizemo/actlog)

面向个人的桌面效能工具（**Flutter + Dart + SQLite**）：把「目标 — 计划 — 执行 — 复盘」落成可追溯的日常数据。

- **日常计划 / 学习管理 / 心态管理共用同一套底层数据**：今日方格时间轴、学习资源库与收藏、8 维心态自评，最终汇进同一份复盘口径——同类工具多半只做其中一件事
- 理论骨架：**《高绩效人士的五项管理》** + **彼得·德鲁克**（要事优先 / 聚焦贡献 / 掌握时间 / 有效决策 / MBO 目标本人撰写）+ **柯维七个习惯**，落成具体字段与校验
- **本地优先**：无账号、不联网可用全部功能，记录级 `oplog` 增量同步，Windows 10/11 桌面端

<p align="center">
  <a href="https://github.com/kizemo/actlog"><img src="https://github.com/kizemo/actlog/raw/main/docs/assets/actlog-hero-zh.jpg" alt="actlog 真实界面截图：今日页方格时间轴与右轨面板" width="100%"></a>
</p>

### FIG.04 · [weavepage 织页](https://github.com/kizemo/weavepage)

所见即所得的本地网页编辑器（**Tauri + Tiptap**）。

- 打开任意 HTML 即呈现完整 CSS 与 JS 效果——编辑界面即最终效果
- 完全离线，205 MB 双击即装

<p align="center">
  <a href="https://github.com/kizemo/weavepage"><img src="assets/card-weavepage.jpg" alt="weavepage 官方海报" width="100%"></a>
</p>

### FIG.05 · [fluxphrase](https://github.com/kizemo/fluxphrase)

Windows 托盘高频短语快捷工具（**C++ / Win32**，MIT）：常驻托盘，`Alt` + `.` 唤出面板，回车把短语送回原窗口。

- **短语即文件**：全部内容存成一个可读 YAML（`phrases.yaml`），`--import` / `--export` 一行命令搬库，备份与迁移不用求人
- **光标落回原处**：记住你从哪个窗口过来，剪贴板粘贴（默认）或逐字输入两种上屏方式，用完剪贴板原样还原
- **真原生**：直写 Win32，无 Electron、无内嵌浏览器、无需额外运行时；双语界面（简中 / English），随 Windows 显示语言自动切换
- **装完即用**：NSIS 安装包，装机自动登记卸载项；可选开机启动（写当前用户启动项，免管理员）

<p align="center">
  <a href="https://github.com/kizemo/fluxphrase"><img src="assets/card-fluxphrase.jpg" alt="FluxPhrase 宣传海报：同一句话，不必打第二遍 —— Windows 托盘高频短语快捷工具" width="100%"></a>
</p>

### FIG.06 · [fluxing 火流猩输入法](https://github.com/kizemo/fluxing)

RIME 引擎的 Windows 原生前端 fork（**C++ / WTL / TSF**，GPL-3.0）。

- 品牌化改造 + 用户数据隔离，装完即用
- 预装 rime_ice 与八股文数据
- v2 路线图：跨设备云同步、候选字右键编辑

<p align="center">
  <a href="https://github.com/kizemo/fluxing"><img src="assets/card-fluxing.png" alt="fluxing 官方 logo 与设置面板真实截图" width="100%"></a>
</p>

### FIG.07 · [sginput_purify 搜狗输入法净化工具](https://github.com/kizemo/sginput_purify)

把搜狗输入法附带的广告与推广组件移进隔离区的 Windows 单文件工具（**C# / .NET Framework 4.x**，MIT）。

- 隔离不删除：文件只搬不删，清单记录原位置，`restore` 一键原样搬回
- 三档力度 + 逐项勾选，`--dry-run` 先演后动；输入核心任何档位都不碰
- 单文件 145 KB，无需安装，双击自动请求管理员权限
- v1.6.0 起提供图形界面：体检 / 净化 / 自检 / 恢复 四页，与命令行共用同一套引擎

<p align="center">
  <a href="https://github.com/kizemo/sginput_purify"><img src="assets/card-sginput.jpg" alt="sginput_purify 真实界面截图：净化页处置清单与执行日志" width="100%"></a>
</p>

### FIG.08 · [FluxVideoDL](https://github.com/kizemo/FluxVideoDL)

浏览器扩展：把网页里正在播的视频**原样存成一个能离线播放的 MP4**，连 YouTube 这种「视频 MP4 + 音频 WebM」的混合封装也能存（**Chrome / Edge 扩展 · Manifest V3**，MIT）。

<p align="center">
  <a href="https://github.com/kizemo/FluxVideoDL"><img src="assets/poster-fluxvideodl.jpg" alt="FluxVideoDL 宣传海报：网页能播的视频，原样存成 MP4 —— 浏览器扩展面板真实界面" width="100%"></a>
</p>

- **不重编码**：抓的是浏览器自己解出来的明文分片，合成后是标准双轨 MP4（常见 H.264 + AAC），原样搬运，画质不打折
- **YouTube 也能存**（v1.5.1 起）：YouTube 是混合封装——视频轨 MP4、音频轨 WebM/Opus，插件把 Opus 包原样搬进 MP4 的壳再与视频合轨；「加速抓全片」在这种封装下同样能用
- **不绑定某个网站**：抓的是浏览器的播放机制（走 MSE 的视频轨），跟站点无关，控制台一行命令 3 秒自查能不能用
- **老实说抓全了没**：面板实时显示视频轨 / 音频轨的「覆盖 / 缺口」，缺哪段一键补抓，不拿「下载完成」糊弄
- **全程在你电脑上**：碎片在本地收、本地合轨、落地成本地文件；扩展代码里没有出网调用
- 合规前提：只用于个人离线学习 / 离线复习**自己有权观看**的内容，不绕付费墙、不碰 DRM

<p align="center">
  <a href="https://github.com/kizemo/FluxVideoDL"><img src="assets/card-fluxvideodl.jpg" alt="FluxVideoDL 宣传卡：浏览器扩展，把网页里正在播的视频原样存成 MP4" width="100%"></a>
</p>
### FIG.09 · [media-to-doc](https://github.com/kizemo/media-to-doc)

把本地音视频一键转化为带 AI 配图、可独立分发的 Markdown + HTML 讲义。

- **11 阶段流水线**：audio → asr → frames → ocr → asr_correct → chapters → draft → imagegen → render → longdoc → verify
- 本地优先（Ollama + Faster-Whisper + SDXL），LLM 可插拔
- Python API + CLI + MCP server，已发布 PyPI（`media_to_doc`）

<p align="center">
  <a href="https://github.com/kizemo/media-to-doc"><img src="assets/card-mtd.png" alt="media-to-doc 11 阶段流水线示意" width="100%"></a>
</p>

<sub>注：该 GitHub 仓库已移除（2026-11-30 核实 HTTP 404），PyPI 包入口保留；本精选条目是否整体撤下由维护者决定。</sub>

---

## Agent Skills

把 AI 落地经验固化成可机检的契约，不是玩具 demo：

| Skill | 内容 | 协议 |
|---|---|---|
| **sql-skill** | 企业 PostgreSQL 视角的通用 SQL 专业度 Skill：10 章 + 4 辅助文件，4 通道动态同步 + gbrain 语义召回 + 全文检索双模式 | MIT |
| **evidence-skill** | Evidence BI 生产切换经验蒸馏：5 个 Critical Bug + nginx patch + postgres_fdw 跨库 | MIT |
| **skill-forge** | 造 Skill 的元技能，6 阶段 audit→scope→bootstrap→forward→verify→materialize；确定性 + LLM 评分双门禁，SHA 基线竞态检查 | 未声明 |
| **loop-engineering** | 把 Agent 持续运行当软件工程问题解：5 hook + 3 helper + 1 test + 1 README；危险操作必须人工拍板，冲突 fail-closed | Apache-2.0 |
| **agentask-relay** | 无人值守接力装置：一句话起自推进会会话链；单写者锁 + CAS 只追加台账 + 四道验收闸门 + 人工检查点；MCode / Claude Code / Codex / OpenClaw / cc-haha 五运行时，装进任意 git 项目即用 | 未声明 |

---

## 做工具的人

日常某个环节不顺手，就自己造一个工具；工具要**本地优先、规则可机检、问题可复现**；做完沉淀成别人能直接用的东西。

这不是四件无关的事，是同一件事的**四次重演**：

1. **桌面应用**（`FluxFile`、`weavepage`、`actlog`）—— 操作系统那一层不顺手
2. **Windows 原生**（`fluxing`、`sginput_purify`）—— 输入法那一层不顺手
3. **音视频流水线**（`media-to-doc`、`ad-cut`、`long-doc-processor`、`FluxVideoDL`）—— 内容加工那一层不顺手
4. **Agent Skills**（`sql-skill`、`evidence-skill`、`skill-forge`、`loop-engineering`、`agentask-relay`）—— 让 AI 别再犯同样的错

最后一条最特别：这些 skill 是把**生产事故**（nginx patch、postgres_fdw 跨库、postmortem）固化成**可机检的契约**。

---

## 仓库索引

全部 27 个公开仓库（[查看全部 →](https://github.com/kizemo?tab=repositories)）：

| 仓库 | 语言 | 一句话 |
|---|---|---|
| [FluxFile](https://github.com/kizemo/FluxFile) | TypeScript | 基于 Sigma File Manager 二次开发的开源文件管理器，现更名 FluxFile |
| [actlog](https://github.com/kizemo/actlog) | Dart | 以五项管理为骨架的个人效能桌面工具：日常计划 / 学习管理 / 心态管理同一套底层数据 |
| [fluxing](https://github.com/kizemo/fluxing) | C++ | RIME 引擎的 Windows 原生前端 fork |
| [FluxMindmap](https://github.com/kizemo/FluxMindmap) | Rust | （暂无描述） |
| [weavepage](https://github.com/kizemo/weavepage) | TypeScript | 所见即所得的本地网页编辑器 |
| [ecclaw](https://github.com/kizemo/ecclaw) | JavaScript | 装在你自己电脑上的电商 AI 桌面端：浏览器 + 无限画布 + 技能包，AI 替你干活且每步可查 |
| [sginput_purify](https://github.com/kizemo/sginput_purify) | C# | 搜狗输入法附带广告与推广组件的隔离净化工具，可一键还原 |
| [FluxVideoDL](https://github.com/kizemo/FluxVideoDL) | JavaScript | 浏览器扩展，把网页里正在播的视频原样存成能离线播放的 MP4，支持 YouTube 混合封装（MV3 · MIT） |
| [agentask-relay](https://github.com/kizemo/agentask-relay) | PowerShell | 无人值守接力装置：一句话起自推进会话链，单写者锁 + CAS 只追加台账 + 验收闸门，五运行时 |
| [sql-skill](https://github.com/kizemo/sql-skill) | HTML | 企业 PostgreSQL 视角的通用 SQL 专业度 Skill |
| [evidence-skill](https://github.com/kizemo/evidence-skill) | — | Evidence BI 生产切换经验蒸馏 |
| [skill-forge](https://github.com/kizemo/skill-forge) | Python | 六阶段元技能 |
| [skill-ecommercial](https://github.com/kizemo/skill-ecommercial) | Python | 电商运营 Agent Skills 技能库（战略 / 选品 / 流量 / 转化 / 客户 / 大促 / 数据 / 合规） |
| [long-doc-processor](https://github.com/kizemo/long-doc-processor) | Python | 异构输入转可独立打开的 HTML 讲义（30 条规约可机检 · 531 tests passed） |
| [ad-cut](https://github.com/kizemo/ad-cut) | Python | 剪掉课程录像里的赞助口播 |
| [cpp-handbook](https://github.com/kizemo/cpp-handbook) | Python | 给 AI 编程助手的 C++ 知识手册：15 章 + 500 条 Core Guidelines 规则可核验 + 确定性检索路由 |
| [shgb-keepalive](https://github.com/kizemo/shgb-keepalive) | JavaScript | Playwright + Edge CDP |
| [focus-sync](https://github.com/kizemo/focus-sync) | — | Alpha File Manager 官方扩展：全局焦点同步（Listary 风格） |
| [sfm-git-extension](https://github.com/kizemo/sfm-git-extension) | JavaScript | Alpha File Manager 的 Git 工具扩展 |
| [sfm-marketplace](https://github.com/kizemo/sfm-marketplace) | — | Alpha File Manager 自托管扩展市场注册表 |
| [flowmind](https://github.com/kizemo/flowmind) | — | （暂无描述） |
| [fluxphrase](https://github.com/kizemo/fluxphrase) | C++ | Windows 托盘高频短语快捷工具：Alt + . 唤出面板，回车把短语送回原窗口 |
| [awesome-free-apps](https://github.com/kizemo/awesome-free-apps) | JavaScript | 免费应用精选清单（fork 自 Axorax/awesome-free-apps） |
| [awesome-windows](https://github.com/kizemo/awesome-windows) | — | Windows 应用与工具精选清单（fork 自 thechampagne/awesome-windows） |
| [awesome-tauri-apps](https://github.com/kizemo/awesome-tauri-apps) | — | Tauri 桌面/移动应用精选清单（fork 自 chrysler-stone/awesome-tauri-apps） |
| [winget-pkgs](https://github.com/kizemo/winget-pkgs) | — | Microsoft winget 社区包清单仓库（fork 自 microsoft/winget-pkgs） |
| [kizemo](https://github.com/kizemo/kizemo) | — | 本仓库（主页） |

---

## 协议与统计

| 维度 | 数据 |
|---|---|
| 公开仓库 | 27 个（本页精选呈现 9 个） |
| 协议分布 | GPL-3.0 ×2 · MIT ×6 · CC0-1.0 ×1 · 其他 ×4 · 无声明 ×13（GitHub API 口径，2026-12-07） |
| 语言谱 | TypeScript · Dart · C++ · C# · Python · PowerShell · JavaScript · HTML |
| 技术栈 | Tauri · Flutter · Dart · Rust · Vue · React · Tiptap · RIME / weasel · WTL · TSF · .NET Framework · Playwright · Edge CDP · MCP server · ffmpeg · faster-whisper · Ollama · SDXL · RapidOCR · Postgres FDW |
| 发布物 | 1 个 PyPI 包（`media_to_doc`）· 2 个 MCP server（`FluxFile`、`media-to-doc`）· 1 个浏览器扩展（`FluxVideoDL`） |
| 产出 | 2021-10 起持续产出 |

<p align="center">
  <sub>kizemo · github.com/kizemo · 持续学习 · 工具制造 · 可复用的契约</sub>
</p>
