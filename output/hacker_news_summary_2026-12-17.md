# Hacker News 热门文章摘要 (2026-12-17)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 《安娜档案的终结》

**原文标题**: The end of Anna's Archive

**原文链接**: [https://annas-archive.gl/](https://annas-archive.gl/)

无法访问该文章链接

---

## 2. 掌控自己的手机倡议

**原文标题**: Own Your Phone Initiative

**原文链接**: [https://www.ownyourphone.org/](https://www.ownyourphone.org/)

摘要：该倡议主张用户应真正拥有并掌控自己的手机设备。其核心内容包括：在所有硬件上无条件开放引导加载程序（bootloader）的解锁与重新上锁功能，并支持用户使用自定义密钥完成这一过程；同时明确，进行此类操作无需获得手机制造商的许可，也不会因此导致设备保修失效。这意味着消费者可以自由选择刷入第三方系统、修改设备软件，或在需要时将设备恢复到原始状态，而不会失去厂商提供的保修权益。该倡议强调，设备的所有权应归属于购买者而非厂商，用户有权决定运行在自有硬件上的软件，从而推动移动设备在软件层面的开放性与用户自主权。

---

## 3. Gemini Live 1 与 Gemini Live Duplex 1

**原文标题**: Gemini Live 1 and Gemini Live Duplex 1

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

谷歌推出两款实时语音对话模型。Gemini Live Duplex 1 是首个全双工模型，可同时看、听、说：它能边说边持续观察摄像头与屏幕画面，主动发出“嗯哼”等倾听反馈，也能中途插话纠错、辩论或提出不同意见，让用户无需等待轮流发言即可自然协作。该模型以英语为主，支持2000多种音色。Gemini Live 1 面向规模化生产级语音智能体，覆盖70多种语言与2000多种音色，在多语言任务完成、边思考边多步工具调用时的流畅叙述方面显著提升，Tau-Bench 3.0 Voice 任务完成率由79.2%升至88.0%。

两款模型均升级自 Gemini 4 Live，语音更温暖自然，并支持隐式上下文缓存（缓存输入令牌折扣95%）。评测方面，Duplex 1 在 Artificial Analysis 语音转语音指数排名第一，Live 1 排名第三，两者均在 Hume VoiceEQ 榜单领先；Duplex 1 在 Full-Duplex-Bench v1.5 平均得分88.4%。谷歌还发布新基准 LiveAV-Bench，用于评估实时音视频对话能力。安全上，所有音频流均嵌入 SynthID 水印。现已在 Google AI Studio、Gemini API 及 Gemini 应用移动端推出。

---

## 4. iOS 中点击“不允许”未能阻止应用访问摄像头

**原文标题**: Tapping Don't Allow did not stop an app from accessing camera in iOS

**原文链接**: [https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/)

摘要：本文披露 CVE-2026-86990：一个沙盒 PoC 应用无任何特殊权限，相机权限被用户拒绝且始终显示 denied，却能持续收到实时画面。原因是相机守护进程的全局源列表保存着所有应用（含苹果自家应用）的源，而按 sourceToken 查找源的函数只比对 token，从不校验发送方是否为该源的所有者；权限判定结果在应用申请源时被写入源对象，激活源时据此决定画面是否变黑。由于相机、麦克风与 ProprietaryDefaults（类型 4）源的 sourceToken 取自同一自增计数器，应用可先申请一个无需权限的类型 4 源读出计数值 A，打开“测量”App 后再读出 B，遍历其间的 token，命中“测量”的源即可按其已授权状态拿到非黑帧，绿色指示灯也不亮。应用还能重写 AVFoundation 会话中的 sourceToken 绕过进程内授权检查。苹果已在 iOS/iPadOS 27.2、26.7.2、18.7.11、macOS 27.2/26.7.2 与 visionOS 27.2 修复：查找时增加 audit token 比对，他人 token 视同不存在。8 月 15 日报告，10 月 26 日修复，获 2 万美元赏金，12 月 15 日公开。

---

## 5. Redis确认数据泄露：26个客户数据库共8.4MB备份被窃取

**原文标题**: Redis confirms breach: 8.4 MB of backups from 26 customer databases taken

**原文链接**: [https://redis.io/blog/security-incident-redis-development-systems-122026/](https://redis.io/blog/security-incident-redis-development-systems-122026/)

摘要：12月13日，攻击者入侵Redis用于管理软件测试结果的第三方服务，14日利用窃取的访问密钥读取存储凭据，并向公开及内部Redis仓库植入恶意GitHub Actions工作流，在构建与测试系统上运行未授权代码，泄露少量凭据。攻击者还从第三方服务的Redis托管存储中取走26个入门级数据库共8.4MB备份数据，未波及其他层级，Redis已逐一通知相关用户。Redis已于14日吊销GitHub令牌，在208个仓库禁用Actions，其中9个公开仓库（含Redis Search、RedisJSON、Redis TimeSeries）受影响。经核查，暂未发现Redis软件包或容器镜像（Docker Hub记录截至15日04:55 UTC）被篡改，发布审查仍在进行；Terraform Provider 2.21.0未被推送恶意工作流。Redis已轮换Open Source签名密钥，为APT与RPM分别设新钥并将签名迁至AWS KMS，重新签名packages.redis.io上的APT元数据与RPM包，用户须在下次安装前替换旧密钥；官方客户端库均未受影响。此外已更换三个GitHub App密钥，并扩大审查云密钥、AI凭据及jsonpath_rs的crates.io发布令牌。建议保持APT签名校验开启，升级与备份核查请联系Redis支持。

---

## 6. Alpöge–匿名者–Claude 所发表 41 条定理之外的更多定理

**原文标题**: Further theorems beyond the 41 dropped by Alpöge–Anon–Claude

**原文链接**: [https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html)

本文核查某 Lean 仓库中未被作者列为公布成果的“更多定理”：README 列出 62 条，其中 60 条已为本版配好仅依赖 Mathlib 的独立陈述（19–210 行）、待证 challenge，以及不含数学、仅证定义等价并导出结论的 bridge；陈述内容与命名由本版选定。另 2 条为两条 Artin L 函数定理的条件形式。核查显示：陈述可对 Mathlib 编译，bridge 可编译，#print axioms 仅含 Lean 三条标准公理；对 challenge 与 solution 各执行八项检查（con-leche、con-ron、默认内核、paranoid 内核、nanoda、lake comparator 等），480 项全部通过。nanoda 因工作线程栈固定，多线程会栈溢出，改单线程后通过，三条定理曾复跑。整闭包重放未重复，AbcConjecture 除外。表格列出动力高度下界、椭圆挠点界、Büchi 问题、渐近费马、有理距离集、abc 显式推论等定理及行数与结果。

---

## 7. Xorg 服务器 26.1.0 版本发布

**原文标题**: Xorg-Server 26.1.0

**原文链接**: [https://lists.x.org/archives/xorg-announce/2026-December/003775.html](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)

摘要：Alan Coopersmith 宣布发布 X.Org Xservers 26.1.0，包含除 Xwayland 外的全部服务器，如 Xorg、Xephyr、Xnest、Xvfb、Xwin（Windows）与 Xquartz（macOS）。本版仅列出相对 11 月发布的候选版本 RC4（26.0.99.904）之后的改动。官方建议构建 Xorg 时搭配 2026 年 3 月发布的 libpciaccess 0.19 或更新版本，因为至少一项修复依赖该版本引入的新 API，且仅在 meson 检测到时才会调用。主要变更集中于 XQuartz 与 rootless：修复窗口哈希中帧记录的释放后使用、修复帧尺寸调整与绘制流程、限制无框窗口裁剪、修正 Glyphs 损伤区域坐标；新增 AppleWM FrameDrawWithIcon 请求、可访问性支持（向辅助功能客户端报告并操作 X11 窗口、移动与调整窗口）、Dock 图标弹跳、强制退出提示、合并显示变更事件、实时跟踪 Dock 变化；XQuartz 仅接受 8 与 24 位深度并移除多项旧设置。DIX 与输入方面修复首个客户端被拒后的重置、精灵光标初始化及 libX11 Xkb 符号冲突。安全公告明确非合规硬件、服务器崩溃与 DoS 不计为安全问题；另新增并完善 checked-math 溢出检查工具与测试。

---

## 8. AI 正在背离数十年来关于有效解决问题的研究

**原文标题**: AI undermines decades of research on effective problem solving

**原文链接**: [https://www.fast.ai/posts/2026-12-09-problem-finding/](https://www.fast.ai/posts/2026-12-09-problem-finding/)

作者基于其在 NeurIPS 2026 教育分会的演讲指出：半个多世纪的研究表明，难题的关键往往不在求解，而在先找到并定义正确的问题。Getzels 与 Csikszentmihalyi 在芝加哥艺术学院的实验发现，花更多时间探索、更换方案再动笔的"问题发现者"作品更受评委青睐，五年后艺术事业更成功；急于动笔者最易放弃该行业。分子生物学的研究区分"寻找证据"与"寻找假设"；工业设计研究显示问题空间与解决方案空间相互共同演化。然而当前大模型被训练为对边界清晰的问题直接给出答案，恰恰忽略了最难的部分。Almeida 称"最苦的教训"是：选对任务比数据、算力与算法更重要。Narayanan 提出应区分"自动化代理"与"协作代理"，二者在训练、评估与失效模式上应不同，而业界几乎只押注自动化。Acemoglu 提醒要追问"谁的利益、哪些人的利益"。作者主张发展协作式工具（如 SolveIt），并期待更多元的价值观参与塑造 AI 的未来路径。

---

## 9. 美光与苹果扩大合作，将量产美国制造的存储器芯片

**原文标题**: Micron and Apple expand partnership with American-made memory

**原文链接**: [https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/)

美光科技与苹果12月16日宣布达成多项战略协议，扩大双方长期合作。核心是为苹果自研5G基带芯片开发集成内存方案，产品将在美光位于弗吉尼亚州马纳萨斯的工厂制造，涉及约85亿美元直接采购承诺。该内存采用美光1α工艺，将是美国首次量产LPDDR5X，也是美国本土制造的最先进低功耗DRAM，预计2028年投产并延续至2030年以后。美光将追加逾10亿美元扩充马纳萨斯产能，使弗吉尼亚州累计投资超过35亿美元，支持逾3100个制造及社区就业岗位；并延续其在美国存储制造与研发领域超2500亿美元的投资承诺，目前需求持续超过供给。此举呼应苹果"美国制造计划"（AMP）及6000亿美元美国投资承诺，美光成为其最新AMP合作伙伴。苹果CEO约翰·特努斯表示，在消费类产品内存仍趋紧张之际，此为美国本土内存生产迈出的重要一步；美光CEO梅赫特拉称，双方将共同创新，支持未来苹果产品。

---

## 10. Muse Ember 1.1：Meta 最小、最高性价比的多模态模型

**原文标题**: Muse Ember 1.1

**原文链接**: [https://dev.meta.ai/models/muse-ember](https://dev.meta.ai/models/muse-ember)

摘要：Muse Ember 1.1 是 Meta 推出的体积最小、成本最低的多模态模型，专为高频、大规模的 Agent 工作流设计，可并行处理代码修改、工具调用、文档抽取等任务，原生支持文本、图像、音频与视频输入。它擅长多步骤自动化、视觉与 3D 原型构建及长输入快速处理，并可与 Muse Wonder、Muse Spark 搭配，按任务复杂度分配模型能力，用小模型做批量执行、大模型做规划推理与调度。Box、Cline、Oracle、Cloudflare、You.com 等合作方评价其在准确率、速度、token 效率和子任务执行上的优势，如尾部延迟快约 30%、p95 延迟 2.2 秒。基准测试中，其在 AutomationBench-AA（42.2）、Agents' Last Exam（66.4）、Terminal-Bench 4.1（54.0）、Arena-3D（1690 Elo）等指标上优于前代与 Claude Haiku 5.5、GPT-6 Luna。模型上下文窗口 1M，缓存输入每百万 token 0.002 美元、输入 0.07 美元、输出 0.35 美元。接入方式包括 Muse Code、Meta Model API、OpenRouter 与 Google Cloud，订阅分 5/15/50/200 美元四档，另有快速上手示例与开发指南。

---

## 11. Opensky：OpenAI Skydive 的开源替代品

**原文标题**: Opensky – Open-source alternative to OpenAI Skydive

**原文链接**: [https://github.com/saadkamal/opensky](https://github.com/saadkamal/opensky)

摘要：Opensky 是一款基于 MIT 许可的免费开源 AI 桌面智能体，支持 macOS、Windows 和 Linux（当前版本 0.8.0，安装包已签名并通过苹果公证）。用户可通过语音或文字指令让它打开应用、指向按钮、点击、滚动和输入。它支持多种模型接入：通过 Codex 使用 ChatGPT 订阅、Gemini Live 实时共享屏幕、OpenAI Realtime，或用 Ollama、MonstarX Studio 配合 Whisper 完全离线运行。内置的滚动、打开文件夹等命令可在本地执行，无需账号或 API 密钥；支持 macOS 辅助功能与录屏权限、Windows 与 Linux（X11、Wayland、Hyprland、niri 等）适配，并可在设置中审批每一步动作。项目提供 74 种语言的 README 与多语言界面。相比仅支持 macOS 26+ ChatGPT 桌面版的 Skydive，Opensky 跨平台、免费且可自选模型与本地处理。作者实测：本地 Whisper 加 ChatGPT 滚动指令延迟 266 毫秒；Gemini Live 请求标签约 1.31 秒；Qwen3-VL 2B 本地指向控件中位 1.14 秒。

---

## 12. Gemini Titanium：以前沿AI推进网络安全防御

**原文标题**: Gemini Titanium

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

谷歌DeepMind推出前沿网络安全模型Gemini Titanium，仅向通过新增“Fairwind Beacon”层级严格审核的关键基础设施运营方、盟国政府及授权红队与安全研究机构开放。该模型覆盖漏洞发现、漏洞利用、渗透测试、补丁生成、恶意软件逆向、安全运营和AI红队七大能力：在SEC-bench Pro达92.2% pass@1，ExploitBench PLUS实现63.5%的Chrome任意代码执行，SRE-Bench成功率99.2%。Chrome团队用其发现140个未知漏洞，Wiz的Red Agent在15分钟内完成关键绕过，Mandiant复现约99.05%程序代码。谷歌SecOps评测准确率85.2%，速度提升逾2.3倍。48小时早期测试中，五位研究员报告上百个零日漏洞。安全方面保留CBRN等核心防护，间接提示注入攻击成功率降至0.0%–0.3%。API定价为每百万输入token 6美元、输出30美元。

---

## 13. ClickHouse：新增 KDB 表引擎与 kdb 表函数

**原文标题**: ClickHouse: Add the `KDB` table engine and the `kdb` table function

**原文链接**: [https://github.com/ClickHouse/ClickHouse/pull/140426](https://github.com/ClickHouse/ClickHouse/pull/140426)

摘要：ClickHouse 新增实验性的 KDB 表引擎与 kdb 表函数（需 SET enable_kdb=1，源访问类型为 FILE），可直接读写 kdb+ 3/4 及 KDB-X 存于磁盘上的原生表：splayed 表、分区/分段数据库的表，以及序列化为单文件的表（仅可读取）。实现完全自研解析与压缩支持（q IPC、gzip、snappy、lz4、zstd），不依赖 kdb+ 及其库，不引入第三方代码；动机是补齐 KDB-X 通过 Parquet 交换数据的反方向，免去导出步骤。支持全部类型的向量、枚举与列表的两种格式、属性索引（s#、p#）、键控表、按日期/月/年/整数分区及分段数据库 par.txt，并对重复路径、非法分区定义、无效文件等严格校验。INSERT 可建表建分区并追加行，保持原有类型与符号表格式；支持 ORDER BY 声明排序键，利用 s#/p# 属性做二分与分组跳跃读取以只读所需行；支持 PREWHERE 先读条件列，并可结合行策略与 max_rows_to_read 等限制。服务端路径须位于 user_files_path 内，clickhouse-local 不受限；Replicated 数据库中受 only_replicated_engine 限制。CREATE TABLE AS kdb(...) 引入新钩子 checkNewTableDefinition 校验定义。附 56 项无状态测试覆盖类型、分区、压缩、排序键、PREWHERE、内存与并发等场景，无二进制样例文件。

---

## 14. SDR32——新一代 RTL-SDR 替代方案

**原文标题**: SDR32 – A Modern RTL-SDR Alternative

**原文链接**: [https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative)

SDR32 是一个低成本软件无线电接收机项目，旨在接替老化且替代品（如 MSi001）已停产的 RTL-SDR。其指标为 1 MHz–4 GHz（覆盖 2.4 GHz ISM 频段）、双通道 10 位 20 MSPS ADC、USB 2.0 高速接口，核心为 WCH CH32V467 RISC-V 单片机。技术上把 AD9201 的 10 位并行数据接入 MCU 的 DVP 摄像头端口，绕过 SPI/FPGA；USB 高速达 40 MB/s，实时带宽 8 位模式约 16 MHz、10 位约 10 MHz；借助片内 8 MB PSRAM 缓冲突发采集，并超频至 22 MSPS；±0.5 ppm TCXO 配 Si5351 提供各时钟。前端为 DVB-S2/电视调谐器加外置混频器与 ADF4360 本振。软件方面正在开发 C++/ImGui 的 Synapse 上位机，并兼容 SDR++、GQRX、SDR#。v0.2 板（改用 CH32V407）测试显示：20 MSPS 覆盖 26/38 点、25 MSPS 达 31/38 点（镜像抑制 18/18 通过，2450 MHz 平均 29.9 dB），10 MSPS/4 MHz 滤波覆盖 27/38 点，最高确认频率 4500 MHz，但 2800 MHz 与 4.8–5 GHz 仍失败，超频优势有待同等条件下验证。

---

## 15. 风雪酷暑、黑夜无阻：成为乡村邮递员

**原文标题**: Neither snow nor rain nor heat nor gloom of night: becoming a mail carrier

**原文链接**: [https://a.wholelottanothing.org/neither-snow-nor-rain-nor-heat-nor-gloom-of-night-becoming-a-mail-carrier/](https://a.wholelottanothing.org/neither-snow-nor-rain-nor-heat-nor-gloom-of-night-becoming-a-mail-carrier/)

作者因无聊想找份兼职，被当地邮局的“乡村邮递员”岗位吸引。通过在线伦理测试和邮政分拣小游戏后直接获聘，全程没有面试。培训如新兵训练营：早七点开始，迟到或打瞌睡即被淘汰，几乎无休息时间，术语和缩写满天飞，培训基地戒备森严如监狱。首周反复被警告工作艰苦且正值旺季，还提供心理援助热线。随车实习期间，他与一位十年老手同行，惊叹对方分拣、装车的极致效率，也认识到这份工作要同时处理二十件事，却正合自己偏爱效率与条理的性格。

他感慨邮政体系规模惊人：约70万人受雇、其中40万人参与投递，每周六天覆盖1.7亿个地址，超过加、英、德、法总和；机构始于1775年，自1980年代起基本不依赖纳税人资金。每天8点到岗分拣、编号包裹、装车，路线常需6至8小时、上千个地址。他也理解了集中信箱更高效、信箱长期不清空带来的麻烦，以及数百条邮政规则；并发现城市与乡村投递员规则不同、分属不同工会，办公室像被一条线分成两半。这是他首份工会工作，福利极佳：定期生活成本加薪，兼职却能享约每月300美元的全家医保；同时须遵守《哈奇法案》的政治言论限制。

---

## 16. 好事多保险（Allstate）持续遭人工智能工具攻击

**原文标题**: Allstate has been attacked almost continuously by AI tools

**原文链接**: [https://www.allstate.com/serviceupdate](https://www.allstate.com/serviceupdate)

摘要：好事多保险（Allstate）于2026年12月15日发布致客户公开信，董事长兼首席执行官汤姆·威尔逊（Tom Wilson）签署。信中表示，人工智能技术带来便利的同时也带来风险，过去数周公司持续遭到旨在入侵或瘫痪其技术系统的AI工具攻击，公司已积极防御并强化了网络安全防护，但为此不得不分批让部分操作系统（含客服系统）停机。公司启动了业务备份方案以处理理赔与客服业务，降低对客户的冲击，并撤销了滞纳金、恢复已过期的保单，确保客户不受财务损失或缺乏保障；若客户因此次攻击受到进一步影响，公司将予以补偿。作为领先的金融机构，Allstate还将呼吁对人工智能实施适当监管，并指出网络攻击如今已成日常现象，影响医疗、投资、失业救济等诸多领域。常见问题解答称：如确认客户敏感信息被访问，公司将提供针对性保护与协助；系统分阶段停机是提升网络安全防护的必要措施；预计网络安全威胁在可预见期内仍将增加，公司会持续防护，并在该页面更新最新信息。

---

## 17. Statular（YC S23 期）招聘创始工程师

**原文标题**: Statular (YC S23) Is Hiring a Founding Engineer

**原文链接**: [https://www.workatastartup.com/jobs/130698](https://www.workatastartup.com/jobs/130698)

摘要：Statular 是一家入选 Y Combinator 2023 年冬季批次（S23）的创业公司，目前正通过 Y Combinator 官方的创业招聘平台 Work at a Startup 招募“创始软件工程师”（Founding Software Engineer）。该职位属于公司早期核心工程岗位，通常意味着首批加入的技术成员之一，需参与产品从 0 到 1 的搭建、技术选型与架构设计，工作内容涉及前后端等多个方向，成长空间与期权激励较为可观。文中未披露薪资、办公地点、具体技术栈与申请条件等细节，有意求职者可前往 Work at a Startup 平台查看完整职位说明并直接投递。此类 YC 系初创公司多处于种子轮前后阶段，节奏快、职责广，适合希望深度参与产品打磨、愿意承担较高不确定性并接受早期风险的工程师。建议 applicants 在申请前了解公司产品方向与创始人背景，并在沟通中确认团队规模、融资状况与发展路径等关键信息。

---

## 18. 谁占满了我 iPhone 的“系统数据”？

**原文标题**: What's using all my System Data on iOS?

**原文链接**: [https://sebastian.io/blog/tracking-ios-storage-system-data](https://sebastian.io/blog/tracking-ios-storage-system-data)

作者 iPhone 14 Pro 一直停留在 iOS 18，“系统数据”反复从约 10GB 涨到约 50GB，大约每四个月复发一次，只能备份后抹掉设备再恢复。他找到排查方法：从苹果开发者网站下载并安装 “Disk Space Diagnostics (FSMetadata)” 日志描述文件（普通 Apple ID 即可，无需付费开发者账号），按说明断开电脑、开启飞行模式，在“设置>隐私与安全性>分析与改进”里点“快照文件系统元数据”，几分钟后生成日志；若 CrashReporter/MobileDevice 目录里找不到，可用 pymobiledevice3 的 crash pull 抓取 FilesystemMeta 文件。他用 awk/plutil 统计后发现 33.92GB 位于 /private/var/mobile/Library/Caches/com.apple.cache_delete/.../discardedCaches，其中 435 份 Google Photos（com.google.photos.mdd.downloads）已删除却未清理的缓存占 34GB，因被赋予 uchg/uappnd 标志导致内核拒绝删除。该缓存删除 bug 疑似 iOS 18.4 引入、iOS 26.1 修复、iOS 27 更彻底修复；有越狱用户发现此问题并写了清理脚本，但作者除重置手机外暂无删除办法。

---

## 19. OpenCode – 性能降级

**原文标题**: OpenCode – Degraded Performance

**原文链接**: [https://opencode.ai/status/](https://opencode.ai/status/)

摘要：该页面为 OpenCode 服务状态页，标题显示“性能降级”，但当前概览称所有系统运行正常。监测组件包括控制台（控制台 API、仪表盘/工作空间/密钥、请求日志）与推理服务（推理 API、Go 与 Go Plus 内置模型、按量付费模型、免费推理），并显示各方案近五分钟的中位首字延迟与吞吐（如 1.5 秒 / 115 tok/s、1.4 秒 / 122 tok/s、1.8 秒 / 171 tok/s）。近 90 天历史以 12 月 16 日事故最集中：多次出现错误率升高、上游供应商问题及响应变慢，持续 3 分钟至 5 小时不等，另有 153 条更早记录。页面说明：每分钟检测一次，考察此前五分钟的请求结果（含中途断流与首字过慢），因余额或用量限制被拒的请求不计为失败；每个方案的状态依据其近一周最常用的六个模型判定；“降级”指明显比例失败或响应显著变慢，“中断”指大多数请求失败或无响应；单次检测失败仅显示为降级，恢复后事故仍会短时保持。上游供应商故障以对用户的影响呈现，不点名具体供应商。另提供无需鉴权的 GET /api/status 接口，以 JSON 返回当前状态、事故与一周三小时粒度历史。

---

## 20. 将 Unix 动态链接器与 C 库解耦

**原文标题**: Decoupling the Unix Dynamic Linker from the C Library

**原文链接**: [https://arxiv.org/abs/2612.23815](https://arxiv.org/abs/2612.23815)

摘要：动态链接器（加载器）负责在程序运行前构建进程内存映像，其工作包括将共享库映射进内存、解析符号并完成重定位。在类 Unix 系统上，加载器与 C 库紧密耦合：若程序想使用自研加载器，就必须同时替换掉系统自带的 libc，维护代价高昂，这严重抑制了加载器相关的创新。本文表明二者可以分离。作者定义了一个小型公开接口：加载器负责加载、链接与线程局部存储（TLS），libc 负责其余全部功能。他们围绕该接口重构了 glibc、musl 和 FreeBSD 的 libc，保持 ABI 不变，并用各自的测试套件验证。为证明分离的价值，作者从零编写了一个可与上述三种 C 库协同工作的加载器，并为其加入三项新特性（如在加载时进行全程序分析以增强控制流保护），这些特性只需小幅修改加载器而无需改动 libc。借此，过去必须改动 libc 才能实现的加载器新构想，如今任何人都可在自己的程序中独立探索。

---

## 21. Ubiquiti 推出 UniFi Remote 与硬件 KVM

**原文标题**: Ubiquiti Introduces UniFi Remote and Hardware KVM

**原文链接**: [https://blog.ui.com/article/introducing-unifi-remote](https://blog.ui.com/article/introducing-unifi-remote)

摘要：Ubiquiti 发布全新远程访问解决方案 UniFi Remote，并同步推出配套的硬件 KVM 设备。该平台将屏幕共享、远程桌面以及新的硬件 KVM 功能整合为一个统一、流畅的整体方案，且无需额外授权费用。UniFi Remote 内置于 UniFi Site Manager 之中，用户可通过该平台直接从远程对设备进行屏幕查看与操作控制。此举使 UniFi 的管理能力从以往对客户终端设备的状态监测与可观测性，延伸到对设备本身的直接管理与运维，进一步简化了网络管理员在异地场景下的部署、排障与维护工作流程。

---

## 22. 谷歌向FTC支付10亿美元和解，并允许学校关闭AI模式

**原文标题**: Google to pay $1B, let schools opt out of AI mode in FTC settlement

**原文链接**: [https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/)

无法访问该文章链接

---

## 23. LoomNano：三个可从零开始训练的超小型 Transformer

**原文标题**: LoomNano: Three tiny transformers you can train from scratch

**原文链接**: [https://github.com/kaicianflone/LoomNano](https://github.com/kaicianflone/LoomNano)

LoomNano 是三个基于 Llama 架构、从零开始训练的超小型开源 Transformer（Apache 2.0），均可在 CPU 上运行。100K 模型仅 98,112 参数，负责八位数字的排序、反转、复制及四位数加减，可在浏览器离线演示，114,597 条测试提示全部答对。1M（110 万参数）与 10M 模型用柯南·道尔的福尔摩斯故事做字符级文本预测，1M 在单张 RTX 3060 Ti 上约 44 秒完成训练。基准以“比特/字符”衡量：福尔摩斯测试中 1M 为 1.9837、10M 为 1.6283，而 GPT-2（124M）为 1.5155、SmolLM2-135M 为 1.4485；WikiText-2 上差距更大（10M 3.3096 对 GPT-2 1.7691）。项目强调“玻璃箱”式透明：数据划分可复查（前十篇训练、第十一篇选检查点、《铜山毛榉》用于测试），并公布 Gutenberg 版本与校验和。适用于推理引擎调试、量化研究、硬件验证与教学；数字模型训练脚本会自动生成题目，无需下载数据集。

---

## 24. WebGL 2 实时渲染浏览器体积云

**原文标题**: Volumetric clouds in WebGL 2, rendered in real time in the browser

**原文链接**: [https://cloud-lab-lovis.vercel.app](https://cloud-lab-lovis.vercel.app)

摘要：该文主题为在浏览器中使用 WebGL 2 对体积云（volumetric clouds）进行实时渲染，即不依赖预烘焙贴图或离线渲染，而是通过着色器在 GPU 上实时生成并绘制具有厚度与光影层次的三维云层。所给正文内容极少，仅残留“Stop recording（停止录制）”这类录制控制文字，推测原文是配合屏幕演示录制的技术展示页面，具体实现步骤与代码未在正文中给出。就标题所示范围而言，此类方案的核心要点通常包括：基于 WebGL 2 的着色器能力、沿视线进行光线步进（ray marching）、用三维噪声或噪声纹理描述云密度，以及结合光照、散射与时间累积等技巧，在实时帧率下呈现云体的体积感与动态变化。若需完整的技术细节与可运行示例，需补充原文的正文、代码或演示链接。

---

## 25. Redis 如何用单线程事件循环保持高速

**原文标题**: How Redis Stays Fast with a Single-Threaded Event Loop

**原文链接**: [https://sushantdhiman.dev/blog/redis-decode-2/](https://sushantdhiman.dev/blog/redis-decode-2/)

本文是“Redis 源码解析”系列第二篇，聚焦 Redis 事件循环机制。作者先提出问题：单线程服务器逐个处理请求会让后来的用户长时间等待；改用多线程虽能并发，但每个请求都新建 OS 线程会消耗大量内存（C/C++ 约 8MB/线程，5000 线程即 40GB；Java 1MB，C# 1.5MB），这就是著名的 C10K 问题。由于请求处理中线程大多在空等磁盘 I/O，因此可让单线程遇到未就绪的连接时先将其放入等待队列，继续接受其他客户端，待 I/O 完成再回调响应。在 Linux 中一切皆文件，事件循环即以文件描述符为核心运作。接着结合 2009 年版 ae.c 源码讲解：三类函数指针（文件事件、时间事件、清理回调）、aeFileEvent 与 aeTimeEvent 结构、aeEventLoop 主结构，以及 AE_READABLE、AE_WRITABLE 等标志；并逐一分析 aeCreateEventLoop、aeCreateFileEvent（如网络子系统 createClient 注册 readQueryFromClient）、aeDeleteFileEvent、时间工具函数、aeSearchNearestTimer，最后开始讲解基于 select 的 aeProcessEvents。

---

## 26. Show HN：一款可以在上面“倒水”的地形图

**原文标题**: Show HN: A relief map you can pour water on

**原文链接**: [https://tactile.earth/cloudburst/](https://tactile.earth/cloudburst/)

摘要：该帖为 Show HN 展示项目，作者介绍了一款可交互的立体地形图（relief map）网页工具。与普通的静态等高线或平面地图不同，用户可在其上模拟“倒水”操作，让水依照地形高低起伏自然流动、汇聚，从而直观展示山脊、山谷、流域分水岭与河流走向等地貌与水文关系，适合地理学习、地形演示与水流模拟等场景。需要注意的是，本帖正文除标题外几乎没有其他内容（仅有一个字母“N”），因此关于该工具采用的具体技术栈（如 WebGL/着色器实现）、地形数据来源、开源地址以及作者的开发背景等关键信息均未提供，无法进一步展开。若需了解实现细节与访问方式，需查看原帖链接或作者补充说明。

---

## 27. 给我研究生编程语言课学生的几点临别感想

**原文标题**: Some final thoughts for the students in my grad programming languages class

**原文链接**: [https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/](https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/)

摘要：作者这是首次在加州大学圣克鲁兹分校开设研究生编程语言课（CSE210A），结课后向学生致谢，并特别感谢助教 Jonathan Castello 承担了作业设计、评分系统与大部分评卷工作。他希望学生养成“编程语言思维”：把解释器、类型检查器、编译器等“对程序进行程序的程序”视为典范，进而把日常计算问题看作语言设计问题。他赞同 Mike Hicks 对编程语言研究的界定，并补充一条更根本的信念：软件行为是可以被严格理解的——我们可像自然科学家那样观察真实的软件制品并建立小模型（如 TAPL 中的小语言）；Shriram Krishnamurthi 指出这些制品是人造的，故洞见可反哺设计。课程涵盖状态、多态、名字等难点，但未及并发。针对“LLM 已能生成软件，何须学 PL”，作者认为抽象与规约（类型系统、程序推断，引 Conor McBride）愈发重要；更重要的是，理解软件行为是对技术寡头的抵抗。他引用 Chris Martens：只要会写会想就能计算，无人能夺走；教育与人际关系最珍贵，并请大家直呼其名 Lindsey。

---

## 28. ZAP：通过“遗忘”维持稳定的上下文大小

**原文标题**: Zap Maintaining stable context size through forgetting

**原文链接**: [https://timkellogg.me/blog/2026/12/10/zap](https://timkellogg.me/blog/2026/12/10/zap)

摘要：作者改造 inkling-2-mini（26B，量化后跑在 oMLX 上），给模型加了 zap 工具：直接从 KV 缓存删 token 并禁止重算，因此不像 CLM 那样把上下文当可编辑文件、频繁失效前缀缓存而变慢变贵。但被删内容并未真正消失：推理块曾 attend 过它，信息已在潜空间纠缠残留，类似“PTSD”。于是策略是读大文件→推理提炼要点→zap 掉原文→只带精华继续。作者训练了一个 LoRA，教模型如何把 zap 与文件读取、推理块交织使用，并设“记忆力度”档位（低 8k／中 32k／高 128k token），超标不即时惩罚，让知识随时间缓慢压缩。在 168 张工单的模拟项目中，低档 6 次失误有 5 次发生在重启发布时。oMLX 被改为可直接丢 token、把 KV 缓存存盘数月、按 ID 找会话；LoRA 可反复重训而不丢对话。作者认为长期运行中大压缩是灾难，此法使记忆型 harness 趋于多余；代码在 GitHub，LoRA 在 HuggingFace，鲁棒性仍待改进。

---

## 29. 密苏里州州长宣布进入紧急状态，应对不断升级的网络威胁

**原文标题**: Missouri governor declares state of emergency over escalating cyber threats

**原文链接**: [https://governor.mo.gov/press-releases/archive/governor-kehoe-signs-executive-order-declaring-state-emergency-further](https://governor.mo.gov/press-releases/archive/governor-kehoe-signs-executive-order-declaring-state-emergency-further)

摘要：2026年12月15日，密苏里州州长迈克·凯霍就近期人工智能驱动、波及全国公私部门网络的网络安全事件，签署第26-23号行政令，宣布该州进入紧急状态，并指示州网络安全办公室评估一切必要措施与资源，以保卫该州关键网络基础设施。凯霍表示，该州网络安全办公室是全国典范、战绩良好，但面对日益复杂、持续的威胁不能被动应对，必须主动识别、遏制、调查、防御和修复威胁。目前州政府系统尚未发生数据泄露，但该行政令授权网络安全办公室保护州信息系统、合并网络及州数据中心，并要求各州机构全力协助、及时上报可疑事件。密苏里关键基础设施（政府、金融、教育、能源、电信、交通、公用事业、医疗及应急响应等）高度依赖互联系统的安全稳定。行政与管理局局长库尔特·谢弗称技术环境已被彻底改变，须立即行动以防中断和灾难性故障。此前该州就业安全局失业保险系统UInteract侦测到可疑活动与未授权访问尝试，首页部分功能与链接已被停用，劳工与产业关系部正与网络安全办公室昼夜协作加固安全。该行政令即刻生效，至2027年3月31日到期。

---

## 30. 吃意大利面的视觉文化

**原文标题**: The visual culture of eating spaghetti

**原文链接**: [https://www.europeana.eu/en/stories/the-visual-culture-of-eating-spaghetti](https://www.europeana.eu/en/stories/the-visual-culture-of-eating-spaghetti)

无法访问该文章链接

---

