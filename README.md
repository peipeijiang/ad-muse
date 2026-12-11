**简体中文** · [English](README.en.md)

<p align="center"><img src="assets/banner.svg" alt="AdMuse · 广告缪斯：从商品与灵感，到带货成片" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/github/license/peipeijiang/ad-muse?style=for-the-badge&color=8b5cf6"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Codex%20%7C%20Claude%20Code-ec4899?style=for-the-badge">
  <img alt="Default backend MiniMax H3" src="https://img.shields.io/badge/default-MiniMax%20H3-f59e0b?style=for-the-badge">
  <img alt="Python 3" src="https://img.shields.io/badge/python-3-3776ab?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Languages" src="https://img.shields.io/badge/docs-%E4%B8%AD%E6%96%87%20%7C%20English-10b981?style=for-the-badge">
</p>

> 把商品链接和参考视频，变成外观不走样、动作因果正确、已在本地验收的带货视频。

AdMuse 是一个 Agent Skill 编排流程，本身不生成画面。它在花钱生成之前，先把一条视频拆成**镜头规划、故事板、白模预演和动作链条**四份可核对的规划文件，逐项对齐后才写最终提示词。默认调用 MiniMax H3，明确指定时可改用 Omni Flash（单条最长 10 秒）。

当需要空间预演时，先生成并检查黑白故事板，再用故事板、共享镜头数据和产品参考生成灰阶白模。白模以空间总图为主，配产品侧栏与简洁机位卡；必要时附少量取景预览，不完整重画故事板。Hook、场景和动作承接当前故事板，尺寸依据当前产品资料，不预设仓库、拿货或掌心大小。示意图 QC、可测量几何验证与用户验收分开记录。

路由器按每个镜头的产品身份、交互、状态与时间、空间关系及参考覆盖做决策，不限定品类或场景。简单静态展示可仅用产品参考；产品参考可多选同一 SKU 的外观、角度、细节及使用场景图片；动作、状态变化与叙事连续性需要故事板；复杂空间关系再加白模。已有图片能提供证据就复用，缺失才补充生成。提交前检查逐镜风险、参考覆盖及版本哈希；检查器不代替视觉 QC。

<p align="center"><img src="assets/planning-chain.svg" alt="规划链：分镜表 → 故事板 → 白模预演 → 动作链条 → 跨产物门禁" width="100%"></p>

## 核心亮点

从参考视频到成片，每一步都有明确的产物和通过条件。

<p align="center"><img src="assets/highlights-1.svg" alt="亮点 01–02：参考视频逐镜拆解、镜头规划" width="100%"></p>
<p align="center"><img src="assets/highlights-2.svg" alt="亮点 03–04：故事板、白模预演" width="100%"></p>
<p align="center"><img src="assets/highlights-3.svg" alt="亮点 05–06：动作链条、跨产物一致性门禁" width="100%"></p>
<p align="center"><img src="assets/highlights-4.svg" alt="亮点 07–08：智能参考图路由、付费安全与双重 QC" width="100%"></p>

## 工作流程

