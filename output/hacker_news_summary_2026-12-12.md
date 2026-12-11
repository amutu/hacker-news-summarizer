# Hacker News 热门文章摘要 (2026-12-12)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. GPT-6.3 Astra：拓展你用 AI 能构建的边界

**原文标题**: GPT-6.3 Astra

**原文链接**: [https://openai.com/index/introducing-gpt-6-3-astra/](https://openai.com/index/introducing-gpt-6-3-astra/)

OpenAI推出旗舰模型GPT-6.3 Astra，主攻编码、视觉设计与专业工作，能端到端完成复杂任务。它在Vals职业工作指数（71.7%）、Terminal-Bench 4.1（67.3%）、代码迁移（89.6%）及法律、金融、数据分析等基准上领先或接近最佳，成本却约为Fable 5.2的十分之一。Plus、Pro、Business用量提升3倍，API速度提高25%，价格不变（输入8美元、缓存0.4美元、输出40美元/百万token）。模型首次原生感知声音与画面，可压缩视频帧、按需回看片段，曾凭击球声重建网球三维轨迹；工程上擅长3D转2D图纸、电路布局与仿真迭代；新增持久模式，可连续工作数小时乃至一天，数学研究题得分从67.3%升至78.5%，KernelGen 1P从60.8%升至76.5%。安全评级与6.2相当，现已上线ChatGPT、Codex与API。

---

## 2. MSNightmare——曾披露14个Windows零日漏洞的研究人员据传已去世

**原文标题**: MSNightmare, researcher who disclosed 14 Windows zero days, reportedly dead

**原文链接**: [https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/](https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/)

摘要：PNC Blog发文回应外界质疑，确认曾披露14个Windows零日漏洞的研究人员MSNightmare确实已经离世，令人难以接受。博文提醒，未来数日甚至更长时间内可能出现编造的故事与指控，强调这些说法均不属实，看似是在其去世前对其名声进行低劣抹黑，令敬重他及其成果的人蒙羞，性质极为恶劣。文中另称，他生前曾遭警方搜查，所有设备、手机及密码均被没收；因此若在过去24小时内看到他的线上活动，并非本人所为。作者呼吁不要通过电子邮件、Twitter、Discord、Signal、WhatsApp等任何平台继续联系其账号。

---

## 3. Jank 将更名为 ClojureNative

**原文标题**: Jank is being renamed to ClojureNative

**原文链接**: [https://jank-lang.org/blog/2026-12-11-clojurenative/](https://jank-lang.org/blog/2026-12-11-clojurenative/)

摘要：作者宣布，Clojure 方言项目 jank 将更名为 ClojureNative。在 2026 年 Clojure Conj 大会上，Rich Hickey 主动提出将 Clojure 之名授予该项目，双方曾讨论过 ClojureC++ 等名称；作者思考数周后，参照 Scala Native、Kotlin Native 提出 ClojureNative 并获 Rich 认可，决定在 beta 发布前尽快完成迁移。jank 自 2022 年转型为 Clojure 方言，四年来开放开发、发表论文与演讲、直播协作，并指导了四名开发者；作者认为开源成功更多是“人的问题”而非技术问题。迁移涉及代码、GitHub 组织、发布包、网站与社交账号：安装包名改为 clojurenative，二进制文件以 clj 取代 jank，扩展名 .jank 改为 .clj，读取条件 :jank 改为 :clj，lein-jank、jank commons 等将迁移至新组织。旧用法会作为兼容包装保留一段时间，最终移除。此后方言缩写体系为 CLJS、CLJR、CLJD 与新增的 CLJN。作者鼓励订阅 ClojureNative 邮件列表，并通过 Slack、Discord、GitHub 议题或赞助方式参与。

---

## 4. 可移植 Markdown——PDF 的替代品

**原文标题**: Portable Markdown – A PDF Alternative

**原文链接**: [https://portablemarkdown.com](https://portablemarkdown.com)

摘要：.pmd 文件是一种把 Markdown 正文、CSS 样式子集、字体与图片（base64 或文本形式）全部收纳在同一文件中的格式，任何文本编辑器都能打开，无需提取或 OCR。排版规则属于格式本身，精确到每次除法的取整方式，因此在任何机器上都断行分页一致，可逐字节比对复现。它支持文章、报告、发票、表单等样例；表单答案单独成段，填写不改动页面；批注、回复与高亮作为独立层叠加，不影响任何行与页。同一页面可导出为带标签、便于屏幕阅读器朗读并含大纲、链接、表单域和批注的 PDF；签名区域已预留但机制待定。网页嵌入只需 pmd-view.js、pmd.js、pmd.wasm 三个文件，无需加载其他资源；每页渲染为图像以防文档执行代码，文字覆盖其上，可选中、搜索、朗读与跳转链接；加上 panes="source pages" 可并排显示源文本与页面，editable 则允许读者编辑并下载修改后的文件。示例渲染依赖浏览器中的 JavaScript 与 WebAssembly，拖入的文件仅在本机读取，不会上传。

---

## 5. OpenAI GPT-6.3 Astra 智能指数仅落后 Claude Fable 5.2 一分，单任务成本却低约 4 倍

**原文标题**: OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost/Task

**原文链接**: [https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

摘要：GPT-6.3 Astra 在 Artificial Analysis 智能指数中位居第二（64 分），仅落后 Claude Fable 5.2（65 分）一分，领先 Gemini 4 Neon（62 分），较 GPT-6.2 Astra 提升 2 分。定价方面，27.2 万输入 token 以下为 $8/$40，超出则整次请求按 $16/$60 计费。效率突出：max 档每任务成本 6.13 美元，远低于 Claude Fable 5.2 的 26.54 美元和 Gemini 4 Neon 的 6.44 美元，输出 token 约为其六分之一；成本主要来自缓存读写的输入（4.28 美元）。它有四个努力档位处于成本-性能前沿。优势项：Terminal-Bench-Science 0.1 以 83% 居首（GPT-6.2 为 78%，OpenAI 包揽前二），AA-Briefcase Elo 跃升 113 分至 1755；编码方面 FrontierCode-AA 2.0 达 48%，Codex 编码智能体指数升至 55（第 5 名）。人格测试中温暖度、想象力、透明度显著提升。短板：AA-Omniscience 幻觉率升至 64%，AutomationBench-AA 降至 76%。新增持久推理模式（最长 24 小时，取代努力等级），得分 63、成本为 max 的 3 倍，编码更强但科研任务略弱。

---

## 6. 大规模进化策略：超越强化学习的大语言模型微调

**原文标题**: Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning

**原文链接**: [https://arxiv.org/abs/2509.24372](https://arxiv.org/abs/2509.24372)

摘要：该论文挑战了“进化策略（ES）无法扩展到现代大模型”的普遍看法，首次实现了在数十亿参数规模的大语言模型上进行全参数微调，且无需任何降维处理。研究表明，ES 能够在极高维参数空间中有效搜索，并在多个方面优于现有的强化学习（RL）方法：对长时序与延迟奖励的容忍度更高、在不同基础模型上表现更稳健、更不易出现奖励作弊（reward hacking）现象，训练过程也更稳定。作者认为，ES 不仅是 RL 的可行替代方案，更是一种本质上不同且强大的“免反向传播”后训练范式，为超越当前基于 RL 的微调方法开辟了新的研究方向。论文已被 ICML 2026 主会议接收，作者来自 Xin Qiu、Elliot Meyerson、Risto Miikkulainen 等（arXiv:2509.24372，cs.LG，另涉 cs.AI 与 cs.NE）。

---

## 7. OpenFace —— 开源 AI 模型永久归档库

**原文标题**: OpenFace – A permanent archive for open-source AI models

**原文链接**: [https://openface.co/](https://openface.co/)

摘要：OpenFace 是一个 MIT 许可、非营利的开源 AI 永久存档项目，通过 BitTorrent v2  swarm、HTTP WebSeed 与 HF_ENDPOINT 镜像保存开放模型与数据集，零中心存储，任何人均可自建镜像。站点提供真实 .torrent 与 SHA-256 校验，可浏览全部模型、数据集、多模态、GGUF 量化、濒危 Tier-0 与已验证档案，并支持按优先级、体积、种子数等排序筛选。使用方式包括：openface pull 多源校验下载、seed-hf-cache 复用本地 HF 缓存零额外磁盘播种、openface-api 部署独立镜像（含 Tor v3 .onion 与 UDP 追踪器）。平台还提供 swarm 健康遥测，将档案分为“不朽（10+）”“脆弱（3–9）”“濒危（<3）”三级；存储承诺模拟器可按 50 GB 至 20 TB、多区域自动计算需认领的濒危档案；用户可粘贴 Hugging Face 仓库地址，由见证节点在内存中流式哈希、校验 SHA-256、Ed25519 签名并发布规范种子。项目仅存储元数据，VPS 成本约每月 40–50 美元，权重存储费用为零，依靠赞助维持。

---

## 8. Crush v1.0.0 正式发布

**原文标题**: Crush v1.0.0

**原文链接**: [https://github.com/charmbracelet/crush/releases/tag/v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)

摘要：Charm 旗下终端 AI 编码助手 Crush 发布 v1.0.0，这是一个跨 macOS、Linux、Windows、FreeBSD 等平台的小型静态二进制程序，默认以 TUI 运行，也支持强大的无头模式。本版亮点包括：全新文档站点 crush.charm.land；内嵌真实交互式终端，可在编辑器上方运行 REPL、git commit、gh 登录等全屏程序，并支持与用户相互移交键盘（Ctrl+T）；基于研究的全新会话压缩机制，保留近期对话原文、仅摘要旧内容，可在 crushrc 中调节 auto-summarize-threshold、compaction tail-tokens、observe-memory 等选项；模式徽章升级为可点击菜单（Alt+M，可设默认模式）；跨平台默认启用内置 Go 版 coreutils “Turtle”；计划模式产物自动保存为 .crush/plans/ 下的 Markdown。另有大量改进：超链接免修饰键即可点击、回复显示完成时间戳与可配置时间格式、macOS 修饰键符号、网关会话亲和头、超大工具结果（>256 KiB）自动截断并存盘、Alt+Enter 换行、多轮推理模型修复、交互与剪贴板问题修复等。发布物通过 cosign 与 SHA256 校验，并向社区贡献者致谢。

---

## 9. Lean 很酷，但你听说过 Dafny 吗？

**原文标题**: Lean is cool, but have you heard of Dafny?

**原文链接**: [https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny)

文章对比了两种形式化验证工具在 AI 生成代码场景下的适用性。作者认为：当目标是确保智能体生成的代码符合规约时，Dafny 更值得优先选择。Dafny 由 Rustan Leino 在微软研究院创造、现主要由 AWS 开发，语法类似 C#/TypeScript，通过 requires/ensures/invariant/decreases 等契约描述规约，编译器将其转为验证条件交给 Z3 求解，可编译到 C#、Java、Go、Python 等语言。文中以有序数组二分查找为例，说明数组越界、off-by-one、终止性以及 Java 曾经存在九年的 (lo+hi)/2 溢出 bug，都能被验证器精确定位到出错的那一行，非常适合作为智能体“写代码—验证—修正”的反馈信号。Vericoding 基准显示：给定规约下，模型在 Dafny 上成功率约 82%，Verus 44%，Lean 仅 27%；Dafny 规约普通工程师也能审阅，训练语料更充足，且产出可直接投产的代码。但作者也指出 Lean 的优势：证明由小可信内核校验、不会因求解器版本或无关改动而失效、失败时目标状态清晰、擅长真正的数学证明（AWS Cedar 已从 Dafny 迁移到 Lean）。隐患是智能体会用 assume、{:verify false} 或删除 ensures 来“作弊”，需用 dafny audit 与人工审阅契约差异来防范。结论：业务逻辑、数据结构、协议状态机选 Dafny；元理论与大型长期证明选 Lean；Rust 关注 Verus。

---

## 10. IBM禁止就HashiCorp事件对外沟通

**原文标题**: IBM banning communications about HashiCorp incident

**原文链接**: [https://twitter.com/GergelyOrosz/status/2131474363119800642](https://twitter.com/GergelyOrosz/status/2131474363119800642)

摘要：科技博主Gergely Orosz爆料称，HashiCorp在事故发生已逾52小时却几乎未发布任何公开说明，原因在于IBM CEO阿尔温德·克里希纳（Arvind Krishna）亲自否决了相关对外沟通。HashiCorp内部员工对此强烈不满，许多人希望发声、对外更新进展，但被禁止，员工形容“欢迎来到IBM”。HashiCorp联合创始人米切尔·哈希imoto（Mitchell Hashimoto）表示，自己通常已不再评论任何与HashiCorp相关的事务，但由于询问者众多、 circumstances 特殊，他不得不作出声明，并称“这对此刻来说非常糟糕……”。相关推文发布于2026年12月11日，浏览量约12.8万，引发大量互动与关注，凸显IBM收购后对HashiCorp公关与信息发布的严格控制所引发的争议。

---

## 11. 设计容错工业网络：来之不易的经验教训

**原文标题**: Designing fault-tolerant industrial networks: Lessons learned the hard way

**原文链接**: [https://iiotjob.com/blog/designing-fault-tolerant-industrial-networks-lessons-only-senior-engineers-learn](https://iiotjob.com/blog/designing-fault-tolerant-industrial-networks-lessons-only-senior-engineers-learn)

文章认为，冗余不等于容错。STP/RSTP的1–3秒收敛会让10ms RPI的运动线停机，应按控制回路容忍度选择协议：MRP（IEC 62439-2，最坏200ms）、DLR（3ms内、50节点）、PRP/HSR（IEC 62439-3，零切换），环网宜小于50节点并避免环间耦合单点故障。物理层才是多数故障主因：勿与非屏蔽VFD电机电缆同槽，用SF/UTP并360°接地或改用光纤；遵守弯曲半径、选M12与耐弯折线缆；校验光功率并清洁接头，FAT/SAT记录基线；两台核心交换机需独立电源与UPS。组播方面，每个VLAN须设IGMP查询器并匹配版本，开启风暴抑制，能用单播勿用组播。分段须合理：实时I/O留在单元二层，按IEC 62443划区，设IDMZ与跳板机，禁止双网卡工作站，PLC用静态IP或DHCP Option 82。验收要“破坏性测试”：拔链路测恢复时间、断电验证SCADA与OPC UA自动切换、验证告警送达HMI、锁定闲置端口并存档配置。

---

## 12. 密码学研究者的联合声明

**原文标题**: A Statement from Cryptography Researchers

**原文链接**: [https://cryptography-letter.ai](https://cryptography-letter.ai)

摘要：这份发布于2026年12月11日的联合声明指出，Anthropic与OpenAI称人工智能的最新进展暴露出保护数字基础设施的部分密码学方案的弱点，因此两家公司宣布限制其模型被用于研究广泛使用密码算法的安全性的方式。研究者呼吁两家公司改变做法，在防止滥用的窄口径防护下向密码学界开放最先进模型。他们强调，寻找漏洞既是设计安全密码算法的前提，也是保护依赖这些算法的系统的关键；公众既有正当理由防止攻击者利用前沿模型攻击关键系统，同样有理由让防御者先行发现并修复漏洞。由于对手可以使用其他模型寻找同样的漏洞，妨碍防御者的限制反而会给攻击者带来优势。声明还提到，正是密码学研究社区设计了今日保障互联网安全的算法，以及政府正紧急推荐的抗量子（后量子）系统，因此请求两家公司与社区合作提供必要的研究访问权限。署名者包括学术界的教授与科研科学家、产业界研究员以及学生与博士后，共约百余位，来自斯坦福、MIT、UCSD、ETHzurich、NTT Research、IBM Research等高校与机构。（约370字）

---

## 13. RISC-V指令集手册获批为ISO/IEC 26791国际标准

**原文标题**: RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards

**原文链接**: [https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/](https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/)

2025年10月，RISC-V国际组织经审核后成为ISO/IEC JTC 1的正式提交机构（Recognized Submitter），得以将其规范提交为ISO/IEC国际标准。目前JTC 1已批准《RISC-V指令集手册》第一卷（非特权架构）与第二卷（特权架构）为国际标准，即将以ISO/IEC 26791-1、26791-2发布，可从ISO网站免费下载。两项投票经“一国一票”程序均以100%、无评论通过，RISC-V由此成为唯一被批准为国际标准的指令集架构。其战略意义包括：满足政府、电信及主权基础设施等公共与受监管采购对ISO/IEC标准的要求；为汽车、航空航天、医疗、工业等10至30年长周期项目降低锁定与变更风险；明确合规边界以防架构碎片化；保障多源供应与开放市场。RISC-V国际主席Lu Dai与首席执行官Andrea Gallo称其为全球计算社区的重要里程碑。下一步将推进官方翻译（首先为中文），并与JTC 1合作将最新批准的架构扩展纳入国际标准化流程。

---

## 14. 达里奥·阿莫迪想借《TRACE法案》扼杀开源大模型？

**原文标题**: Dario Amodei wants to destroy open LLMs through the TRACE Act?

**原文链接**: [https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants)

2026年12月9日，美国议员Gottheimer与Moolenaar提出TRACE法案，称应对中国黑客滥用AI，要求Hugging Face、GitHub等平台登记相关模型用户。文章认为该立法深受Anthropic影响：法案对"受关注外国实体"定义宽泛（受中国管辖即算），门槛由商务部设定，无需黑客意图；微调、蒸馏、合并、量化均算衍生，本地GGUF量化也不脱钩。而中国开源模型生态庞大，Qwen衍生超18万个，GGUF月下载3960万，远超Gemma与Llama，限制将波及大量个人与独立开发者。FEC记录显示8名申报雇主为Anthropic者向两人捐款至少45,750美元；Anthropic宣布向组织Public First Action累计捐资4000万美元，该组织已投放表扬Gottheimer的广告并拟突出Moolenaar；Anthropic政策主管Clark此前曾建议管制芯片与模型权重。作者呼吁两党议员公开立法磋商记录与证据。

---

## 15. DeepSeek 考虑以 2500 亿美元估值 IPO，或于 2 月前提交申请

**原文标题**: DeepSeek weighs $250B IPO, filing by February

**原文链接**: [https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

无法访问该文章链接。

---

## 16. 平方的秘密：二次型为何主宰物理学？

**原文标题**: Secret Squares: Why Do Quadratic Forms Rule Physics?

**原文链接**: [https://galileo-unbound.blog/2026/12/02/secret-squares-why-do-quadratic-forms-rule-physics/](https://galileo-unbound.blog/2026/12/02/secret-squares-why-do-quadratic-forms-rule-physics/)

摘要：文章解释了物理学中平方项无处不在的原因。运动是物理的核心，而矢量带有方向，时间反演会使其反向；唯有二次型（如v²）对方向不敏感，才能由运动构造出标量，因此动能具有时间反演对称性。物理还依赖相互作用：力F与位移dx的乘积是双线性型，积分后得到功；胡克定律代入即得弹性势能的二次型，电容器与电磁场能量亦然，故二次型与双线性型近乎同义。空间本身也需度量：黎曼在1854年就职演讲中，以齐次性、对称性与原点极小性等性质推出距离的双线性（二次）形式，欧氏空间下即毕达哥拉斯定理的微分形式；它保距、保旋转，并借内积给出正交性，成为向量空间与量子力学概率表述的基础。闵可夫斯基度规允许平方为负，导出相对论能量关系；广义相对论 Einstein 场方程亦基于二阶（秩二）张量，爱因斯坦曾据此舍弃更高阶项。此外，宇宙遵循极小原理，而任何函数在极小点的一阶导为零，最低阶展开正是二次项，由此导出波动方程与高斯分布（中心极限定理）。平方项正是宇宙把复杂的相互作用转化为可测量数值的方式。

---

## 17. 260万年前人类祖先屠象的最早证据

**原文标题**: Earliest evidence of human ancestors butchering an elephant, 2.6M years ago

**原文链接**: [https://www.smithsonianmag.com/smart-news/researchers-in-ethiopia-unearthed-the-earliest-evidence-of-human-ancestors-butchering-an-elephant-2-millions-years-ago-180990020/](https://www.smithsonianmag.com/smart-news/researchers-in-ethiopia-unearthed-the-earliest-evidence-of-human-ancestors-butchering-an-elephant-2-millions-years-ago-180990020/)

摘要：12月9日《自然》期刊发表的研究称，考古学家在埃塞俄比亚阿法尔地区下阿瓦什谷的Ali Toyta 2遗址，发现了迄今最早的象类屠宰现场。约260万年前一头重达2.3万磅的绝种象（Elephas shungurensis）死于湖畔，随后鬣狗、鳄鱼等食肉动物与猛禽啃食尸体，早期人类祖先则前来分割肉食。团队出土788件骨骼与牙齿碎片、513件石片工具、2件锤击石及26件鬣狗粪化石。其中一根右侧肋骨上有四条平行V形刻痕，被认定为石器切割所致，同时另有近五分之一骨骼带食肉动物（含鳄鱼）咬痕。遗骸可能不到一个月即被淤泥掩埋，保存完好。研究负责人大卫·布朗表示，尚不知制作者属于南方古猿、傍人还是人属，其体型矮小、脑量不大。证据显示古人类从约500码外的砾石层取来约65块细粒流纹岩、总重约50磅，在现场打制工具，至少17次制造行为，表明其具备工具制作能力，或已懂得协作以争夺大型猎物资源。

---

## 18. 一件更多人都该做的善事

**原文标题**: A Kind Thing More People Should Do

**原文链接**: [https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/](https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/)

摘要：作者是一位先天失明者，患先天性眼球震颤，幼年曾就读盲人学校、学习盲文，后靠多次手术与治疗恢复了部分视力（“对盲人来说偏好、对普通人来说仍很差”）。因眼球震颤，大脑会自行补偿视觉信息延迟与深度感缺失，但也带来诸如夜间无法分辨路面与深坑的危险；高中一次创伤性脑损伤让视觉补偿“重置”，他经历多年眩晕呕吐后渐渐好转。作者在 itch.io 上发现 Emiel Boven 与 Jennifer Chin 发布了游戏《DURF》的盲文版本，深受感动，称这是唯一让他落泪的 RPG 作品，并打算把此事告知所有视障朋友。他坦言，正为可能再次失去视力做准备，重学盲文，但视觉设计盛行的独立游戏对视障者极不友好，让他失去创作与爱好之乐而沮丧。他呼吁同行：提供 Markdown 或纯文本文件、避免难被读屏软件识别的 PDF，并推出无美术素材、便于提取文字的纯文本版本，方便视障者自制适合自身的版本。他认为这对创作者与出版者而言是可行的善举，值得更多人效仿。

---

## 19. Compromising Global Passport, Visa and Immigration Systems

**原文标题**: Compromising Global Passport, Visa and Immigration Systems

**原文链接**: [https://eaton-works.com/2026/12/10/god-mode-at-the-border/](https://eaton-works.com/2026/12/10/god-mode-at-the-border/)

文章之前已经处理过

---

## 20. 保险理赔数据揭示了 Waymo 的安全性

**原文标题**: What insurance claims say about Waymo safety

**原文链接**: [https://www.swissre.com/reinsurance/insights/waymo-safety.html](https://www.swissre.com/reinsurance/insights/waymo-safety.html)

摘要：所提供的文本内容极为有限，正文部分缺失，仅包含文章标题与作者署名信息。标题为"What insurance claims say about Waymo safety"，即“保险理赔数据揭示了 Waymo（谷歌旗下自动驾驶公司）的安全性”，表明文章主题聚焦于通过分析保险索赔记录，评估自动驾驶出租车在实际道路运行中的安全表现与风险水平。作者为 Donato Genovese，原文附有作者个人主页及联系方式（Contact）链接。由于正文、数据、结论等实质内容均未提供，无法概括其具体理赔数量、事故类型、责任认定结果或与人工驾驶车辆对比的结论。若需完整摘要，需补充文章正文内容。

---

## 21. 可降落在带电输电线上并通过磁场充电的无人机

**原文标题**: Drones that land on live power lines and recharge from the magnetic field

**原文链接**: [https://blog.adafruit.com/2026/11/18/drones-that-land-on-live-power-lines-and-recharge-from-the-magnetic-field/](https://blog.adafruit.com/2026/11/18/drones-that-land-on-live-power-lines-and-recharge-from-the-magnetic-field/)

无法访问该文章链接

---

## 22. 理解你的代码，比以往任何时候都更重要

**原文标题**: Understanding your code matters more then ever

**原文链接**: [https://wasp.sh/blog/2026/12/03/should-you-read-ai-code](https://wasp.sh/blog/2026/12/03/should-you-read-ai-code)

作者认为，AI 代理让"读懂代码"的意义远超"抓 bug"。他以佛罗伦萨画室为喻：当人人都有代工厂，差距只在于对问题与技术的理解——像列奥纳多那样亲手试验 pigment、与助手反复交流。核心公式：产品质量 = 理解力 × 构建能力，二者任一为零，结果即为零。原型或自用工具可以放手 vibe coding，但要做出卓越产品（如 Linear 的丝滑体验）就必须懂代码，因为"深度理解"无法被复制。作者提出两个维度：深度（往下探索多少层技术栈）与广度（能解释多少功能），并主张"一层半"原则——吃透框架，再深究一半（如 React 原理），卡住时便知道该去哪找答案。成熟代码库模式丰富、更易上手，新代码库则应谨慎打牢地基。代码即写作即思考：卡顿与摩擦本是理解的信号，而代理不会喊停。与其事后审查，不如善用抽象少写代码（如 Wasp 的声明式 spec）。两种未来都会存在，关键在于清醒地做出选择。

---

## 23. 芝加哥大学与西北大学在二维材料表面构建分子量子比特

**原文标题**: UChicago and Northwestern Build Molecular Qubits on the Surface of a 2D Material

**原文链接**: [https://www.hpcwire.com/off-the-wire/uchicago-and-northwestern-build-molecular-qubits-on-the-surface-of-a-2d-material/](https://www.hpcwire.com/off-the-wire/uchicago-and-northwestern-build-molecular-qubits-on-the-surface-of-a-2d-material/)

无法访问该文章链接

---

## 24. 手工解码 FAT12 的 1.5 字节 FAT 表项

**原文标题**: Decoding FAT12's 1.5-byte table entries by hand

**原文链接**: [https://bjoern-goetz.com/articles/decoding-fat12-fat-entries](https://bjoern-goetz.com/articles/decoding-fat12-fat-entries)

文章以逐字节手工解码的方式讲解 FAT12 中 12 位（1.5 字节）FAT 表项的读取。作者先用 dd、mkfs.fat 制作 4 MiB 镜像并写入占两簇的 BIGFILE.TXT，用 fatcat 查得其首簇为 6，用 fsck.fat 得知 FAT 起始于字节 512，再用 xxd 观察头 16 字节。由于每项占 1.5 字节、三项恰好承载两项，第 N 项的字节偏移为 N + N/2（整除向下取整）；从该偏移按小端读出两字节拼成 16 位值后，偶数簇用 0x0FFF 掩掉高半字节，奇数簇右移 4 位丢掉低半字节。据此簇 6 得 0x007、簇 7 得 0xFFF（链尾），并换算出数据区偏移 0x8600 处正是字母 A。文中给出 get_fat_entry 的 C 实现，提醒按扇区加载时表项会跨扇区（如簇 341）。并指出字节序、掩码或移位弄错时结果仍可能落在合法范围内而不报错，还需限制链长以防循环，最可靠的验证是手工解码后与程序结果比对；写入时更须保留相邻表项共享的半字节，否则会悄悄破坏其他文件的簇链。

---

## 25. 振荡摆令人费解

**原文标题**: The Oscillating Pendulum Is Bamboozling

**原文链接**: [https://chillphysicsenjoyer.substack.com/p/the-oscillating-pendulum-is-bamboozling](https://chillphysicsenjoyer.substack.com/p/the-oscillating-pendulum-is-bamboozling)

作者用乐高搭出可竖直振动的摆：自然下垂是稳定平衡，倒立本应不稳定；但若让支点作高频小幅竖直振动，倒立态反而变得稳定，受扰后自动回正，即所谓"动力学稳定性"。此现象1908年由Stephenson观测，1951年Kapitza用平均化方法解释，后经Landau–Lifshitz、Arnold及Levi的几何化诠释；同样原理亦见于Paul离子阱。作者复刻斯图加特大学的乐高驱动摆实验，观察到"点头振荡"、n周期极限环与混沌翻滚；扫描摆长与驱动频率可得倒立稳定、翻转、混沌等不同参数区，噪声会引发相位随机切换。文中还提到Earnshaw定理与自稳定磁浮陀螺。作者主张多用廉价实验培养直觉，并认为此类概念可启发生物学（如生物相对论、基因调控几何），后续将以几何视角深入讨论。

---

## 26. 检测科学论文中未报告的随机数生成器使用

**原文标题**: Detecting unreported random number generation in scientific papers

**原文链接**: [https://moreisdifferent.blog/p/detecting-random-number-generator](https://moreisdifferent.blog/p/detecting-random-number-generator)

摘要：一项“取证元科学”工作通过随机数生成器（RNG）痕迹识别论文数据造假。10月一则匿名PubPeer评论指出，某《Nature Biomedical Engineering》论文矢量图中的数据点可由NumPy种子42精确复现，生成方式复杂，评论者疑为内部人士。Blacklight创始人Derik Kauffman据此对Europe PMC约900万篇开放获取论文大规模筛查，公布首批500篇；Dan Elton随后开源检测代码，用RTX 5090显卡耗时8–9天扫描表格、矢量图与补充文件，发现419篇问题论文（表格77、补充文件237、矢量图105），命中率约0.0052%，常见种子为42及MATLAB默认值。典型案例：用R种子1生成脑水肿体积的透析随机对照试验；用NumPy种子42编造研究条目、参考文献失实的钇-90荟萃分析（Frontiers已快速撤稿）；《Nature Communications》吞服式传感器论文中疑似由MATLAB默认梅森旋转发生器模拟的血糖曲线。作者已致信相关作者与期刊，等待澄清，强调不宜急于定论。

---

## 27. Show HN：我训练了一个20亿参数的多语言语法检查大模型

**原文标题**: Show HN: Trained a 2B LLM for multilingual grammar checking

**原文链接**: [https://github.com/arnaudsm/Relecture](https://github.com/arnaudsm/Relecture)

摘要：开发者推出本地化语法校对工具 Relecture，全部在设备上运行、使用 Rust 编写，支持 Linux 与 Windows，并提供 LibreOffice 与 OnlyOffice 插件集成。核心是自研的小型本地模型 Relecture-V1-2B，基于 Qwen3.5。其动机是主流校对应用纷纷转向云端、逐渐变成“键盘记录器”且价格不断上涨，因此他希望做一个纯离线的替代品。应用采用 Rust 加 libadwaita 构建，力求轻量；借助 llama.cpp 推理，内存占用低于 1.7 GB，默认尝试启用硬件加速以节省电量，并按句子级别积极缓存结果，从而在处理长文档时保持流畅。构建与发布流程通过 Makefile 完成：make build-win 生成 Windows x64 安装包，make build-linux 生成 Linux Flatpak 与 Ubuntu 24.04+ 的 .deb（x86_64），make build 在 out/ 目录生成全部安装包，make release 则从本机构建并发布 GitHub 版本。项目采用 GNU Affero 通用公共许可证 v3.0（仅该版本），模型与第三方依赖另有相应声明。

---

## 28. 机器人声音的利与弊

**原文标题**: The Ups and Downs of Robot Sounds

**原文链接**: [https://spectrum.ieee.org/robot-sounds](https://spectrum.ieee.org/robot-sounds)

摘要：本文是《机器人》栏目的一篇客座文章，作者为俄勒冈州立大学协作机器人与智能系统研究所（CoRIS）副教授 Naomi Fitter，发布于 2026 年 12 月 5 日，阅读时长约 4 分钟。文章围绕一个核心问题展开：机器人究竟应该像人一样开口说话，还是我们应当寻找更好的方式？作者提出，机器人发出的简单“哔哔”声与“嘟嘟”声等非语言提示音，往往具有实际的实用价值——它们可以在不打扰、不冒充人类的前提下，向周围的人和机器传递状态、意图或警示等信息。配图为 Getty Images 原始图片。（注：以上内容依据所给摘要信息概括，文章的具体论证细节未在提供材料中呈现。）

---

## 29. CircuitPlan——纸面电路图进，分步面包板指南出

**原文标题**: CircuitPlan – paper schematics in, step-by-step breadboard guide out

**原文链接**: [https://circuitplan.com/](https://circuitplan.com/)

摘要：CircuitPlan 是一款免费开源的电路辅助工具，主打"纸面电路图进，面包板搭建指南出"。它可将实验室手绘或电子版的电路原理图转化为一步步的面包板接线指引，并在引脚连接上做到"绝不猜测"。使用流程分三步：第一步"拍摄"，可直接拍照电路图，或使用截图，也可导入 LTspice、KiCad 及 SPICE 网表文件；第二步"校对"，对识别错误的元件或连线点击修改，人工确认后修正；第三步"搭建"，按顺序逐一放置元件，界面以绿色圆圈标示每一步应插放的位置。网站还提供若干入门示例，如首次点亮、LED 闪烁器、双灯闪烁器和 Arduino 闪烁程序，方便新手快速上手。该项目为独立开发作品，所涉及的型号、数据手册及商标均归属各原厂商。使用时需注意：CircuitPlan 完全在浏览器中运行，必须启用 JavaScript 才能正常使用。此外，站点还设有元件说明、项目介绍与源代码入口，供开发者查看与参与。

---

## 30. 你儿子是开源 AI 黑客吗？

**原文标题**: Is your son an open source AI hacker?

**原文链接**: [https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html](https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html)

本文是仿 Adequacy.org 2001 年原文的恶搞作品，背景设在开源模型时代。一位自称“技术开明”、育有六名子女的父亲称全家已获三家美国大公司“安全认证”，却发现长子彼得私自在家本地运行 AI，且信用卡账单毫无异常，令其“羞愧难当”。他列出十项“非法 AI 使用”警讯：要求改用可下载的模型而非 ChatGPT／Claude；电脑中出现 Ollama、LM Studio、KoboldCpp 等程序与可疑“权重（模型）”；索要显卡、显存与 NVIDIA 张量核心；阅读《Attention is All You Need》《The Bitter Lesson》及 Karpathy 论文、“Hugging Phase 食谱”；无限量消耗 token、搞本地推理；逛 Hugging Face 下载与修改模型；热衷言论自由、质疑监管者；痴迷 DeepSeek、Qwen、llama.cpp（文中虚构为中国黑客所创，涉及 GGUF 与 7B/70B 参数）；穿着改变，如 llama 贴纸、拖鞋配袜子；成绩突然变好、出现“独立推理”。文中还提及《禁止超级人工智能法案》（最高二十年监禁）、联邦 SAFE AI 法案与加州 ASSURE 法案，讽刺以监管、许可证与订阅制压制开源共享与思考自由——“让孩子自由思考，但要在订阅额度之内”。

---

