# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-19.md)

*最后自动更新时间: 2026-12-19 06:43:03*
## 1. 安娜档案种子群组健康分诊工具（ATor）

**原文标题**: Anna's Archive Torrent Swarm Triage

**原文链接**: [https://project-elyx.github.io/ATor/](https://project-elyx.github.io/ATor/)

摘要：ATor 是一个面向 Anna's Archive 种子群组的实时健康看板。页面顶部显示最近抓取时间与种子总数，并按健康状态分类统计数量与容量：总计、死亡、危急（1–2 人）、濒危（3–5 人）、健康（大于 5 人）。

“如何帮助拯救档案”部分给出操作步骤：在列表中找出符合自己磁盘空间的死亡或危急种子，点击复制磁力链接，粘贴到 qBittorrent、Transmission、Deluge 等客户端，并持续做种——每个做种者都很重要。若想更新数据，可克隆仓库、运行 python3 scrape_swarm.py 并提交 PR 更新 JSON。

“种子生成器”允许输入可用空间（GB 或 TB），并选择策略：混合救援（推荐）、最濒危优先、安娜公式（最小优先以便做种更多文件）、最大救援优先、跳过已死亡种子，随后生成推荐清单。

种子列表支持按危险等级（全部、死亡、危急、濒危、健康）、来源、类型（仅内容、仅元数据）筛选，并可按做种者数、安娜评分、体积、变化幅度等排序；还提供批量下载、复制全部、导出磁力链接与 CSV。表格字段包括状态、做种者、变化、连接者、群组、基线、体积、安娜评分、来源、名称和磁力链接。

页脚注明：Anna's Archive 官方做种公式为 (seeders + 0.1 × leechers) × size_fraction + random(0,2)，来自其种子页面；工具地址 github.com/Project-ELYX/ATor，数据基线为 2026 年 12 月 10 日的合并种子目录，并持续滚动更新。

---

## 2. Redis确认GitHub入侵事件：账号被盗波及软件包签名密钥

**原文标题**: Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key

**原文链接**: [https://knoxcall.com/blog/article/redis-github-breach-package-signing-key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key)

Redis于2026年12月16日确认，此次入侵源头并非仓库中泄露的API密钥，而是GitHub账号被盗：攻击者先攻入Redis使用的第三方测试结果服务并读取其中凭据，再用两名工程师被盗的令牌，于14日向至少9个公开仓库（含RediSearch、RedisJSON等）推送27次提交，用toJSON(secrets)导出全部密钥后删除分支。15日Redis在208个仓库停用Actions；16日确认泄露并轮换签名密钥，改用AWS KMS生成新的APT与RPM密钥；17日起固定旧密钥的镜像与CI出现NO_PUBKEY报错。泄露范围涵盖云凭据、GitHub App私钥、crates.io令牌及存放APT签名私钥的构建环境，另有26个客户数据库、8.4MB备份数据被窃。Redis称未发现被篡改的发布包或客户端库，但该结论仅依据日志审查，非加密证明。本月HashiCorp与bex-co/bex也遭类似CI攻击。建议尽快更换签名密钥，收紧密钥作用域与CI写权限。

---

## 3. Muse Glimmer 30B

**原文标题**: Muse Glimmer 30B

**原文链接**: [https://dev.meta.ai/models/muse-glimmer](https://dev.meta.ai/models/muse-glimmer)

摘要：Muse Glimmer 1.5 是开发者推出的最强本地开源模型，为 300 亿参数稠密多模态语言模型，可在单张消费级 GPU 或兼容 Mac 上运行。模型权重以 Apache 2.0 协议开放下载，支持微调、量化与任意部署。其面向“常驻智能体”设计，具备可靠工具调用、跨重启持久状态与自管理记忆能力，可在数小时任务中保持稳定；同时能读取屏幕与文档内容并操作应用。基准测试中表现领先同量级模型：Agents 方面 AA-Briefcase Elo 1547、ALE v1.1 得分 39.7；编码方面 DeepSWE v1.1 达 74.1、FrontierCode-AA 2.0 为 26.2；多模态方面 OSWorld v2.1 为 32.1、ScreenSpot Pro 72.6（配合 Python 83.9）、VideoMME v2 66.0；多语言 Omnilingual GAIA 英语 84.0。官方文档提供提示词指南、量化、投机解码等教程，并支持 vLLM、llama.cpp（CPU/混合/GPU）与 ExecuTorch（手机、平板等边缘设备）部署。

---

## 4. Show HN：chonk.cpp 让 95B 的 Mistral 5 Nano 在单张 RTX 3090 上跑到 107.9 tok/s

**原文标题**: Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)

**原文链接**: [https://github.com/V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)

chonk.cpp 基于 llama.cpp 打补丁，让 95B MoE 模型 Mistral 5 Nano 在单张 RTX 3090（配 64GB 内存、Win11）上运行。v1.1 启用 Q8_0-MXFP4 与 MTP-2 投机解码后，预填速度较 v1 提升 3.6–4.2 倍；32K 解码由 67.63 升至 79.33 tok/s（+17.3%），16K 由 72.42 升至 79.39。4K 输入/128 输出为 107.92 tok/s，代码编辑 158.34，8 路并发合计 209.08；Q6_K 档 4K 混合文本预填 1605 tok/s（约 2.55 秒）。49.72 GiB 模型把 44.6 GiB MXFP4 专家权重留在锁页内存，由独立 CUDA 流在 mixer 计算时经 PCIe 预取（命中率 85.24%），草稿被拒时原地回滚循环状态。质量方面 WikiText-2 KLD 为 0.00211（Q8_0）、0.00475（Q6_K），12/12 大海捞针检查通过。项目提供 Windows 启动脚本与 Colab（96GB RTX PRO 6000）方案，另有 7 项 llama.cpp/vLLM 上游补丁在审。

---

## 5. CockroachDB 新版本将转为闭源

**原文标题**: New versions of CockroachDB are going to be closed source

**原文链接**: [https://www.cockroachlabs.com/blog/source-code-protection/](https://www.cockroachlabs.com/blog/source-code-protection/)

摘要：Cockroach Labs 宣布，今后 CockroachDB 及其存储引擎 Pebble 的新版本源码将不再发布到公开仓库，转向私有开发。理由是 AI 改变了代码被消费与分析的方式：大模型可快速大规模挖掘实现细节与架构模式，使原本需人工深入分析的攻击面被迅速发现并利用，漏洞在被修复前即遭利用（Mythos 事件即为例证）；同时版权在 AI 生成与复现代码背景下的法律边界愈发不确定，已出现 AI 功能性复制受保护软件的真实案例。许可条款不变，仍沿用 CockroachDB Software License，改变的只是源码不再公开。现有开源仓库保留但停止维护更新。公司称此举是为保护核心知识产权、更快创新，并已发布 FAQ 说明依赖公开源码的工作流程（如查看内部实现、提交 issue）如何继续支持。Cockroach Labs 强调仍相信开源，将继续维护 errors、apd、redact、datadriven 等 Go 开源库，并向 Go、gRPC、Bazel 等上游项目贡献，同时通过博客、白皮书、会议演讲持续分享技术理念。

---

## 6. Swarmholler：离线搜索 Anna's Archive 及其他图书与论文目录

**原文标题**: Swarmholler: Search Anna's Archive and other book and paper catalogs offline

**原文链接**: [https://github.com/emberian/swarmholler](https://github.com/emberian/swarmholler)

摘要：Swarmholler 是一个面向图书与论文的本地搜索引擎，它基于 Anna's Archive 数据库转储及其他目录构建 SQLite 索引，可在断网环境下通过浏览器或终端检索。只需 Python 3.11+、SQLite FTS5 与 curl；用 `./swarmholler --doi` 可经 OpenAlex 查找开放获取论文 PDF 并保存到 downloads/。要体验离线搜索，需安装 duckdb 2.0.1，运行 fetch.py 下载约 4.5 GB 元数据（预留约 11 GiB 空间），再由 build.py 生成索引：首个版本收录 1186 万条记录，占 1.71 GiB。入门目录结合 2022 年 8 月前的 Z-Library 快照与古腾堡计划，DuckDB 读取 Parquet，FTS5 负责检索。文章举例说明低效下载：一篇 20 万字节（200 kB）的 BMJ 论文位于 639 MB 的 ZIP 中，该 ZIP 又属于覆盖 10 万个论文 ID 的种子；Swarmholler 会按信息哈希定位、下载单个 ZIP、校验 MD5 后保留 PDF 并丢弃压缩包。此外，不同集合的文件命名（哈希或数字 ID）存在重名（如 LibGen 小说集合有 945 个共享文件名分属不同种子），因此解析器需知道记录来源；哈希只能验证字节，无法保证有人做种。文档还列出各类索引选项：仅用 Scry 在线检索 Anna's 2026 年 2 月快照（需密钥且会上传查询）、添加 LibGen 与 Sci-Hub 映射（约 1.73 GiB）、或导入 24 个分片（约 260 GB）以及 arXiv、IACR ePrint、SciMag 等。可在浏览器查看本地索引覆盖情况或运行 inventory.py；各集合有重叠，行数相加会得出错误结论。该项目独立，与 Anna's Archive 无隶属关系。

---

## 7. 《GTA VI》现已可在 Linux 上以 30 帧运行

**原文标题**: GTA VI Now Playable at 30 FPS on Linux

**原文链接**: [https://portwatch-vi.xyz/](https://portwatch-vi.xyz/)

摘要：该网站（PortWatch）持续追踪把泄露的 Xbox Series 版本《GTA VI》重编译、模拟或移植到 PC 的各类尝试，并以“从前期 groundwork 到可通关游戏”的量表评分。就目前而言，答案是：PC 版尚未可玩，社区整体进度为 0%。页面设有排行榜（按进度、测试人数、帧率排序）、硬件与系统适配情况（AMD／NVIDIA／Intel，Windows／Linux）以及帧数估算工具，并汇总由玩家提名、测试的修改工具、启动器、菜单、联机与修复补丁。新闻板块归纳与泄露事件相关的重要动态，包括下架要求、已确认的泄露、法律进展与诈骗风险。评分方法：进入“可玩”阶段前，阶梯式进度最高只占 30%；此后由帧率、与 Xbox Series X 画质的接近程度及内存占用决定其余 70%，100% 代表在中端 PC 上实现主机级画面并稳定 30 帧。规则上，每一阶段需至少三名测试者达成，从“进入开放世界”起还须提交截图或日志；只有在游戏可玩后，各项性能指标才被计入。测试者可在 Lab 中自行验证并上报，纠正评分偏差。

---

## 8. GPT‑Live‑1.2：支持全双工视频

**原文标题**: GPT‑Live‑1.2 with full-duplex video

**原文链接**: [https://openai.com/index/introducing-gpt-live-1-2/](https://openai.com/index/introducing-gpt-live-1-2/)

OpenAI 发布新语音模型 GPT‑Live‑1.2，原生支持全双工视频，可同时听、说、看。对话过程中，模型持续处理语音与摄像头或共享屏幕画面，自行判断何时插话，或将复杂推理转交前沿模型，适用于分步指导、实时反馈、文字翻译等场景。用户始终掌控：仅在开启实时视频时摄像头才工作，也可共享手机屏幕讨论应用、表单等内容。GPT‑Live‑1.2 已成为 Plus、Pro、Business、Enterprise 用户在 ChatGPT、Codex 和 dot 中的默认语音模型；Free 与 Go 用户使用 GPT‑Live‑1.2 Quip。实时视频与屏幕共享已上线 iOS 和 Android，Advanced Voice 已退役。开发者可在 API 中使用该模型及新增语音，并通过 speech_eagerness 参数调节应答快慢。评测显示它在多数音频与视频基准上领先或持平。安全方面新增视频输入安全训练与评估。局限：可能漏看快速动作、误读小字或误判步骤已完成。

---

## 9. Gemini Helium 发布：面向高速与高并发场景的新模型

**原文标题**: Gemini Helium

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

谷歌DeepMind推出新模型Gemini Helium，主打速度、效率与高并发负载，即日在Gemini API、Google AI Studio、Google Antigravity、Gemini应用及搜索AI模式上线。默认思考等级下智能水平与Hydrogen持平，输出token减少逾40%；内部实时编码测试成本降20%–30%，xhigh档编码快达两倍。定价为每百万输入token 1.5美元、输出7.5美元，上下文窗口100万token。编码上，Code Arena WebDev领先Hydrogen 56分，SWE-sweep达9.1%（Antigravity CLI并行子智能体18.9%），重复读文件减54%，开发者撤销编辑减40%，安全代码生成率7.5%；亦可作为并行子智能体配合Neon执行任务。知识工作方面，AA-Briefcase排名第4（1753 Elo）、HLE-Diamond 64.7%、Agents' Last Exam 74.3%、GraphWalks长上下文86.8%。安全上，生物红队攻击成功率降约3倍，间接提示注入攻击成功率仅1.3%。Helium已成为Gemini新智能体默认模型。

---

## 10. 全新 LiteRT 加速器让桌面端 Gemma 4 推理更快

**原文标题**: Run Gemma 4 faster on desktop with new LiteRT accelerators

**原文链接**: [https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)

摘要：谷歌 AI Edge 的跨平台端侧推理运行时 LiteRT 已可在 Windows、macOS 和 Linux 上运行 Gemma 4，默认使用 XNNPACK（CPU）与 ML Drift（GPU）。如今与芯片厂商合作新增三种加速器后端，开发者无需改写代码或手动编译引擎，即可让 Gemma 4 快至 1.6 倍、更省电。一是 NVIDIA TensorRT RTX：在 RTX 5080 上以 64k 上下文运行 Gemma 4 26B-A4B，预填充提速 1.6 倍（15.1 秒降至 9.0 秒）、解码提速 1.4 倍（108.2→159.8 tokens/s），并支持 256k 上下文，采用 JIT 编译缓存、权重剥离子图与自研 CUDA 插件；Surface Laptop Ultra（RTX Spark）32k 上下文达 3,687 tokens/s 预填充。二是 Apple Core AI：M4 Pro MacBook Pro 上 Gemma 4 E2B 在神经网络引擎运行，比 GPU 快 1.5 倍、能耗低 13.2 倍，并引入分块注意力。三是 OpenVINO：酷睿 Ultra 3 系列 NPU 上运行 Gemma 4 12B，解码约快 1.3 倍、能耗约减半，支持多上下文长度打包。可通过 Antigravity SDK、Foresight、Eloquent 及 Hugging Face 预转换模型试用。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 2 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 3 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 4 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 5 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 6 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 7 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 8 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 9 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 10 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 11 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 12 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 13 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 14 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 15 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 16 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 17 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 18 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 19 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 20 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 21 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 22 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 23 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 24 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 25 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 26 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 27 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 28 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 29 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 30 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 31 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 32 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 33 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 34 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 35 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 36 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 37 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 38 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 39 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 40 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 41 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 42 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 43 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 44 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 45 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 46 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 47 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 48 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 49 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 50 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 51 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 52 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 53 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 54 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 55 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 56 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 57 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 58 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 59 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 60 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 61 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 62 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 63 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 64 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 65 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 66 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 67 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 68 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 69 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 70 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 71 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 72 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 73 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 74 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 75 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 76 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 77 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 78 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 79 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 80 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 81 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 82 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 83 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 84 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 85 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 86 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 87 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 88 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 89 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 90 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 91 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 92 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 93 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 94 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 95 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 96 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 97 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 98 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 99 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 100 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 101 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 102 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 103 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 104 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 105 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 106 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 107 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 108 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 109 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 110 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 111 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 112 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 113 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 114 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 115 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 116 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 117 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 118 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 119 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 120 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 121 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 122 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 123 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 124 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 125 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 126 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 127 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 128 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 129 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 130 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 131 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 132 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 133 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 134 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 135 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 136 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 137 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 138 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 139 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 140 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 141 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 142 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 143 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 144 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 145 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 146 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 147 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 148 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 149 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 150 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 151 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 152 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 153 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 154 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 155 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 156 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 157 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 158 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 159 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 160 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 161 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 162 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 163 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 164 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 165 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 166 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 167 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 168 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 169 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 170 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 171 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 172 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 173 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 174 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 175 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 176 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 177 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 178 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 179 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 180 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 181 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 182 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 183 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 184 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 185 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 186 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 187 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 188 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 189 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 190 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 191 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 192 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 193 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 194 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 195 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 196 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 197 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 198 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 199 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 200 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 201 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 202 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 203 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 204 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 205 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 206 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 207 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 208 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 209 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 210 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 211 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 212 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 213 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 214 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 215 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 216 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 217 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 218 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 219 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 220 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 221 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 222 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 223 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 224 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 225 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 226 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 227 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 228 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 229 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 230 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 231 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 232 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 233 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 234 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 235 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 236 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 237 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 238 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 239 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 240 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 241 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 242 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 243 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 244 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 245 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 246 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 247 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 248 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 249 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 250 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 251 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 252 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 253 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 254 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 255 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 256 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 257 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 258 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 259 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 260 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 261 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 262 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 263 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 264 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 265 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 266 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 267 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 268 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 269 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 270 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 271 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 272 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 273 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 274 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 275 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 276 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 277 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 278 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 279 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 280 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 281 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 282 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 283 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 284 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 285 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 286 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 287 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 288 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 289 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 290 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 291 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 292 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 293 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 294 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 295 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 296 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 297 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 298 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 299 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 300 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 301 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 302 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 303 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 304 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 305 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 306 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 307 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 308 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 309 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 310 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 311 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 312 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 313 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 314 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 315 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 316 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 317 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 318 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 319 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 320 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 321 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 322 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 323 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 324 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 325 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 326 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 327 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 328 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 329 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 330 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 331 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 332 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 333 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 334 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 335 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 336 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 337 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 338 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 339 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 340 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 341 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 342 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 343 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 344 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 345 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 346 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 347 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 348 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 349 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 350 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 351 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 352 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 353 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 354 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 355 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 356 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 357 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 358 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 359 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 360 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 361 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 362 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 363 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 364 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 365 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 366 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 367 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 368 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 369 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 370 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 371 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 372 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 373 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 374 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 375 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 376 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 377 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 378 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 379 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 380 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 381 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 382 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 383 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 384 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 385 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 386 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 387 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 388 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 389 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 390 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 391 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 392 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 393 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 394 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 395 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 396 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 397 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 398 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 399 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 400 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 401 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 402 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 403 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 404 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 405 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 406 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 407 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 408 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 409 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 410 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 411 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 412 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 413 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 414 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 415 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 416 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 417 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 418 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 419 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 420 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 421 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 422 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 423 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 424 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 425 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 426 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 427 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 428 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 429 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 430 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 431 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 432 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 433 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 434 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 435 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 436 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 437 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 438 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 439 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 440 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 441 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 442 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 443 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 444 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 445 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 446 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 447 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 448 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 449 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 450 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 451 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 452 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 453 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 454 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 455 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 456 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 457 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 458 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 459 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 460 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 461 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 462 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 463 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 464 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 465 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 466 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 467 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 468 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 469 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 470 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 471 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 472 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 473 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 474 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 475 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 476 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 477 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 478 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 479 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 480 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 481 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 482 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 483 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 484 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 485 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 486 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 487 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 488 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 489 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 490 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 491 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 492 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 493 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 494 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 495 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 496 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 497 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 498 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 499 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 500 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 501 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 502 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 503 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 504 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 505 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 506 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 507 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 508 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 509 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 510 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 511 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 512 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 513 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 514 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 515 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 516 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 517 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 518 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 519 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 520 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 521 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 522 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 523 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 524 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 525 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 526 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 527 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 528 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 529 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 530 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 531 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 532 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 533 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 534 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 535 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 536 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 537 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 538 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 539 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 540 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 541 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 542 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 543 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 544 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 545 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 546 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 547 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 548 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 549 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 550 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 551 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 552 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 553 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 554 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 555 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 556 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 557 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 558 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 559 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 560 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 561 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 562 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 563 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 564 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 565 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 566 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 567 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 568 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 569 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 570 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 571 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 572 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 573 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 574 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 575 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 576 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 577 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 578 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 579 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 580 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 581 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 582 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 583 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 584 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 585 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 586 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 587 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 588 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 589 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 590 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 591 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 592 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 593 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 594 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 595 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 596 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 597 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 598 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 599 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 600 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 601 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 602 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 603 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 604 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 605 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 606 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 607 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 608 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 609 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 610 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 611 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 612 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 613 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 614 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 615 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 616 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 617 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 618 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 619 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 620 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 621 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 622 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 623 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 624 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 625 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 626 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 627 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 628 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 629 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 630 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 631 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 632 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 633 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 634 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 635 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