```mermaid
flowchart TD
  IN["商品链接 / 商品图<br/>可选：参考视频"]:::input
  G1{"需求确认<br/>市场 · 后端 · 时长 · 数量"}:::gate
  HY["参考视频逐镜拆解<br/>hypit + 本机 Whisper"]:::skill
  PUP["商品建档<br/>product-ugc-pipeline"]:::skill
  CSG["① 镜头规划<br/>commerce-shot-grammar<br/>shot_rows.json"]:::skill
  RT{"参考图路由<br/>reference_plan.json"}:::gate
  SB["② 故事板<br/>storyboard.png"]:::artifact
  PV["③ 白模预演<br/>previs.png"]:::artifact
  XQC{"跨产物一致性门禁"}:::gate
  WVP["④ 动作链条<br/>writing-video-prompts"]:::skill
  H3D["minimax-h3-creative-director<br/>H3 最终提示词"]:::model
  OMF["Omni 格式化<br/>≤10 秒 · 10s 款≤7 图 / 可变时长款≤3 图"]:::model
  G2{"付费授权"}:::gate
  SUB["prepare_request.py → LK888<br/>逐条提交 · 轮询同一任务"]:::tool
  QC["本地下载 · 技术 QC · 创意 QC"]:::tool
  OUT["downloads/*.mp4<br/>submission_manifest.json"]:::output

  IN --> G1
  G1 -->|有参考视频| HY --> PUP
  G1 -->|无参考视频| PUP
  PUP --> CSG --> RT
  RT -->|仅商品图 / 身份图| XQC
  RT -->|需要故事板| SB
  SB -->|无需空间参考| XQC
  SB -->|需要空间参考| PV --> XQC
  XQC -.不一致：从上游修改.-> CSG
  XQC --> WVP
  WVP -->|默认| H3D --> G2
  WVP -->|明确选择| OMF --> G2
  G2 --> SUB --> QC --> OUT
  QC -.未通过且已授权重做.-> WVP

  classDef input fill:#fef3c7,stroke:#d97706,color:#1f2937
  classDef skill fill:#ede9fe,stroke:#7c3aed,color:#1f2937
  classDef tool fill:#e0f2fe,stroke:#0284c7,color:#1f2937
  classDef model fill:#fce7f3,stroke:#db2777,color:#1f2937
  classDef gate fill:#fff7ed,stroke:#ea580c,color:#1f2937
  classDef artifact fill:#f1f5f9,stroke:#64748b,color:#1f2937
  classDef output fill:#dcfce7,stroke:#16a34a,color:#1f2937
```

| 阶段 | 负责 | 产出 | 通过条件 |
|---|---|---|---|
| 需求确认 | `ad-muse` | `pipeline_manifest.json` | 市场与语言、后端、时长、画幅、数量已确定 |
| 参考拆解（可选） | `hypit` + 本机 Whisper | `reference_analysis.json`、`transcript.json` | 每个镜头都有时间、镜头语言和证据帧 |
| 商品建档 | `product-ugc-pipeline` | `product_brief.json`、`product_reference_set/` | 外观、结构、按键和可支持的状态都有图片或来源佐证 |
| 镜头规划 | `commerce-production-workflow` + `commerce-shot-grammar` | `shot_rows.json` | 时间连续，每镜都有机位、接触点和前后状态 |
| 参考图路由 | `ad-muse` | `reference_plan.json` | 每张选中的图都有角色、哈希和理由 |
| 故事板 / 白模预演（按需） | `commerce-production-workflow` | `storyboard.png`、`previs.png` | 与分镜表一致，通过跨产物门禁 |
| 动作链条 | `writing-video-prompts` | `action_prompt_draft.md` | 每镜一个主动作，因果顺序可见 |
| 最终提示词 | `minimax-h3-creative-director` 或 Omni 格式化 | `model_prompt.md` | 时长、图数、字符数、图片角色符合后端限制 |
| 提交 | `prepare_request.py` → LK888 | `submission_manifest.json` | 付费已授权，一次一条，轮询同一任务 |
| 验收 | `ad-muse` | `downloads/*.mp4`、`qc/` | 技术 QC 与创意 QC 分别判定 |

**参考图路由模式**

| 模式 | 适用情况 |
|---|---|
| `product_images_only` | 一张或多张互补产品图充分覆盖外观及适用的使用场景，动作简单稳定 |
| `identity_plus_product` | 外形易混淆、多面可见，或有状态敏感的部件 |
| `storyboard_plus_product` | 多个有意义的镜头，或产品揭晓、证明过程靠文字难以保留 |
| `full_spatial_reference` | 手与产品接触、安装、轴线、光/风/喷雾方向或复杂运镜会影响结果 |

生成的身份图如果改变了 SKU、结构、朝向或按键位置，就丢弃它，改用核实过的原图。

