# Hacker News 热门文章摘要 (2026-12-04)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Prelude 9B：首个欧洲开源大模型

**原文标题**: Prelude 9B open European model

**原文链接**: [https://openeurollm.eu/blog/prelude-announcement](https://openeurollm.eu/blog/prelude-announcement)

OpenEuroLLM联盟正式发布首个模型Prelude 9B，这是一个全开源（Apache 2.0协议）的稠密文本基础模型。该模型基于Qwen 3架构（36层、decoder-only、RoPE、WSD策略），在意大利Leonardo超级计算机上使用1024块GPU、约10万亿tokens训练而成，配备自研256k BPE分词器，支持欧洲多语言。训练数据涵盖35种语言，由80%英语/数学/代码与20%其他语言构成，来源包括DCLM、Nemotron-CC、FinePDFs等语料库。多语言基准测试（Belebele、Global MMLU、INCLUDE等）中表现优异，与同规模开源模型竞争力相当。Prelude目前为纯基础模型，未经指令微调或安全对齐，不具对话能力，不可直接作为聊天机器人使用，知识截止2025年底。项目全面开源模型权重、训练数据、代码、日志及评估结果，支持transformers、vLLM、SGLang等框架，计划数周内发布指令微调版本。该项目由欧盟数字欧洲计划资助。

---

## 2. NixOS 26.11 发布

**原文标题**: NixOS 26.11 Released

**原文链接**: [https://nixos.org/blog/announcements/2026/nixos-2611/](https://nixos.org/blog/announcements/2026/nixos-2611/)

NixOS 26.11"Zokor"正式发布，由Scrumplex和yayayayaka担任发布经理。该版本将获七个月安全更新支持，截止2027年6月30日；上一版本26.05"Yarara"已弃用，将于2026年12月31日停止更新。本次发布汇聚3348位贡献者、73910次提交。Nixpkgs新增8486个软件包，更新23965个，移除3098个过时包；NixOS新增135个配置模块及2276个配置选项，同时移除36个模块和759个选项。GNOME升级至51版本，GCC更新至16，LLVM保持21。发布团队特别致谢了参与编辑发布说明的raf与Ross George、设计发布标志的Yohann Boniface，以及基础设施团队和Nixpkgs预发布团队，并表示期待下一版本NixOS 27.05"Axolotl"的到来。

---

## 3. 开放权重模型与前沿差距有多大？

**原文标题**: How Far Behind Are Open-Weight Models?

**原文链接**: [https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)

作者借助Artificial Analysis的Progress Index v1，量化了2024年5月至2026年12月间开放权重模型与专有前沿模型的性能落差。其方法为：在每个开放权重模型权重公开之日，回查专有模型首次达到或超越同等评分的日期，二者之差即为"发布滞后"。

数据显示，多款旗舰开放权重模型发布时落后专有前沿约2至6个月：Llama 3.1 405B落后71天，DeepSeek-R1落后130天，Kimi K3落后95天，Amazon Ergo落后175天。

截至2026年12月3日，Claude Fable 5.2以368分领跑专有前沿。开放权重方面，Kimi K3.1 Pro以337分居首，对应Claude Fable 5.1九十三天前的水平（约3个月），其权重11月4日公开时滞后为64天；Amazon Ergo以323分领跑美国开放权重，对应Claude Fable 5一百七十七天前的水平（约6个月）。中美开放权重领先者之间由此拉开约3个月的代差。作者亦指出，各实验室可能已在内部私有模型上更早触及这些分数。

---

## 4. COBOL 版 Laravel

**原文标题**: Laravel for COBOL

**原文链接**: [https://github.com/pihedy/laravel-cobol](https://github.com/pihedy/laravel-cobol)

本文为一个名为"COBOL 版 Laravel"的非官方讽刺项目文档，声称将 Laravel 框架理念移植到 COBOL 语言，口号为"自信交付，理解可选"。核心理念是：AI 时代开发者无需读懂代码，而 COBOL 的冗长（一个端点 188 行，PHP 仅 1 行）反而为 AI 代理提供了更丰富的上下文。项目以 COBOL 语法实现了路由（PROCEDURE DIVISION 声明）、类 Eloquent ORM（VSAM 文件驱动）、中间件（PERFORM VARYING 洋葱模型）、Blade 模板及 RACF 认证等功能。性能测试显示，在同等 5 美元 VPS 环境下，COBOL 版吞吐量低于 PHP 版（80 vs 137 请求/秒），但 p99 尾部延迟更优（约 250ms vs 700ms），作者戏称这是"六十年批处理训练出的稳定性"。项目提供仿 Laravel 的 CLI 工具 cobtisan，支持路由生成、控制器脚手架、数据迁移与测试，路线图显示多数功能仍待 AI 代理完成。文档明确声明本项目与 Laravel 官方无任何关联，纯属恶搞与评论。

---

## 5. Tailscale v1.106 引入后量子密钥交换

**原文标题**: Post-quantum key exchange in Tailscale v1.106

**原文链接**: [https://tailscale.com/blog/pqc-key-exchange](https://tailscale.com/blog/pqc-key-exchange)

2026年12月2日，美国国家安全局（NSA）发布声明，建议加速向_post-quantum cryptography_（PQC）过渡，并指出前沿AI实验室已私下披露影响现有加密系统安全的新发现。Tailscale借此契机，在v1.106版本中推出后量子密钥交换，作为其PQC转型的第一步。核心改动为混合握手机制：两台v1.106及以上版本的设备在建立隧道时，会在标准WireGuard握手基础上额外执行一次临时ML-KEM-768密钥协商，策略类似主流浏览器在TLS中采用的做法。只要WireGuard或ML-KEM-768其中任一算法未被攻破，密钥即保持安全；若对端版本较旧，则自动回退至标准WireGuard握手。此次升级旨在抵御"先收集、后解密"攻击——攻击者即便已录下当前流量，未来也须同时攻破两套体系方能还原密钥。协议变更已通过密码学家Deirdre Connolly审核。Tailscale强调，这仅是PQC过渡的起点，后续仍将持续推进相关工作。

---

## 6. Rex 现已面向所有人开放

**原文标题**: Rex is now available to everyone

**原文链接**: [https://www.superlogical.com/updates/rex-available-to-everyone](https://www.superlogical.com/updates/rex-available-to-everyone)

Rex 正式取消等待名单，无需邀请或注册即可下载使用。这款"魔法终端"将终端前端与多路复用后端合一，公测两个多月吸引近14万人参与，如今已有数万用户将其作为日常工具。目前已覆盖 macOS 原生应用、iOS 设备远程连接，以及 Linux、Windows、FreeBSD 服务器端。核心亮点包括：原生流畅界面、命令面板、Activity Mode 进程分组与通知、跨设备复制粘贴、断线或重启后会话自动恢复，支持 SSH、Unix 套接字及 Tailscale 连接。Rex 专为 AI 代理与脚本设计，提供 CLI 和 Lua 接口，可远程启动命令、读取屏幕输出、监听事件，并通过开放协议标识进程状态。Rex 完全免费、无需账号、支持自托管，且不含任何遥测或数据收集。未来 Windows 原生版仍处于 alpha 阶段，预计2027年初正式发布；Linux 原生客户端也将于新一年推进。

---

## 7. MiniMax M4 模型发布

**原文标题**: Introducing MiniMax M4

**原文链接**: [https://github.com/MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

MiniMax-M4是一款即将开源权重的原生多模态混合专家（MoE）模型，拥有2.74万亿总参数、每token激活66B参数及100万token上下文窗口。该模型通过深度模型-系统协同设计最大化计算效率，采用硬件感知设计将训练与推理负载推至硬件功率上限，实现高计算利用率。针对异构硬件的HBM容量瓶颈，模型引入MiniMax稀疏注意力2（MSA2）与MFlashKV技术，可将运行时KV缓存直接卸载至SSD而不增加延迟。在强化学习阶段，采用"先扩展后收缩"策略：跨多集群与领域专家并行训练专用模型，再通过多教师在线策略蒸馏（MOPD）将各能力整合为统一模型。评测表明，M4在长周期编码与智能体任务上表现突出，推动开源模型智能前沿；同时具备高推理效率——在昇腾950DT加速器上，M4的吞吐量与延迟表现优于GB300上运行的许多小型开源模型。

---

## 8. Cloudflare将于2027年实现全面后量子加密

**原文标题**: Cloudflare will be fully post-quantum in 2027

**原文链接**: [https://blog.cloudflare.com/project-quantum-leap/](https://blog.cloudflare.com/project-quantum-leap/)

Cloudflare宣布将全面过渡到后量子密码学的目标从2029年提前至2027年。自2016年起，Cloudflare持续推动后量子安全：2017年发布开源后量子代码，2022年面向所有用户免费提供后量子加密，目前73%的浏览器连接已采用后量子加密。此次加速源于AI加速量子研究带来的新风险，以及美国NSA、CISA等机构联合声明要求行业尽快升级数字基础设施。迁移分两步：先升级加密以抵御"先存储后解密"威胁，再推进认证（MTC证书与JWT）。新时间线为：2026年底内部证书机构支持后量子密码；2027年一季度发行首批基于MTC的后量子证书；二季度全面支持后量子TLS、SSH及JWT；年内所有产品与基础设施完成迁移。对使用Cloudflare的用户，即使自身服务器尚未升级，访客到Cloudflare的连接已默认启用后量子加密，源站也可经Cloudflare Tunnel获得后量子保护。所有后量子功能均免费提供，Cloudflare将联合标准组织、厂商及开源社区，共同推进整个互联网的后量子过渡。

---

## 9. S3 虫洞上线

**原文标题**: Launching S3 Wormhole

**原文链接**: [https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html)

Craig Percival 以 AWS 官方博客风格发布 S3 Wormhole——一种利用 EC2 与同区域 S3 间数据传输免费的特性，将跨可用区流量经 S3 中转以规避 0.02 美元/GB 跨 AZ 传输费的技术方案。原理为：源 AZ 端点将流量写入 S3 对象，目标 AZ 端点读取后注入 EC2 网络。性能上，基于 Graviton4 的 c8gn.8xlarge 实例实测可达 10 Gbps TCP 与 41.2 Gbps UDP 吞吐；10 Gbps 流量经 Wormhole 每小时仅 5.92 美元，较直连 90 美元节省 93%。但限制颇多：须用网关 VPC 端点而非 NAT 网关；每对象数据量需不低于 270 KB 方划算，对应最低吞吐 86.4 Mbps；固有高延迟须配合 BBR 等拥塞控制算法；安全组须以 IP 或 CIDR 配置而非引用；且仅限单区域内部，跨区域仍产生费用。文章末尾 FAQ 以幽默口吻明确声明：这不是 AWS 官方服务，作者以个人身份发布，未经公司授权，风格戏仿而技术细节严谨。

---

## 10. 斯特勒海牛：人类导致的首个海洋哺乳动物历史灭绝

**原文标题**: Steller's sea cow: First historical extinction of a marine mammal at human hands

**原文链接**: [https://www.nhm.ac.uk/discover/stellers-sea-cow-first-historical-extinction-of-marine-mammal-at-human-hands.html](https://www.nhm.ac.uk/discover/stellers-sea-cow-first-historical-extinction-of-marine-mammal-at-human-hands.html)

摘要：斯特勒海牛是人类活动导致的首个有历史记载的海洋哺乳动物灭绝案例，也是人类世（Anthropocene）的重要标志事件。该物种由德国博物学家斯特勒于1741年在白令海沿岸首次进行科学描述，是一种体型庞大的海洋哺乳动物，其形态在现生生物中已无近似物种。令人震惊的是，从被正式发现到彻底灭绝仅历时约27年，人类的过度猎杀在极短时间内将这一独特物种从地球上完全抹去。斯特勒海牛的迅速消亡深刻揭示了早期人类活动对海洋生态系统的巨大破坏力，也警示着当今世界生物多样性面临的严峻威胁。作为首个因人类之手而灭绝的海洋哺乳动物，它的故事成为生态保护与可持续发展讨论中不可或缺的历史镜鉴，提醒人们反思人类与自然的关系，珍视并守护地球上现存的海生物种。

---

## 11. 男子用AI为1994年吉普切诺基装上"大脑"

**原文标题**: Man Hooks Up His 1994 Jeep Cherokee to ChatGPT

**原文链接**: [https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding](https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding)

摘要：穆罕默德·祖拉利此前曾借助Claude AI通过加州车辆排放检测，这次他将AI与爱车的结合玩出了新花样。他利用ESP32微控制器和继电器模块，将一辆1994年款吉普切诺基的电气系统与Claude及ChatGPT打通，实现语音指令操控车辆。他先用AI将348页的工厂接线手册精简提炼，随后接入44根线路、安装多组继电器，使车窗、后视镜、车灯、点火等原厂功能均可由AI控制，并新增空调、巡航控制、多媒体等功能的手机遥控（借助Apple CarPlay）。此外，他还实现了实时数据读取与诊断，并利用蓝牙近程感知编写了位置自动化程序，例如靠近车辆自动落锁、系上安全带即自动启动发动机。相较于上次用Claude读取并改写整车代码以应对排放测试，本次项目虽在难度上未必更高，但趣味性更胜一筹。文章指出，只要有足够的创造力和动手能力，AI已为汽车硬件改装打开了近乎无限的可能。

---

## 12. 面向2006年PS3的裸机C语言大模型推理引擎（150.7 tok/s，较llama.cpp提速137倍）

**原文标题**: Bare-metal C LLM engine for a 2006 PS3 (150.7 tok/s, 137x llama.cpp)

**原文链接**: [https://github.com/veniallc/cell-llm](https://github.com/veniallc/cell-llm)

该项目（cell-llm）是面向2006年PS3 Cell处理器（1颗PPE+6颗SPU，215MiB XDR DRAM）的纯C语言大模型推理引擎，从零编写，不依赖llama.cpp、CUDA或任何ML框架。运行SmolLM2-135M-Instruct（Q4量化，全量驻留XDR DRAM），峰值解码达150.72 tok/s，预填充185.8 tok/s，较同机优化llama.cpp（1.10 tok/s）提速137倍，较默认llama.cpp（0.23 tok/s）提速655倍。核心技术包括：Q4×Q11整数SPU mpya矩阵运算消除浮点瓶颈；128字节DMA对齐使XDR带宽达17.36 GB/s；融合SwiGLU与GQA配对Q8 FlashAttention-2；零系统调用MMIO邮箱调度SPU；PPE端AltiVec向量化RoPE与LayerNorm。SPU机器码仅24.7KiB（llama.cpp为12MB），原生编译约2秒（llama.cpp约60分钟）。内置终端聊天、Web Chat及OpenAI兼容SSE服务端，MIT许可证。

---

## 13. 一切软件皆烂

**原文标题**: All software sucks (2007)

**原文链接**: [https://harmful.cat-v.org/software/](https://harmful.cat-v.org/software/)

本文（2007年）以Al Viro、Hoare、Ken Thompson等计算机科学家的名言开篇，指出超过90%的代码是垃圾，复杂性是软件万恶之源，简单性才是最宝贵的品质。文章主体为一张"有害技术"与"较优替代方案"对照表：以JSON/纯文本替代XML/YAML，以9p替代NFS/SMB，以C/Go/Limbo替代C++/Java/Python/Ruby，以CSP风格并发替代POSIX线程，以rc/awk替代Perl，以Plan 9工具替代GNU Coreutils，以OpenBSD替代FreeBSD/NetBSD，以Git/Hg替代SVN，以DjVu替代PDF/EPUB，以ISC/BSD/CC0替代GPL等复杂许可证。此外，文章将Unicode BOM、IDN、Unix动态链接、POSIX locale、Flash、GNOME/KDE、Boost、UML列为"完全多余无用、无需替代"之物。文末引JWZ软件膨胀定律——"程序终将膨胀到能收发邮件"——并强调"不实现功能比实现功能更难"，呼吁全行业践行"Worse is Better"的极简哲学。

---

## 14. 展示 HN：ArkType 3.0——基于集合论的预编译 TypeScript 验证器

**原文标题**: Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator

**原文链接**: [https://arktype.io/docs/blog/3.0](https://arktype.io/docs/blog/3.0)

ArkType 3.0 正式发布，同时实现 TypeScript 验证器中最快、最小、上手最速。核心特性为预编译：构建时通过插件将每个类型定义编译为独立验证器，原有定义无需改动。性能上，预编译版在 32 个场景中中位数快于 Zod 4 达 15 倍、快于 Zod 4 的 z.compile 达 5.3 倍；体积仅 1.19 kB（gzip）。底层以集合论归一化约束：自动判别联合类型、合并冗余检查、构建期拦截矛盾定义，无需手动声明判别键。迁移路径极低：AI agent 一条命令加一句提示词即可完成 Zod 到 ArkType 的自动转换，且 Zod 模式可在 ArkType 中混用，支持逐文件渐进替换。生态兼容 Standard Schema，tRPC、TanStack Form、react-hook-form 等无缝接入。主要代价为引入一次性构建插件；纯动态定义保留为运行时孤岛，不阻碍预编译。

---

## 15. Show HN: ArchLang——用代码定义建筑平面图，编译输出 SVG/DXF/PDF

**原文标题**: Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF

**原文链接**: [https://playground.archlang.uk/](https://playground.archlang.uk/)

ArchLang 是一款"平面图即代码"工具，用户以少量代码描述建筑布局，编译器自动生成带尺寸标注的精确平面图，并输出 SVG、DXF、PDF 等格式。示例项目"小径屋"仅用 64 行代码即定义了客厅/厨房（27.3㎡）、浴室（8.3㎡）和卧室（13.2㎡）三间房，净面积 45.05㎡。工具内置多视图与功能模块：平面图、3D 视图、面积数据、合规检查、路径分析、工程量统计、代码 Lint 及家具/拓扑优化建议。核心亮点在于 AI 集成：AI 生成 ArchLang 代码，编译器渲染图纸并自动报告问题。此外支持"意图验证"工作流——将设计需求以 JSON 写入设计简报，通过 `arch validate --intent` 与 `arch score --brief` 对方案进行对照校验和量化评分，实现从需求到图纸的全链路管控。

---

## 16. 2030年的Object Pascal会是什么模样？

**原文标题**: What Could Object Pascal Look Like in 2030?

**原文链接**: [https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/](https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/)

摘要：RemObjects的Dave Millington在EKON 2026大会上发表了一场关于Object Pascal未来的演讲。他以Free Pascal社区"语言无需改变"的声明为引子，借Haskell社区从危机到自我革新的历程作类比，追问Pascal社区是否也能进行类似的反思与对话。演讲核心围绕一个关键问题：如何让Pascal吸引外部新开发者、实现增长？Millington提出用可见性、社区活跃度、声誉和"显著性"（即开发者是否记得Pascal的存在）四个维度评估语言生态，并指出TIOBE等指数的数据存在疑点。他引用MVP Olaf Monien的观点，呼吁社区避免自满的"气泡"思维，主动关注.NET、TypeScript、Go、Rust等语言的演进。整场演讲基调兼具批评与希望——批评在于Pascal社区可能对外部变化感知不足，希望在于Pascal的理念本身具有时代价值，关键不在于推翻语言，而在于让现有特性以现代方式呈现，从而在AI时代保持竞争力。演讲最终落脚于"机会"与"社区"两个关键词，呼吁所有Pascal阵营（Delphi、Free Pascal、Oxygene）共同推动语言生态的开放与成长。

---

## 17. Rex 现已公开发布

**原文标题**: Rex is now publicly available

**原文链接**: [https://www.superlogical.com/rex](https://www.superlogical.com/rex)

Rex 是由 Ghostty 团队打造的全新跨平台终端，基于 libghostty 构建，支持 macOS、Windows、iPhone/iPad、Linux 及 FreeBSD。其核心创新在于自研多路复用器与协议，会话运行于 Rex Server 上，断开后自动保持，任意设备可即时接管，使远程机器如同本地。Rex 具备程序自动重启恢复、原生进程状态感知（工作中/等待中/已完成）、键盘优先操作、跨设备剪贴板共享、丰富主题等特性。在自动化方面，Rex 提供完整 CLI 接口（rex run/wait/capture/send/events）及 Lua 脚本引擎（rex do），AI 代理与 CI 流程可直接驱动终端面板，无需屏幕抓取或脆弱启发式解析，支持在任意主机上启动、等待、读取并传递结果。会话自动标记状态，阻塞任务主动提醒用户。创始团队来自 HashiCorp、Heroku、Vercel 等公司，拥有数十年开发者工具经验。Rex 定位为开放平台，终端是首个应用，后续将推出更多能力。

---

## 18. 她逛遍纽约城万家小店（2024）

**原文标题**: This Lady Is Hitting Every Shop in NYC (2024)

**原文链接**: [https://annekadet.substack.com/p/locavore](https://annekadet.substack.com/p/locavore)

纽约33岁的Caroline Weaver自2022年5月起踏上"逛遍纽约所有独立小店"的壮举，目前已走访14,000家，目标为约17,000家。她每日步行10至16英里、拜访约200家店铺，累计行走1,920英里，覆盖曼哈顿、布朗克斯、皇后区、布鲁克林及史泰登岛。此举旨在创建"Locavore Guide"——纽约首份独立小店在线目录，涵盖21个大类、222个子类。Weaver此前经营过纽约唯一的铅笔专卖店，现于格林威治村新开"Locavore杂货店"，专营纽约100英里内本地品牌产品，约700种商品来自130个本地品牌，且不接受线上订单。她来自俄亥俄小镇，13岁初访纽约便立志定居，认为线下购物能增进社区联系，希望鼓励居民多逛本地店铺。目前该目录日均访客仅约300人，推广仍具挑战。本期刊物《CAFÉ ANNE》订阅量季度增长10%至12,760人，付费订阅达392人。

---

## 19. Show HN: Nixorium——基于 NixOS 的机房集群管理，已在我校实验室日常使用

**原文标题**: Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs

**原文链接**: [https://github.com/giovantenne/nixorium](https://github.com/giovantenne/nixorium)

Nixorium 是一个基于 NixOS 的机房管理工具，2024 年诞生于意大利一所学校实验室，MIT 开源，由一位教师维护。它解决的核心痛点是：学校机房中学生机往往无独立互联网（或登录后方可上网），传统 NixOS 工作流无法适用。架构上，房间内一台控制器集中管理所有 PC 的硬件、账户、软件与学生桌面配置，经本地有线网络完成安装与更新，学生机全程无需联网。控制器维护签名软件缓存，学生机各自从本地磁盘启动，每次开机回到干净桌面，历史会话以快照保留。管理员端提供引导式图形菜单，涵盖计算机管理、安装、软件与维护四大模块，支持批量更新、版本回退与加密备份。教师端内置课堂面板，可远程查看学生屏幕、接管控制、收发文件、锁定屏幕，数据不出实验室网络。可选的付费 AI 助手支持自然语言描述定制需求并审查后保存，社区版则完整可用。底层依托 NixOS 构建系统、Harmonia 缓存服务与 Disko 磁盘布局。部署仅需两台 64 位 UEFI 电脑与有线网络，控制器联网即可，学生机经 PXE 或 USB 安装。

---

## 20. FLUX 3.1 图像模型

**原文标题**: Flux 3.1 Image

**原文链接**: [https://bfl.ai/blog/flux-3-1](https://bfl.ai/blog/flux-3-1)

FLUX 3.1 Image 是全球最快的前沿图像生成与编辑模型，1MP 图像仅需 3 秒生成，16MP（4K）图像 15 秒内完成，质量超越 Nano Banana 2.1。提供快速模式（$0.015/张）与质量模式（$0.030/张），面向电商、媒体娱乐及深度定制等大规模应用。核心能力包括：蒙版编辑（笔刷圈选区域后描述修改，区域外像素保持不变）；精确编辑（支持指定十六进制色值与边界框定位对象）；多参考图一致性（将多张图像中的主体、纹理或产品组合至同一场景并保持风格统一）；场景与风格切换（修改天气、季节、光线或迁移视觉风格）；4K 超精细纹理渲染；文字渲染与编辑（更改、翻译图像内文字并匹配原有字体与配色）。企业还可获取模型权重授权，基于自有数据微调并在本地基础设施上部署专用模型。FLUX 3.1 Image 现已通过 BFL API 及 Image Studio 正式上线。

---

## 21. Vitalik Buterin 2024：量子危机下如何通过硬分叉挽救绝大部分资金

**原文标题**: Vitalik Buterin 2024: How to hard-fork to save most funds in a quantum emergency

**原文链接**: [https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901)

摘要：本文提出了一种应对量子计算突袭的以太坊紧急硬分叉恢复方案。威胁背景：量子计算机可破解椭圆曲线离散对数，使已产生交易的账户私钥暴露；但哈希运算仍安全，未交易地址不受影响。多数用户私钥由助记词经BIP-32等哈希链派生生成，这一特性成为恢复的关键突破口。方案核心步骤：一、回滚至大规模盗链发生前的区块；二、禁用传统EOA交易；三、引入智能合约钱包交易类型；四、新增STARK证明机制——用户提交证明，表明掌握哈希链预像x，且经指定哈希函数与椭圆曲线运算后对应自身地址A，验证通过即将账户升级为量子安全的智能合约钱包。为节省gas，采用STARK-of-STARKs批量聚合证明结构。Vitalik强调，该方案所需基础设施可即刻启动建设，使以太坊在量子危机真正来临时具备最大应急准备能力，绝大多数用户资金可得以保全。

---

## 22. Crashtral：Mistral碰撞动力学物理基础模型

**原文标题**: Mistral Crash Dynamics, aka Crashtral

**原文链接**: [https://mistral.ai/news/mistral-crash-dynamics/](https://mistral.ai/news/mistral-crash-dynamics/)

Crashtral是Mistral推出的首个物理基础模型，隶属"Forged"系列，用于预测车辆正面碰撞中的结构变形。该模型在40,000个整车碰撞仿真、8种车型上预训练，最大版本达15亿参数，可在数秒内输出毫米级精度的碰撞预测，而传统有限元分析需数小时乃至24小时。Crashtral基于Armadillo架构，将百万级节点的车辆网格压缩为数千个token，通过自注意力机制捕捉焊点、关节等连接件与车身部件间的力学耦合。研究发现，跨车辆训练的单一模型在15亿参数规模下全面超越同算力专家模型，位移误差降低2.7%、塑性应变降低4.8%，并呈现与语言模型类似的扩展定律——更大模型、更多数据带来持续精度提升。在迁移学习上，Crashtral适配新车型所需仿真量减少一半以上，迁移至更精细网格时数据需求降低18倍。该模型在乘员载荷准则等关键安全指标上精度优于所有基线。Crashtral已于2026年发布预览版，计划2027年1月在Hugging Face开放权重，助力车企缩短研发周期、加速设计迭代。

---

## 23. 请别再谈论如何治愈癌症

**原文标题**: I wish we’d stop talking about how we’re going to cure cancer

**原文链接**: [https://www.science.org/content/blog-post/stop-it-just-stop-it](https://www.science.org/content/blog-post/stop-it-just-stop-it)

无法访问该文章链接

---

## 24. 拜耳"喂蜂"公关活动实为阻挠蜜蜂保护立法

**原文标题**: Bayer's 'Feed a Bee' campaign was used to fight bee protections

**原文链接**: [https://www.grilled.media/feed-a-bee/](https://www.grilled.media/feed-a-bee/)

摘要：文件显示，德国农药巨头拜耳于2012至2019年间委托Porter Novelli、BBDO等公关公司，策划耗资数百万美元的"关注蜜蜂"活动，以"种花喂蜜蜂"倡议、科研及养蜂人颁奖等形式缓解公众对新烟碱类农药危害的担忧，延缓监管。文件披露，公关团队将相关科学证据贬为"垃圾科学"，目标是"争取并中和"批评者、保护企业"经营许可"。同期，拜耳联合行业组织CropLife America在美国多个州密集游说，成功阻挠明尼苏达、马萨诸塞、缅因等地的新烟碱限制或标识法案。2017年该活动公关预算达160万美元，而实际用于蜜蜂友好植花的拨款不足40万美元，却连续四年斩获SABRE公关大奖。批评者指出，这是拜耳为维持新烟碱类利润而蓄意进行的形象操作。目前拜耳仍面临数十亿美元诉讼，而美国养蜂者去年冬季损失逾半数蜂群，新烟碱类对蜜蜂与鸟类的危害已获科学界广泛证实。

---

## 25. 将人类思维注入Qwen

**原文标题**: Transferring Human Thoughts into Qwen

**原文链接**: [https://ruxytrace.com/research/thought-transfer/](https://ruxytrace.com/research/thought-transfer/)

2026年12月，RuxyTrace团队训练了一个不足Qwen2.5-7B体积1%的轻量适配器，将公开脑电信号映射至Qwen第18层，使模型能"读懂"受试者在脑中默念的句子。数据源自2025年Cell论文：瘫痪志愿者在运动皮层植入128个微电极后，以50个日常词汇静默造句。100条测试中，21条逐字还原，23条仅一词之差；替换错误录音后正确率归零，排除猜测。研究还发现，允许模型使用思维链（CoT）可将四选一正确率从25%提升至62%；信息注入深层时模型须先"写出"才能利用，该现象在Qwen与Llama上均获验证，对AI安全中"隐藏推理"检测具有借鉴意义。该方案并非读心术：需植入式电极、约1000条个人校准数据及受试者主动配合，并受Cell论文中"密码锁"机制保护——未解锁时33条私密录音无一通过。适配器代码与权重已在GitHub和Hugging Face开源。

---

## 26. Show HN：misa77——解压缩速度比 zstd 快 3 倍，且压缩比更优

**原文标题**: Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios

**原文链接**: [https://github.com/welcome-to-the-sunny-side/misa77/tree/main](https://github.com/welcome-to-the-sunny-side/misa77/tree/main)

misa77 是一款基于 LZ 的开源压缩库，专为"一次写入、多次读取"场景设计。其核心卖点是在与 LZ4/zstd 相近甚至更优的压缩比下，解压缩吞吐量达到后者的 2～3 倍（单线程、内存内），同时压缩过程内存占用恒定，不随输入规模增长。代价是压缩速度明显更慢。解压器对损坏或恶意输入具备安全保证，不会越界访问或触发未定义行为。

misa77 实际上包含两类压缩器：1–6 级为纯 LZ 编码（对标 LZ4 系列），11–13 级加入熵编码等预处理的增强模式（对标 zstd/brotli 系列）。作者推荐根据需求选用 3、11、12、13 级。在 Silesia 和游戏资源测试集上，6 级解码速度约为 LZ4 的 2 倍，11–13 级解码速度约为 zstd 的 2.5–3 倍，压缩比与 zstd 11–22 级相当，在游戏数据上 12、13 级甚至更优。

技术实现上，misa77 要求 C++20 编译器和小端 64 位系统，x86-64 和 ARM64 上解码器使用手写汇编内核（分别支持 AVX2/SSE2 和 NEON），运行时自动选择指令集。项目提供静态库（C++ API）和零依赖的 CLI 工具，通过 CMake 集成，支持 git submodule 或 FetchContent 引入。

---

## 27. AI杀伤链解剖

**原文标题**: Anatomy of an AI Kill Chain

**原文链接**: [https://ai-killchain.airwars.org](https://ai-killchain.airwars.org)

本文以虚构故事串联AI军事杀伤链六阶段——传感器与数据、监控、情报与识别、目标选择、打击、战后评估，揭示各环技术缺陷如何逐级累积为致命误杀。故事中，教师Christo因AI社会评分达7分（≥7即判为敌方人员）被锁定为目标。从异常检测将社区活动中心误标为可疑地点，到LLM翻译出"即将发动攻击"的误导信息，到链接分析将其社交关系误读为军事关联，再到无人机视觉系统将援助物资误判为军火，最终11名平民（含两女一童）在空袭中丧生。全程操作员在时间压力下未对任何AI输出提出质疑，人类监督形同虚设。文章还援引阿富汗"自杀式炸弹客"实为援助人员、加沙"火箭筒"实为自行车等真实案例，指出美国军事AI已使60%的杀伤链环节实现全自动化，问责机制几近失效。作者警告：AI虽使战争速度前所未有地提升，却同时放大了误杀概率，并使追溯真相、追究责任变得愈发困难。

---

## 28. Adobe Acrobat Pro 2020 永久许可证已停止支持

**原文标题**: Adobe Acrobat Pro 2020 perpetual license no longer supported

**原文链接**: [https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778)

一位用户于2026年12月2日在论坛发帖求助，称其持有的Adobe Acrobat永久许可证（标题标注为2020版，正文提及2000版，疑为笔误）自2025年1月购入后，软件突然无法正常使用。用户反映，当日启动软件时系统提示需输入序列号进行激活，即便使用其Adobe账户中获取的原始序列号，激活仍失败，软件完全无法打开。该用户目前无法继续工作，发帖寻求解决途径。此帖获得1次点赞，暂无其他回复。该问题涉及Adobe永久授权（非订阅制）产品在生命周期结束后突然要求重新激活却失败的情况，反映了永久许可证用户在软件停止支持阶段的权益与兼容性问题。

---

## 29. Show HN：模拟经典地牢桌游《Dungeon!》以修复职业平衡

**原文标题**: Show HN: Simulating a 1975 dungeon board game to fix its class balance

**原文链接**: [https://github.com/someben/dungeon-bang](https://github.com/someben/dungeon-bang)

摘要：本项目为经典桌游《Dungeon!》（1975年原版，2012/2014年Wizards of the Coast再版）搭建了一个Python蒙特卡洛模拟器，通过24,000局四人对战诊断职业平衡。原始规则下牧师（34%）与盗贼（32%）胜率远高于战士（16%）和法师（19%），失衡严重。作者提出四条房规：魔法剑加成仅限战士；丢失回合改为获得沙漏令牌（攻击检定−1，每次胜利归还一枚）；玩家自行选择丢弃的财宝卡；"严重受伤"效果改为丢弃半数财宝、获得两枚沙漏令牌并后退一格。配合四条规则澄清（如法师门口施法仍会触发陷阱、怪物槽满则直接弃牌等），修改后四职业胜率收敛至24%–26%，趋于均衡。项目包含游戏引擎与AI对手（sim.py）、并行实验脚本（explore.py）、棋盘图结构（board.txt）、卡牌数据（monsters.csv/treasures.csv）及房规文档，支持命令行运行与策略参数配置，并附有房规PDF供打印使用。该为非官方粉丝项目，不含任何游戏素材，需玩家自备实体版。

---

## 30. 棋手步时指纹识别研究

**原文标题**: Fingerprinting Chess Players by Their Move Timings

**原文链接**: [https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings)

本文探讨能否仅凭国际象棋快棋的出棋用时识别棋手身份。作者构建小型Transformer模型，以每步的耗时、剩余时间、步序、是否瞬移等5个时钟特征及20个走子特征为输入，将20盘3分钟快棋压缩为128维指纹向量，在1490位有称号棋手中进行识别。三大新发现：仅凭步时即达34.1%识别率；输棋后的"心理失衡"在时钟中可见而步法变化不大；步时顺序本身携带显著信号。时钟与走子结合后识别率达75.5%。测试采用严格公平设计：测试棋手从未参与训练，注册与识别使用不同时期对局，且排除共同对手。此外，强手反比业余棋手更难识别；1秒内快速走子时钟信号最强（21.1%），5秒以上骤降至2.4%；时钟信号全盘衰减平缓（首段12.8%至末段5.1%），走子信号则从开局38.2%跌至中后段0.9%。快棋中棋手高度依赖直觉与"自动驾驶"，使步时成为跨对局稳定的行为指纹。

---

