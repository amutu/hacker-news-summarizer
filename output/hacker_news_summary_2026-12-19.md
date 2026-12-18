# Hacker News 热门文章摘要 (2026-12-19)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 英国税务机构遭黑客入侵，850万人至今未被告知数据被盗

**原文标题**: British tax agency was hacked and never told 8.5M people their data was stolen

**原文链接**: [https://therecord.media/british-tax-agency-hacked-and-never-told-victims](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)

摘要：英国税务与海关总署（HMRC）明知服务器上存在近六年未修复的漏洞CVE-2017-10271（甲骨文WebLogic“易被利用”漏洞），仍未修补，五个月后遭黑客入侵，850万人的姓名、地址等信息被窃，但这些民众至今未获通知。英国信息专员办公室（ICO） Friday 发布训诫，指出HMRC于2023年3月经第三方告知该漏洞，却因计划迁出数据中心而判定风险“可接受”，而迁期延误；按其自身政策，高危漏洞须在30天内修补，政府Cyber Essentials标准更要求14天。黑客多次提取数据，至2023年10月25日仍在网络内活动，并曾尝试CVE-2020-2555但未成功；HMRC事前既未扫描漏洞也未做渗透测试，直至2024年1月国家网络安全中心（NCSC）发出警告，直到2024年12月才完成修补。ICO认为此次泄露本可避免，HMRC自2018年起违反数据保护法。HMRC接受训诫，称无账户被访问、无财务损失，认为数据敏感度低故不通知受影响者，并提醒民众警惕冒充HMRC的诈骗信息；其遗留数据中心预计2028年底前关闭。

---

## 12. libjpeg-turbo 的未来

**原文标题**: The Future of Libjpeg-Turbo

**原文链接**: [https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959)

libjpeg-turbo 维护者（dcommander）表示项目前景高度不确定：AI 使漏洞报告量激增十倍以上，虽误报率下降，但多数问题琐碎、现实中难以触发；安全研究者追求抢先署名，形成扭曲激励，维护者不得不多花数倍精力核实，甚至被迫关闭公开的 PR 与安全通告渠道。他半年内无偿投入约 300 小时，而基金每月仅能补充约 25 小时，赤字持续扩大。他拒绝用 AI 开发：AI 可能“借用”许可不兼容的代码且无法溯源、国际著作权规则混乱、也无力承担订阅费用。企业也倾向维护自家 AI 生成的下游分支，不再资助上游新功能，故今后新功能维护成本须计入资助提案。项目功能冻结至至少 2028 年。他列出行业两种选择：接受一个功能冻结但经过严格模糊测试的“事实标准”库、不再把琐碎问题当零日危机；或任其倦怠停更、由众多缺乏质量与测试保障的分支争夺替代者。他呼吁受益企业出资，使其获得体面生活工资。评论中有人建议用 AI 代理做分诊与复现，他回应核心是劳力不对称与根本无钱；并强调它只是图像编解码器，而非安全库。

---

## 13. Anthropic 的 Rattle 语言

**原文标题**: Anthropic's Rattle Language

**原文链接**: [https://github.com/anthropics/rattle](https://github.com/anthropics/rattle)

Rattle 是 Anthropic 的实验性类 Rust 依赖类型语言，仅研究预览，未经安全审计，不应投产。其目标是端到端正确性验证（默认内存安全，可一路证明到处理器上实际运行的字节）、比 Rust 快十倍的调试构建与低于 100 毫秒的增量编译，以及匹敌 LLVM O3 的已验证后端。仓库含编译器与标准库、依赖类型证明助手 AnTT，以及用 Lean/AnTT 编写的 x86 与 Linux 形式模型。函数以 AnTT 书写 requires/ensures 契约，转化为 MIR 上的证明义务，再经已验证后端降为 x86 Linux 可执行文件，但前端编译仍属可信。已展示已验证编译器、快于 libdeflate 的 zlib 与光线追踪器；AnTT 校验了 23 万余条 Mathlib 定理和 1.4GB 的 GRH 证明；模型可启动 Linux 并运行 GCC、Python、Doom 等。文末列出安全事项与开放问题，代码为 Apache 2.0 许可。

---

## 14. 英伟达无人提及的隐患：一场可能致其破产的诉讼风暴

**原文标题**: The Issue with Nvidia No One Is Talking About

**原文链接**: [https://www.meidasplus.com/p/the-issue-with-nvidia-no-one-is-talking](https://www.meidasplus.com/p/the-issue-with-nvidia-no-one-is-talking)

南加大法学院教授、MeidasTouch创始人梅塞拉斯从法律角度提出，英伟达面临破产风险。他称黄仁勋未披露与涉嫌中国情报人员的客户Megaspeed前高管Alice Huang的关系，却公开将对华往来描述为正常商业行为，构成重大失实陈述，近乎“自认责任”，目前已有证券集体诉讼与派生诉讼提出。其测算：股价自10月6日纪录高点239.24美元跌至125.57美元，跌幅约47.5%，按约240亿股计算，市值蒸发约2.7万亿美元，索赔模型接近3万亿。作者认为董事会出于信义义务应立即咨询破产律师，而英伟达仅有约9亿至9.5亿美元的Side A董责险，未投保公司保障，董事恐承担个人责任甚至个人破产。他还称特朗普曾施压董事会复职黄仁勋，如今却推卸责任，董事会或将向国会和媒体泄密。作者强调，这仅是其个人法律意见。

---

## 15. 我喜爱 APL 与 tacit（无参数）编程 [视频]

**原文标题**: I Love APL and Tacit Programming [video]

**原文链接**: [https://www.youtube.com/watch?v=qE5JRyqj7Ck](https://www.youtube.com/watch?v=qE5JRyqj7Ck)

摘要：从标题看，这是一段介绍 APL 语言及其 tacit（无参、点函数式）编程风格的视频。但所提供的正文并未包含视频讲解内容，全部为 YouTube 页面页脚与法律信息类文字：包括“关于我们、新闻、版权、联系我们、创作者、广告、开发者、条款、隐私权政策与安全、YouTube 的运作方式、测试新功能”等栏目链接，以及 © 2026 Google LLC、Sundar Pichai、地址 1600 Amphitheatre Parkway, Mountain View, CA 94043, USA、免费电话 0807-882-594、邮箱 yt-support-solutions-kr@google.com、由 Google LLC 托管、企业信息、举报非法拍摄内容等。另有免责声明：YouTube 上由创作者展示、标注或推荐的产品由商家销售，适用商家条款，YouTube 不出售这些产品且不对其负责。因此文中没有关于 APL 语法、 tacit 编程理念或示例的实质性信息。

---

## 16. 谎言、该死的谎言与AI基准测试

**原文标题**: Lies, Damned Lies, and AI Benchmarks

**原文链接**: [https://hamel.dev/blog/posts/benchmarks/](https://hamel.dev/blog/posts/benchmarks/)

公共AI基准常被直接用于模型选型与预算分配，但缺陷频出：Eugene Yan、Florian Brand等发现题目不可解、判分器误判、提示词隐含未声明要求等问题，修正后榜单立即饱和；Epoch AI审查的19个热门基准中12个有缺陷。作者指出，基准创作者已形成产业利益链（单题售价上万美元、实验室季度合同达百万美元），且题目、判分器等组件多由AI生成、人工难以核验，故应保持怀疑。建议：公共基准只用于粗筛能力，产品决策须靠自有评测。方法是阅读轨迹：优先看饱和基准的失败样例、多次运行方差大、超时或异常轮次、判分规则未写进提示词等，并自建轻量轨迹查看器。实例包括：DeepSWE宣称提示简短却给出冗长接口契约；判分器因缺"invalid"关键词否定正确答案；判分器覆盖模型测试文件致得分归零；OSWorld在无电池的虚拟机中设置不可能任务，且仅凭FAIL退出码给满分。

---

## 17. 日本北海道东部以东海域7.1级地震

**原文标题**: M 7.1 – East of Hokkaido, Japan

**原文链接**: [https://earthquake.usgs.gov/earthquakes/eventpage/us7000u727/executive](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u727/executive)

摘要：本页为一起地震事件的详情页面，标题显示为“M 7.1 – East of Hokkaido, Japan”，即日本北海道以东的太平洋海域发生7.1级地震。不过页面正文并未提供具体的发震时间、震源深度、震中坐标及影响范围等实质性地震信息，其内容主要是一段技术性提示：该地震事件页面应用程序（Earthquake Event Page）支持大多数主流浏览器，用户可查看受支持的浏览器列表；同时说明此应用需要启用 JavaScript 才能正常运行，若未启用，请开启 JavaScript，或改用该机构提供的实时通知（Real-time Notifications）、数据订阅源（Feeds）以及网络服务（Web Services）等替代方式获取地震信息。总体而言，该页面主体信息缺失，仅包含浏览器兼容性与 JavaScript 相关的提示内容，建议通过官方数据服务查询地震的详细参数。

---

## 18. 安娜的档案万岁

**原文标题**: Long Live Anna's Archive

**原文链接**: [https://murugappan.com/long-live-annas-archive/](https://murugappan.com/long-live-annas-archive/)

摘要：作者愤怒地评论全球最大公共图书馆Anna's Archive（安娜的档案）因反盗版行动被无限期关闭、创始人失去服务器控制权一事。与之形成鲜明对比的是，Anthropic在“巴拿马工程”中收购数百万册珍稀图书、扫描页面用于训练Claude，导致书籍书脊被切割、无法再流通或收藏，却只是 lightly 免受惩罚、顺利推进其巨额IPO。作者指出，自己作为作家、影制作人、音乐人，身边同行都反感前沿AI实验室以营利为目的抓取作品——创作者既无署名、无版税，也得不到影响他人的满足感；而人类之间的盗版他们其实并不介意，甚至愿意免费分享给买不起的人，因为对全球过半人口来说，书仍是奢侈品。作者本人持卡使用市图书馆，也常把买来的书捐给图书馆或半价转卖二手书店，但希望人人都能读到所有书籍。他认为这场运动比网站本身更重要，引Reddit热评“从灰烬中将崛起凤凰”，并称“安娜的档案万岁”。文末附作者推广：加入邮件列表、请他喝咖啡、邮件或其他方式联系。

---

## 19. Muse Glimmer 1.5：单张消费级显卡即可运行的高性能多模态模型

**原文标题**: Muse Glimmer 1.5

**原文链接**: [https://research.meta.ai/blog/muse-glimmer-1-5](https://research.meta.ai/blog/muse-glimmer-1-5)

Meta 发布 Muse Glimmer 1.5，一款 300 亿参数的稠密多模态语言模型，沿用 1.0 的高效架构，却在智能体与编程能力上达到以往需数千亿参数才能实现的水平。它原生支持图像与视频输入，推理力度可从 low 调节至 xhigh，并以更短的思考链、更少的工具调用完成任务，在同等输出 token 下智能指数领先。在 AA-Briefcase（1547 Elo）、DeepSWE（74.1）、Terminal-Bench 4.1（34.9）、OSWorld v2.1、VideoMME v2 等基准上均为最佳。模型以 Apache 2.0 许可在 dev.meta.ai 与 Hugging Face 开放下载，含全精度、INT4 与 NVFP4 量化版本及 DFlash-2 草稿模型；配合 4-bit KV 缓存，32GB 内存可支持百万 token 上下文，质量损失仅约 2% 与 1.3%。新开源的 muse-inference 可在 Apple Silicon、NVIDIA、AMD 上启动本地服务，并兼容 llama.cpp、ExecuTorch、vLLM、SGLang 与 TorchTitan。该模型已通过 Meta 超级智能安全评估框架的相关风险阈值。

---

## 20. 学术会议不堪重负，同行评审已经失灵

**原文标题**: Academic Conferences Are Overloaded. Peer Review Is Broken

**原文链接**: [https://rohan.padhye.org/posts/peer-review-is-broken.html](https://rohan.padhye.org/posts/peer-review-is-broken.html)

摘要：作者认为计算机领域（软件工程、程序语言、系统方向）投稿量激增，如ASE从587篇增至1181篇而录用率持平，评审负担随之加重。根源在于会议同时承担质量把关、反馈指导、奖励认证、分配报告名额四重功能，由此形成恶性循环：投稿膨胀、审稿人匹配失准、"数字提升"式公式化标准主导录用、匿名评审缺乏问责、结果近乎随机（NeurIPS实验显示两组委员会录用分歧达57%）、反复重投拉长周期、报告内容过时。作者建议拆分这四项功能：限每名作者每期投稿两至三篇；设立"研究文章层"，方法可靠即近100%发表，采用作者自邀的非匿名公开评审并辅以AI默认评审（AAAI-26已试点）；建立集中平台发布自我编辑的"研究亮点"，用于评奖与晋升考核（呼应CRA建议评审三至五篇代表作）；凭亮点竞标会议报告名额，且须为近两三个月的成果；推动评审公开化、非匿名化，初级研究者可与资深学者联署以规避报复，社区经ORCID验证投票。作者承认改革难期速成。

---

## 21. PiSKuit：GL.iNet 已修补的联发科闭源 Wi-Fi 驱动上的 WPA2/WPA3 绕过（及更多问题）

**原文标题**: PiSKuit: WPA2/WPA3 Bypasses (and More) on GL.iNet's Fixed Mediatek Driver

**原文链接**: [https://subjective.work/blog/piskuit/en.html](https://subjective.work/blog/piskuit/en.html)

摘要：作者继前文《SAEnguine》后，测试 GL.iNet Flint 2（GL-MT6000）固件 4.11.5，验证联发科闭源驱动 mt_wifi 的漏洞修复效果。多数攻击已失效，但仍存问题。根因是 WPACheckAKM 只要客户端列表中有任一被网络支持的 AKM 即接受关联，却把列表中所有已知 AKM 都记录在客户端条目上，后续代码据此跳过主密钥拷贝或误启 OWE 流程。因此在 WPA2 或 WPA2/WPA3 混合网络中，仅用两帧加握手即可免密码接入：使用 DPP 选择符（506f9a02）或不含 Diffie-Hellman 元素的 OWE 可得到全零主密钥登录；OWE 加上 RSN 的 MFPC 位、或 DH 元素中 x 不在曲线上，可致路由器重启或死机。WPA3 专属网络仍可用他人身份登录，但难度提高：需借助“助手地址”制造第二条未完成的 SAE 记录，使删除逻辑删错记录，并利用约 12 秒的过期窗口与去认证攻击配合（实测 23 秒完成）。作者称漏洞由 LLM 辅助发现，选择跳过常规披露流程直接公开 PoC，并建议尽快改用 OpenWrt（后者有去认证攻击但登录不可行）。

---

## 22. 路易吉·曼焦内因刺杀健康保险公司首席执行官被判35年监禁

**原文标题**: Luigi Mangione sentenced to 35 years in prison for killing health insurance CEO

**原文链接**: [https://www.reuters.com/legal/government/mangione-due-sentencing-health-insurance-ceo-killing-case-2026-12-18/](https://www.reuters.com/legal/government/mangione-due-sentencing-health-insurance-ceo-killing-case-2026-12-18/)

无法访问该文章链接

---

## 23. Contabo被黑了：到底有多严重？他们自己也想知道

**原文标题**: Contabo got pwned. How bad is it? They'd like to know too

**原文链接**: [https://chalmovsky.com/posts/contabo](https://chalmovsky.com/posts/contabo)

摘要：德国主机商Contabo（作者讽刺其为"小作坊"，被私募巨头KKR收购）于11月13日至14日遭入侵近20小时。公司11月14日即已察觉，却直到12月17日才通知作者"可能受影响"，拖延33天；官方口径含糊，称"无证据表明数据被篡改"，等于承认毫无线索。事件页面标题至今仍是"[已解决]"，且11月26日宣称取证完成后，三周后又发现一条"额外访问路径"，公开页面却只字未提。

作者自己的对象存储密钥在入侵前后失效（InvalidAccessKeyId），导致35晚备份中断，官方毫无告知；控制面板显示存储"Ready"，点开却报403错误，并显示"尚无存储桶"——而他原本有六个。联系客服时，聊天机器人ContaBro先是不创建工单，随后以"已有已知事件"为由拒绝（该事件是12月7日的响应超时，与之无关）。作者讽刺其官网宣称"痴迷安全""强制双因素认证""即时响应"，事后却只承诺"未来几周"再谈两步验证。文末他向Contabo提出四个问题：是否有人进入其服务器、额外路径是什么且开放多久、谁停用了他存储密钥、他的存储桶何在；并向入侵者喊话：请帮我找回存储桶。

---

## 24. Glasskube（YC S24）在芝加哥招聘创始期 GTM（go-to-market）负责人

**原文标题**: Glasskube (YC S24) Is Hiring a Founding GTM in Chicago

**原文链接**: [https://www.ycombinator.com/companies/glasskube/jobs/RUjNOvW-founding-gtm](https://www.ycombinator.com/companies/glasskube/jobs/RUjNOvW-founding-gtm)

摘要：YC S24 项目 Glasskube 正在为旗下产品 Distr 招聘一位"创始期 GTM"，全职、芝加哥 Hybrid 办公，年薪区间 10.5万–12.5万美元（基本工资 6.5万–7.5万美元，含无上限佣金），另有 0.10%–0.30% 股权，仅限美国公民或持签证者。Distr 是开源平台，帮助软件与 AI 公司把产品交付到企业自有云或服务器（自托管），客户 Weave 曾借此签下 Robinhood。团队仅 4 人，分布在芝加哥与维也纳，由 Philip Miglinci（技术）与 Louis Weston（商务）两位近二十年好友共同创立。该岗位需主导外呼与线索挖掘、多渠道触达（LinkedIn、邮件、电话、展会）、用 AI 搭建代理与自动化工作流，并参与客户发现会议、演示与 GTM 策略制定；前 90 天分阶段从学习执行到实验优化再到建立可复制打法。要求有外呼成果、AI 自动化实操能力、沟通力与技术好奇心；技术栈包括自研 CRM、HeyReach、Apollo、PostHog 及自写爬虫。面试含初谈、经验深挖、实战 GTM 演练及 3–5 天带薪试用。

---

## 25. 树先于树：数十亿年植物演化自然史

**原文标题**: Trees Before Trees: A Natural History of Billions of Years of Plant Evolution

**原文链接**: [https://lithub.com/trees-before-trees-a-natural-history-of-billions-of-years-of-plant-evolution/](https://lithub.com/trees-before-trees-a-natural-history-of-billions-of-years-of-plant-evolution/)

作者约翰·西尔弗敦指出，光合作用的历史写在叶绿体而非细胞核中。约15亿年前，一种能吞食细菌的原始绿藻将蓝细菌纳入体内形成共生，叶绿体由此成为被植物“囚禁”的器官；而产氧光合作用的基因比蓝细菌更古老，可能经由感染细菌的病毒以水平基因转移方式获得。如今植物占地球生物量的82%，每年固碳约1000亿吨。陆地最早由蓝细菌等微生物结皮占据；泥盆纪前高达八米的巨型真菌Prototaxites曾被误认为树，说明当时已有富含有机质的土壤。4.07亿年前的Rhynie硅化化石群显示，早期陆生植物只有茎、没有叶。叶片迟至约4.19亿年前才出现，并在3.58亿年前于至少六类植物中独立演化。作者认为障碍不在基因——叶发育基因早已存在——而在基因调控的顺序（“音都弹对了，但顺序不对”）；当时气候炎热、二氧化碳浓度高，圆柱状茎受热少、彼此遮荫少，固碳也已足够；后来大气二氧化碳下降，才促使叶片兴起。

---

## 26. 用 Rust 的代数浮点运算加速蒙特卡洛模拟

**原文标题**: Faster Monte Carlo with Rust's Algebraic Floats

**原文链接**: [https://manualmeida.dev/articles/faster-monte-carlo-rust-algebraic/](https://manualmeida.dev/articles/faster-monte-carlo-rust-algebraic/)

Rust 1.98 为 f32/f64 新增了 algebraic_add/sub/mul/div/rem 等代数运算符，可在单个运算上启用快速数学优化，而不像 C 的 -ffast-math 那样全项目一刀切。整数满足结合律等代数性质，编译器可自由重排、常量折叠与 SIMD 向量化；而浮点每次运算都要按 IEEE 754 舍入，交换律与结合律失效，编译器不敢重排。代数运算符本质是给 LLVM 打上 reassoc、contract、arcps、nsz 等标志，从而解锁重排、乘加融合（FMA）、除法转倒数乘、忽略负零等优化，结果是不确定且不跨平台可保证位一致。作者在蒙特卡洛语言 NoiseLang 中用它替换手写 8 通道累加器：在 M4 Pro 上朴素严格循环约 19 亿元素/秒，手写八通道 63 亿，代数版达 104 亿——编译器自动用 16 通道并以 fmla.2d 融合平方与累加，端到端测试程序也显著变快。但需位一致的场景（哈希、校验和、Kahan 求和、Cody-Waite 角度归约、依赖 floor/ceil 的逻辑）应保留严格运算，二者混用为宜。

---

## 27. 德国批准互联网服务商保存IP地址

**原文标题**: IP address retention by ISPs approved in Germany

**原文链接**: [https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328](https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-ip-adressspeicherung-1245328)

摘要：2026年6月24日，德国联邦议院审议政府提交的IP地址留存草案（文件21/6581、21/7154），该草案同时旨在“进一步发展刑事诉讼中的数据收集权限”。议案经 committees 处理后交由委员会审议，由法律与消费者保护委员会主导。按草案，互联网接入服务商须将分配给最终用户的IP地址保存三个月，以便执法机关及其他有权机构可靠地根据IP地址确定网络连接用户，政府称这是“几乎总是最高效的侦查途径”。草案还拟在刑事追诉和联邦警察的危险防御领域设立“保全命令”工具，即在数据调取的法定或事实条件尚不具备时，要求保存交通数据；并允许对重大犯罪再次实施基站小区数据查询。联邦参议院在声明中称该草案是“对内安全的重大贡献”，但主张将保全命令的“第一道门”也向危险防御机关及各州宪法保护机关开放，理由是各州在危险预防和犯罪预防上负主要责任。联邦政府则反对为州宪法保护机关设置开放条款，指出草案同样未赋予联邦情报机构相应权限，并表示将研究参议院关于州警察保全权限的建议。

---

## 28. 在 Wolfram Language 会话中使用 Apple 基础模型

**原文标题**: Using Apple's foundation models in Wolfram Language sessions

**原文链接**: [https://community.wolfram.com/t/using-apples-foundation-models-in-wolfram-language-sessions/28659](https://community.wolfram.com/t/using-apples-foundation-models-in-wolfram-language-sessions/28659)

摘要：该页面介绍如何在 Wolfram Language 会话中接入并使用 Apple 的基础模型，从而把 Apple 的 AI 模型能力融入 Wolfram 的计算与语言环境。正文说明篇幅很短，内容主要以资源入口的形式呈现：页面配有一段演示内容及其示例图像（约 884×498，335 KB）；提供“在 Wolfram Cloud 中打开”链接，可在线直接运行体验相应笔记本；同时提供桌面版笔记本文件 DOWNLOAD-DESKTOP-NOTEBOOK.nb（约 509.1 KB）供下载，在本地 Wolfram 环境中使用。用户通过打开云端笔记本或下载本地笔记本，即可获取完整的示例代码与操作步骤，了解 Wolfram Language 与 Apple 基础模型结合的方式。

---

## 29. Gmail 保留第三方邮箱账户的“以此地址发信（Send as）”功能

**原文标题**: Gmail "Send as" for third-party accounts is staying

**原文链接**: [https://support.google.com/mail/answer/17101213?hl=en](https://support.google.com/mail/answer/17101213?hl=en)

摘要：Gmail 更新说明称，经用户反馈评估后，将不再取消对非 Gmail 地址“以此地址发信”功能的支持，个人 Google 账户与 Google Workspace 账户均可继续使用，现有设置无需任何操作。但原定 2027 年 1 月推出的两项变更仍在推进：网页版 Gmail 将停止支持 Gmailify（为第三方邮箱提供垃圾邮件防护、收件箱整理等 Gmail 功能）和“检查其他账户的邮件”（POP 拉取）。不变的部分包括：可在 Android、iPhone、iPad 的 Gmail 应用中以 IMAP（安卓可用 POP）单独添加第三方账户，但 Gmailify 功能不再适用；仍可用 Outlook、Apple Mail、Thunderbird 等客户端通过 IMAP/POP 收发 Gmail，开发者也可用 Gmail API。此外，网页版和移动端仍可从其他 Gmail 地址、别名或第三方地址（含自定义域名及外部 SMTP）发信。时间表：2025 年 9 月宣布变更，2026 年 1 月起停止新建 Gmailify 与 POP 设置并推送提醒，2026 年 12 月确认保留发信功能，2027 年 1 月网页版移除相关导入功能。已导入的邮件不会被删除，仅停止同步新邮件。建议改用提供商网页或应用、桌面邮件客户端、手机 Gmail 应用，或设置自动转发到 Gmail（注意阅读、删除操作不会同步回原提供商）。

---

## 30. 开源、约 30 MB 的 Go 语言实现 OpenAI Skydive 替代品

**原文标题**: Open-source ~30 MB Go alternative to OpenAI Skydive

**原文链接**: [https://github.com/web-casa/divemakeup](https://github.com/web-casa/divemakeup)

Dive Makeup v0.5.1 是一款 Apache-2.0 开源、跨平台的 Skydive 替代品，支持 macOS 14+、Windows 10/11 与 Linux（Wayland/X11）。它采用纯 Go + MyGo 原生 GPU 渲染，常驻内存约 30 MB，不含 Electron/WebView。核心特色：四层 BYOK 模型工作室（实时模型、L1 决策、L2 视觉定位、L3 规划及独立语音路由）、内置 llama-server/Ollama/LM Studio 本地推理、新增原生豆包 Doubao-Seed-Realtime-1.0 与 OpenAI /v1/responses 全链路支持，并打造纯 Go 全双工语音引擎（免提、预卷、TurnJudge、回声过滤）。安全方面默认 M1 只读，写入须经独立审批进程（读到底 + 350ms 武装点击），并设 S01–S32 对抗矩阵与窗口关闭硬底线。另含 MCP 2.0（Observe-First、<15ms 抢占停止）、三个离线沙盒、原生回放时间轴、八种界面语言、代码签名透明化与六目标 CGO_ENABLED=0 构建。

---