参考视频与产出数量：N 个参考、要 M 条视频时，每个参考分到 ⌊M/N⌋ 条，前 M mod N 个参考各多 1 条；M < N 时只用前 M 个。例如 10 个参考产出 20 条，就是每个参考 2 条。

## 快速开始

```bash
git clone https://github.com/peipeijiang/ad-muse.git
cd ad-muse
python3 install.py --check   # 只检测，不安装
python3 install.py           # 补装缺失的 Skill，已存在的跳过
```

安装后在 Codex 或 Claude Code 中调用：

```text
$ad-muse 用这个 1688 链接做 5 条墨西哥西语视频，15 秒，9:16，768P。
参考视频：https://www.tiktok.com/@xxx/video/123 、https://www.tiktok.com/@yyy/video/456
```

付费生成需要你自己的 LK888/upDrama 账号，密钥通过环境变量 `LK888_API_KEY` 提供。商品图分析由当前 Agent 的多模态大模型直接看图完成，不需要额外的视觉 API 或密钥。没有付费授权时，AdMuse 只输出可审阅的规划文件、提示词和请求文件。

## 模型后端

| 后端 | 时长 | 参考图 | 提示词 | 何时使用 |
|---|---|---|---|---|
| `minimax-h3` | 4–15 秒，24 FPS | 最多 9 张 | ≤7000 字符 | 默认 |
| `omni_flash-10s` | 固定 10 秒，720P，16:9 / 9:16 | 1–7 张（供应商允许 0 张，AdMuse 要求至少 1 张验真商品图；部分渠道仅收 1 张） | ≤4000 字符 | 用户明确选择 |
| `omni-flash` | 4/6/8/10 秒，720P，16:9 / 9:16 | 1–3 张 | ≤4000 字符 | 用户明确选择 |

两个后端共用同一份分镜表、商品简报和参考图，只有最终提示词、参考图选择和请求格式不同。选了 Omni Flash 却要求 15 秒时，AdMuse 不会静默截短或换模型，而是先拆成多段方案或请你调整需求。

## 依赖

`install.py` 依次检查 `~/.agents/skills` 和 `~/.codex/skills`。已有的 Skill 一律跳过、不覆盖；缺失的按下表补装到 `~/.agents/skills`。

| Skill | 职责 | 来源 |
|---|---|---|
| `ad-muse` | 总编排、参考图路由、提交与验收 | 本仓库 |
| `commerce-production-workflow` | 生产顺序、故事板与白模预演、跨产物 QC | 本仓库 |
| `commerce-shot-grammar` | 轴线、走位、机位、接触与状态 | 本仓库 |
| `product-ugc-pipeline` | 商品抓取、素材清单、商品简报、身份参考图 | [peipeijiang/product-ugc-pipeline](https://github.com/peipeijiang/product-ugc-pipeline) |
| `writing-video-prompts` | 与模型无关的动作和物理草稿 | [SupercmoHQ/superCMO-skills](https://github.com/SupercmoHQ/superCMO-skills) |
| `minimax-h3-*`（6 个） | H3 路由、参考/文本/首尾帧/多镜头提示词与审查 | [unknowlei/minimax-h3-opencode-skills](https://github.com/unknowlei/minimax-h3-opencode-skills) |
| `h3-prompt-writing` | H3 官方提示词语法 | [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) |
| `hypit` | 参考视频解析 | [hypit-ai/hypit](https://github.com/hypit-ai/hypit) |

本地工具只检测不安装：`git`、`ffmpeg`、`ffprobe` 必需；`hypit` CLI 用于参考视频分析（`npm install -g @hypit/hypit`）；从链接下载参考视频需要 `yt-dlp`，本地视频不需要；Whisper 需要能 `import whisper` 的 Python 和已缓存的权重。加 `--verify-asr-hash` 可校验 large-v3-turbo 的官方 SHA-256，加 `--json` 输出机器可读结果。

## 许可

[MIT](LICENSE)。第三方 Skill 的来源与许可证见 [NOTICE.md](NOTICE.md)。
