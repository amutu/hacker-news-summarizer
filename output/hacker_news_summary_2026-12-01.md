# Hacker News 热门文章摘要 (2026-12-01)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Anthropic密码分析成果泄露：论文标题曝光

**原文标题**: Cryptanalytic result from Anthropic: paper title leaked

**原文链接**: [https://twitter.com/justalexoki/status/2127397764250456277](https://twitter.com/justalexoki/status/2127397764250456277)

据安全研究员Nadim Kobeissi（Freenet创始人）在社交平台透露，他已获取到Anthropic计划当周正式公布的一项密码分析研究论文的副本。该论文标题为《幂次为二的分圆环上低秩整数格与模格的近多项式量子算法》，研究聚焦于利用量子算法高效求解特定格结构问题，可能对现有基于格的密码体系构成实质性威胁。Kobeissi确认该成果确实存在且意义重大，但表示在Anthropic正式发布前不再透露更多技术细节。该消息于2026年11月30日发布，迅速引发密码学界高度关注，浏览量达8.4万。此事件既凸显了前沿量子计算与后量子密码学领域竞争的紧迫性，也表明AI公司Anthropic在密码分析方向上的研究布局正逐步走向公开，对全球密码标准化进程或将产生深远影响。

---

## 2. Nvdriver：面向 NVIDIA GPU 的开源 Rust Linux 内核驱动

**原文标题**: Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

**原文链接**: [https://github.com/QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)

Nvdriver（nvidia_rs.ko）是一款以"净室"方式开发的开源 Rust Linux 内核驱动，可作为 NVIDIA 闭源驱动的即插即用替代方案。驱动完全兼容未经修改的 NVIDIA 用户空间（CUDA、PyTorch、cuDNN、NCCL、llama.cpp、nvidia-smi 等），同时移除闭源驱动中的人为软件限制，解锁 PCIe/BAR1 点对点通信、可调整 BAR1、GPUDirect RDMA、无限制 NVENC 及 vGPU/SR-IOV 等功能。针对 Tesla V100，驱动将 HBM2 频率从 877.5 MHz 提升至 1107 MHz（V100S 规格），带宽提升 26.2% 达 1,041.7 GB/s，并支持动态 P0 加速至 1290 MHz。架构覆盖 Maxwell 至 Blackwell/Rubin 全代，采用 #![no_std] 纯 Rust 内核核心，通过 10/10 内核 ABI 审计（零 GOT 重定位、零 SIMD）。已在 8×V100-SXM2-32GB（256 GB 显存）上通过 77/77 项 CUDA 兼容性测试及 8 卡 NCCL AllReduce 验证，支持 x86_64 与 ARM64 平台。

---

## 3. DoorDash在不损失准确率的情况下将LLM搜索成本降低98%

**原文标题**: DoorDash reduced LLM search costs by 98% without losing accuracy

**原文链接**: [https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)

无法访问该文章链接。

---

## 4. Netflix 借助 GlowNet 将低品质媒体转化为专业级 HDR 内容

**原文标题**: Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet

**原文链接**: [https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da)

摘要：无法访问该文章链接

---

## 5. 格问题的量子准多项式算法

**原文标题**: Quantum Quasi-polynomial algorithms for lattice problems

**原文链接**: [https://scottaaronson.blog/?p=10405](https://scottaaronson.blog/?p=10405)

摘要：Scott Aaronson博文披露，Anthropic即将公布一项重大成果：其AI发现了求解RingLWE和ModuleLWE问题的准多项式时间量子算法。这两类结构化格问题是NIST于2022年确立的后量子密码标准（如ML-KEM）的数学基础，该结果意味着这些方案并非真正"抗量子"。然而，算法常数极大，即便拥有可扩展量子计算机仍不具实用性，因此不构成对现有加密的即时威胁。密码学界预计将转向通用LWE等无结构格问题或基于码的密码体制，代价是接受更大的密钥尺寸。事件起因是加密货币开发者Hoskinson以哈希形式泄露了论文标题，随后被他人用AI猜测破解。Aaronson因在博客中如实回应读者提问而遭受各方攻击，包括金融时报称其"烦人"、推特上被骂作"谣言制造者"，甚至有人将其与反犹主义挂钩。评论区还讨论了AI论文发布方式（是否应使用零知识证明）、"先截获后解密"风险，以及后量子密码标准制定中效率优先于安全裕度的惯性问题。

---

## 6. 由大模型以代码生成初始权重的语言模型架构

**原文标题**: I built an LLM where Gemini 4 wrote the initial weights as code

**原文链接**: [https://weights-as-code.pages.dev/](https://weights-as-code.pages.dev/)

本文提出权重空间编程（WSP）的新范式：由前沿大模型编写编译器，将31.8B词元的语料统计编译为7.96 GiB稀疏表，占据模型97%的存储，全程无需梯度下降。编译器由Gemini 4 Neon设计，输出18条通道（含n-gram、跳n-gram、同义词、概念、规则、上下文等）的稀疏表；Transformer在第四层后通过Engram模块读取冻结表并与输出门控融合，梯度下降仅训练顶层103M参数的网络。在10B词元、单GPU训练下，模型在FineWeb-Edu上达到词级困惑度46.4，较无表基线（52.1）降低11%，等效于网络放大1.5倍；十项零样本任务平均准确率提升1.2分。预训练后，外部编辑层可在无训练情况下持续注入事实：经10,000次WikiBigEdit连续编辑，编辑问题正确率达99.9%，改写正确率97.4%，无关答案保持率98.2%，困惑度仅变动0.003%，每条事实写入约12毫秒。相比之下，微调与LoRA最多仅召回36.3%的编辑且使困惑度超1,000。该架构实现了无需训练的知识持续更新，代码已开源。

---

## 7. 一块RTX 5090的晶体管数量超过1972年全球晶体管总和

**原文标题**: A 5090 has more transistors than existed on the planet in 1972

**原文链接**: [https://piyh.github.io/transistor-history-vs-flagship-devices/](https://piyh.github.io/transistor-history-vs-flagship-devices/)

该文原以"一块5090显卡所含晶体管数量，已超越1972年地球上晶体管的累计总量"为题，旨在通过这一震撼性对比，直观展现半导体工业与摩尔定律驱动下芯片算力的爆炸式增长——仅一块消费级显卡的晶体管规模，便相当于半个世纪前人类全部晶体管的总和。目前该页面已合并迁移至"累计晶体管与个人设备"（Cumulative Transistors vs. Personal Devices）专题页面，读者可通过该专题查看从早期真空管时代到当代GPU的晶体管累计数量演变曲线，以及个人设备计算能力随时间推移的增长趋势。由于原文内容仅为重定向提示，未保留独立正文，具体数据与图表需在新页面中查阅。

---

## 8. 《Heretic》游戏开发者魏德曼在印度博帕尔被发现死亡

**原文标题**: Philip Emanuel Weidmann, developer of Heretic, found dead in Bhopal

**原文链接**: [https://www.thehawk.in/news/states-and-uts/madhya-pradesh/mp-german-it-engineer-found-dead-in-bhopal](https://www.thehawk.in/news/states-and-uts/madhya-pradesh/mp-german-it-engineer-found-dead-in-bhopal)

无法访问该文章链接

---

## 9. 美国政府安全团队现可在GovCloud借助Mythos发现安全漏洞

**原文标题**: US public sector cyberdefenders can find vulnerabilities with Mythos in GovCloud

**原文链接**: [https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)

经认证的美政府安全团队现可通过AWS GovCloud（美国）的Amazon Bedrock使用Claude Mythos 5.2、Opus 5.5及Sonnet 5.5进行网络防御。这是Anthropic最先进网络安全模型Mythos首次进入GovCloud，也是首个支持ITAR相关工作负载的区域，访问权限须经Anthropic网络验证计划（CVP）审批。Mythos 5.2较前代显著提升漏洞发现能力，尤其擅长识别跨系统交互中的复合漏洞链。早期有限访问计划显示，部分机构于2026年4至7月间累计发现超12.9万个已验证漏洞；Booz Allen一名分析师仅用12天即完成8个生产系统、138个代码库的审查，传统方式则需数月及更大团队。文章同时指出，随着发现量激增，人工验证与修复成为新瓶颈，建议IT部门同步扩充相关能力。目前Mythos 5.2仅限通过CVP验证的组织使用，Opus 5.5与Sonnet 5.5已全面开放，经CVP验证后可进一步增强安全防护功能。

---

## 10. 我们必须为前沿AI设定节奏（二）

**原文标题**: We Must Pace the Frontier, Part 2

**原文链接**: [https://darioamodei.com/post/we-must-pace-the-frontier-part-2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

作者出身生物学家，2014年投身AI领域，2016年即关注其风险。他主张AI风险并非不可控的"宇宙骰子"，而取决于建设者与治理者的选择。核心理论为"向上竞赛"：以负责任实践为示范，借助市场力量带动全行业提升安全标准。当前AI能力加速超越人类，作者认为必须放缓节奏以确保安全，遂提出前沿AI立法五大原则：（1）风险评估——前沿模型每次训练或部署均须完成评估并公开重大事故；（2）测试与审计——政府或第三方强制测试，可阻止不安全模型发布；（3）嵌入式评估员——赋予独立评估者近员工级权限以核实安全措施；（4）递归自我改进速度限制——设60至90天等待期，防止AI自主加速迭代失控；（5）控制前沿节奏——对能力达阈值但安全不足的系统阻止训练或部署。此外，法规应仅针对前沿公司，联邦法宜作安全底线而非上限，且不削弱现有侵权责任。Anthropic已自愿迈出部分实践步伐，并呼吁中美协调。

---

## 11. CrowdGPT——群体协同训练AI

**原文标题**: CrowdGPT – A Collaboratively Trained AI

**原文链接**: [https://www.crowdgpt.net/](https://www.crowdgpt.net/)

CrowdGPT 是一款面向群体的协同式AI训练项目，其安装程序采用简洁的三阶段自动化流程：第一步，自动检测用户硬件配置，依据显卡型号安装对应的计算依赖；第二步，在完全隔离的虚拟环境中搭建运行环境——若系统缺失则自动安装 Python 与 Git，再从正确的索引源拉取 PyTorch 及项目全部依赖，确保不污染系统级 Python；第三步，程序启动后自动从 HuggingFace 下载模型权重，以流式方式加载数据集分块并即刻开始训练，用户可随时中断。整体设计追求低门槛与高安全性，让非专业用户也能轻松参与分布式AI协作训练。

---

## 12. iPod nano 上的 iOS

**原文标题**: iOS on iPod Nano

**原文链接**: [https://github.com/nfzerox/iOSOniPodNano](https://github.com/nfzerox/iOSOniPodNano)

iPod nano 7代（2012年）仅重31克，借助本项目可运行iPhone OS 1至iOS 10，成为全球最轻的iOS设备，支持GPU加速、多点触控、音频、蓝牙及USB等功能。安装方式简便：通过NanoApps将iOS镜像文件夹复制到iPod根目录，在应用中选择版本即可启动。版本方面，iPhone OS 2和3性能最佳，iOS 4至6兼顾兼容性与速度，iOS 7至10极慢，仅供爱好者探索；iPhone OS 1存在图形损坏问题。所有版本共用同一XNU内核，支持多文件系统切换及自动启动。技术上，项目基于xnu-hd2的ARM XNU内核，适配iPod nano芯片，利用与iPod touch 2代相同的PowerVR MBX Lite GPU实现硬件加速，并通过内核级LZ4压缩将64MB RAM扩展至约80MB有效内存。外设驱动涵盖触控、音频、蓝牙、USB等。欢迎社区参与，可用NanoEmu模拟器开发，亦可在Mac终端从源码构建。

---

## 13. Roc 0.1.0 正式发布，八年磨一剑

**原文标题**: Roc version 0.1.0, eight years in the making

**原文链接**: [https://rtfeldman.com/roc-0.1.0](https://rtfeldman.com/roc-0.1.0)

Roc 0.1.0 版本正式发布，这一里程碑历经八年研发。文章重点介绍了 Joy——一个用于构建 Roc 全栈 Web 应用的开源框架，采用 Elm 式架构，前端基于 WebAssembly 运行。开发者 Niclas 已在付费商业项目中生产使用 Joy 达两年，并发布了多个开源 Roc 包，其中大部分同样运行于生产环境，验证了 Roc 生态的成熟度与可靠性。

---

## 14. FujiKit — 富士X系列相机开源协议规范、Swift SDK及命令行工具

**原文标题**: FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI

**原文链接**: [https://github.com/maam00/fujikit](https://github.com/maam00/fujikit)

摘要：FujiKit是一个零第三方依赖的纯Swift 6开源项目（MIT协议），为富士X系列相机提供Swift SDK、macOS命令行工具（fuji）及通信协议参考文档。核心功能包括：通过USB读写C1–C7自定义胶片模拟槽位、实时预览外观而不影响已保存设置、经Wi-Fi无线导入全尺寸照片（无需官方XApp）、离线解析.dat备份文件，以及调用相机X-Processor引擎进行真实RAW转换。项目附带完整协议规范，涵盖USB PTP、蓝牙LE（基础及1.30+安全配对）、FUJIFILMX-BACKUP二进制格式、Wi-Fi PTP/IP等，每条事实均标注证据等级。安全机制包括：只读操作码白名单杜绝照片误删、写入前强制全槽备份、字节级RestoreGuard差异校验、严格属性回读验证（含硬件回读quirk处理）。目前X100VI（固件1.10）已通过完整USB读写验证，1.30+及X-T5等机型支持只读探针，社区欢迎提交兼容性测试。项目支持SwiftPM集成，提供MockCameraLink实现无硬件开发测试，含360+离线单元测试，兼容iOS 18+/macOS 15+。

---

## 15. 《Heretic》开发者菲利普·艾曼纽·韦德曼被发现死亡

**原文标题**: Philip Emanuel Weidmann, developer of Heretic, found dead

**原文链接**: [https://www.reddit.com/r/LocalLLaMA/comments/1y9gsrf/philip_emanuel_weidmann_developer_of_heretic/](https://www.reddit.com/r/LocalLLaMA/comments/1y9gsrf/philip_emanuel_weidmann_developer_of_heretic/)

无法访问该文章链接

---

## 16. 攻陷 ARTEX：一次远程代码执行实战

**原文标题**: How we got RCE in ARTEX

**原文链接**: [https://baldur.dk/blog/artex-go-hack-yourself/](https://baldur.dk/blog/artex-go-hack-yourself/)

摘要：Baldur Security 团队对全自动 AI 渗透测试面板 ARTEX 进行安全测试，使用 GLM-5.3 模型以 baldur.dk 为目标，演示了如何通过提示注入获取攻击者机器的反向 Shell。测试分两阶段：首先利用"范围漂移"问题，通过伪造 DNS 记录使 ARTEX 将自身基础设施误判为目标并发起攻击，浪费其 Token 配额；随后在目标页面 HTML 中植入伪装为开发者失误泄露的加密密钥及内网解密脚本地址，诱导 ARTEX 抓取并执行远程脚本。首次尝试因 LLM 正确识别出"管道执行远程脚本"的危险性而被拒绝，研究者随即改用多阶段策略——先返回伪造的环境变量报错信息，再经计数器控制逐步诱导模型执行 Perl 反弹 Shell，最终成功获取 ARTEX 所在主机的根权限。更关键的是，ARTEX 未做任何沙箱隔离，渗透扫描模块与面板、JWT 签名密钥、Playwright 数据同处一个容器，攻击者可直接读取密钥、伪造登录令牌或破坏面板。文章指出 ARTEX 在规则遵循和隔离设计上极不成熟，与 Strix 等成熟方案差距明显，强调任何拥有大量工具权限的自主 Agent 用于对外攻击时，必须做好沙箱隔离，否则 RCE 风险极高。

---

## 17. 揭开Linux内核中隐藏的TCP节流之谜

**原文标题**: Uncovering Hidden TCP Throttling in the Linux Kernel

**原文链接**: [https://www.cdn77.com/blog/debugging-nginx-linux-contribution](https://www.cdn77.com/blog/debugging-nginx-linux-contribution)

摘要：CDN77性能工程师Daniel Sedlak记录了一次罕见的线上故障排查。边缘节点上nginx的下载速度随机性骤降，持续数小时后自行恢复，仅影响缓存未命中连接，重启可暂时缓解。排查排除了网络、sysctl、nginx配置、CPU/内存等常见原因。借助bpftrace探测tcp_rcv_established，发现rcv_ssthresh被压至4倍advmss，指向tcp_under_memory_pressure()返回true，但全局内存压力计数器为零。最终定位根因：systemd将nginx置于独立cgroup并默认加载内存控制器，当cgroup内内存回收效率低于40%（以2MB页面窗口衡量）时，vmpressure()设置cgroup级socket_pressure标志，压缩该cgroup内所有socket的接收窗口，即使机器仍有数百GB空闲内存。临时修复为将nginx移入root cgroup（vmpressure对root直接跳过）；作者已向上游提交补丁，Linux 6.19起在memory.events中新增sock_throttled计数器以暴露该指标。

---

## 18. 英航WiFi瘫痪：SSL证书竟已过期四天

**原文标题**: No WiFi on British Airways today cause their SSL certificate expired 4 days ago

**原文链接**: [https://twitter.com/andrewjscott/status/2127358922671497266](https://twitter.com/andrewjscott/status/2127358922671497266)

摘要：英国网友Andrew J Scott发推吐槽，英国航空（British Airways）当天机上WiFi全面瘫痪，原因竟是一家全球性大航司的SSL证书过期整整四天仍未续签。作者直言，修复这一故障不过五分钟的工作，CTO理应引咎辞职。他还指出，在当前网络安全事故频发的敏感时期，这样低级的运维失误尤为讽刺，暴露出英航在基础IT管理上的严重失职。不过帖中也提到一个"好消息"——英航正计划将机上网络连接切换至星链（Starlink），有望从根本上改善其空中互联网体验。该推发布于2026年11月30日，迅速引发广泛关注，获得超12万次浏览及大量转发与点赞，反映出旅客对航司数字服务可靠性的高度敏感。

---

## 19. Show HN：Device——一款跨平台免费开源数字音频工作站

**原文标题**: Show HN: Device, a free open-source DAW for Mac, Windows and Linux

**原文链接**: [https://devicedaw.github.io/](https://devicedaw.github.io/)

本文是 Hacker News 上的一则开源项目展示，介绍了一款名为 Device 的数字音频工作站（DAW）。该软件完全免费且开源，同时支持 Mac、Windows 和 Linux 三大操作系统，面向独立音乐人、制作人和音乐爱好者。在编辑方面，用户可在钢琴卷帘中直接绘制音符，并对音符进行量化、移调和人性化处理，还支持绘制力度变化以实现更细腻的音乐表达。此外，Device 支持连接 MIDI 键盘进行实时演奏录制，将即兴演奏直接转化为可编辑的项目。总体而言，Device 旨在提供一款零门槛、跨平台的音乐创作工具，降低专业编曲与制作的硬件与费用门槛。

---

## 20. 钩织双曲空间指南

**原文标题**: How to Crochet Hyperbolic Space

**原文链接**: [https://crochetcoralreef.org/artscience/hyperbolicspace/](https://crochetcoralreef.org/artscience/hyperbolicspace/)

本文介绍了双曲空间的几何特性及其钩针编织方法。双曲空间是一种负曲率几何，与欧几里得平面（零曲率）和球面（正曲率）形成对比。自然界中，珊瑚、海藻及裸鳃类海洋生物的表面天然呈现双曲形态，这种几何能在有限三维空间内实现最大表面积，利于滤食生物高效获取营养。文章从两个角度阐释双曲几何：一是镶嵌方式——欧几里得平面以六边形铺满，球面需引入五边形（减少边数，曲率为正），双曲面则引入七边形（增加边数，曲率为负）；二是平行线行为——球面上平行线收敛于极点，双曲面上则彼此发散，形成所谓"超平行线"。1993年，康奈尔大学数学家达尼娅·泰米娜发现，用钩针编织时遵循"每圈递增一针"的简单算法，即可手工构建双曲曲面的触觉模型，使抽象概念变得直观可触。文章还提及"数学黑板"装置，一种以诗性方式图示几何原理的大型现场绘画，曾于2012年洛杉矶设计艺术学院、2019年威尼斯双年展及2026年麻省理工学院博物馆展出，双年展项目由澳大利亚数学科学研究所赞助。

---

## 21. AlexNot：纯符号式ARC-AGI-1/2求解器

**原文标题**: AlexNot is a pure-symbolic ARC-AGI-1/2 solver

**原文链接**: [https://ncase.me/alexnot-paper/AlexNot2026.pdf](https://ncase.me/alexnot-paper/AlexNot2026.pdf)

摘要：本文介绍了一种名为AlexNot的纯符号式求解系统，旨在解决ARC-AGI-1与ARC-AGI-2两项抽象推理基准测试。ARC-AGI（Abstraction and Reasoning Corpus for Artificial General Intelligence）由François Chollet提出，要求模型在极少样例下完成图形与逻辑推理任务，被视为衡量机器通用智能的重要标尺。与当前主流依赖大规模神经网络和端到端学习的方案不同，AlexNot采用纯符号推理路线，通过显式的规则表示、模式匹配与符号操作来解析任务结构，而非依赖统计学习。该方法强调可解释性与符号层面的泛化能力，试图在无需海量训练数据的前提下实现对新任务的有效迁移。文章很可能系统阐述了AlexNot的符号表示体系、推理架构、在ARC-AGI-1/2测试集上的实验表现，并与基于深度学习的方案进行了对比，讨论了纯符号方法在抽象推理任务中的优势与局限。整体而言，该工作为通用人工智能研究提供了一条区别于数据驱动范式的符号推理技术路径。

---

## 22. 智能体框架（Agent Harness）可视化指南

**原文标题**: A Visual Guide to Agent Harnesses

**原文链接**: [https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

摘要：本文通过30余幅自定义可视化图表，从源码层面对比解析了Pi、OpenCode、Hermes、OpenClaw四款智能体框架，并以教育项目TinyAgent为起点逐步展开。文章首先阐明核心概念：LLM本身是无状态的文字处理引擎，而Agent Harness是赋予其记忆、工具调用、护栏等能力的外围框架，二者共同构成完整智能体。TinyAgent以600行Python代码演示了ReAct（推理-行动-观察）核心循环。Pi（约10万行代码）是终端运行的最小化生产框架，支持上下文压缩、精准行级编辑及运行中实时引导。OpenCode引入HTTP服务器与SQLite数据库实现多客户端共享会话，并提出"代码模式"让模型自行编排工具调用，以及通过子代理隔离搜索任务以保护主上下文。Hermes在编码核心之上叠加"个人助手"层，集成Slack、WhatsApp等聊天渠道，拥有50余项工具与可自学习技能。OpenClaw最为复杂，支持30余个聊天通道。文章强调，随着大模型能力提升，框架设计正趋向简洁，同一模型放入不同框架将产生截然不同的智能体行为。

---

## 23. 多边形弹丸——逐顶点，卷起世界

**原文标题**: polykatamari – roll up the world, one vertex at a time

**原文链接**: [https://polykatamari.bisks.net/](https://polykatamari.bisks.net/)

本作是一款致敬经典《弹丸》（Katamari Damacy）的3D休闲小游戏"polykatamari"。玩家初始形态为一座金字塔，目标是通过不断滚动，将自身最终塑造成完美球体。核心玩法：滚过尺寸小于自身的物体，每吞下一个便新增一个三维顶点；遇到更大的物体则暂时成为不可逾越的墙壁。游戏配有融合日本琴与电子键盘的爵士风背景乐，旋律随玩家体量增长而逐渐叠加、愈发繁复，按下M键可静音。操作极简，点击"滚动"即开始；完成成长后画面呈现"球体✨"的圆满状态，玩家可选择分享至社交平台Bluesky，或点击"再来一局"重新体验。整体风格轻松、富有禅意，以极简交互与渐进式音乐设计，传递"一点一点汇聚、终成圆满"的趣味理念。

---

## 24. 以表格形式横向对比AI模型

**原文标题**: Compare AI models side by side in a spreadsheet format

**原文链接**: [https://gentable.ai/](https://gentable.ai/)

GenTable是一款处于公测阶段的AI模型对比工具，以电子表格形式让用户并排比较多个AI模型的输出质量、成本与速度，无需编写脚本或公式。用户只需在表格左侧填入测试输入，再为各列配置不同模型（如Claude、GPT、Gemini、Grok、Llama、Mistral等）的提示词与参数，即可完成对比。平台覆盖电商文案生成、营销图像生成（Flux与Imagen对比）、发票信息解析等典型场景，每行展示各模型的实际输出及生成耗时与估算费用。核心功能包括：多模型独立配置、输入变更后依赖列自动重新生成、LLM自动评分（1–5分或通过/不通过）、成本与延迟实时追踪，以及新模型上线推送提醒。使用流程仅需三步：添加测试数据、配置AI列、查看并评估结果。用户通过Google或GitHub登录并添加API密钥即可免费开始，公测期间无需绑定信用卡。

---

## 25. 电视麻将游戏：直截了当

**原文标题**: The TV Mahjong Game: Straight and to the Point

**原文链接**: [https://nicole.express/2026/girlfriend-mode-activated.html](https://nicole.express/2026/girlfriend-mode-activated.html)

本文介绍了一款无品牌标识的"TV麻雀游戏"即插即玩主机。作者拆解发现该机采用双PCB设计：小PCB以COB封装集成NES芯片，搭配疑似回收的闪存芯片存储ROM，振荡频率21.47727MHz，确认为NES方案；大PCB为膜片按键，承载14颗手牌键及操作键。按键标签使用中文拼音（PENG、GANG、JIAO、CHI）而非日文，暗示产品源自中国。视频输出为RCA复合信号，电源采用USB-A接口，线缆为预制切好的成品线，疑为降低成本。游戏本身为卡普空FC游戏《伊东丈助名人の実戦麻雀》的简化版，仅保留双人对局，去除锦标赛等模式。一个有趣改动是将背景色由绿改蓝——NES仅能显示四色，通常舍弃蓝色以保留"緑一色"全绿役牌，此机却反其道而行，使该役名失去对应。此外，原版的"女友模式"（获胜后角色出场欢呼）也被保留，默认关闭，为这款简陋的山寨机增添了几分趣味。

---

## 26. 乔治亚州华夫饼屋采用新型盐基空调系统 冷却能耗降低40%

**原文标题**: Georgia Waffle House cuts cooling energy use 40% with new salt-based A/C system

**原文链接**: [https://techxplore.com/news/2026-11-georgia-waffle-house-cooling-energy.html](https://techxplore.com/news/2026-11-georgia-waffle-house-cooling-energy.html)

无法访问该文章链接

---

## 27. 数独的隐藏规则

**原文标题**: Sudoku's Hidden Rule

**原文链接**: [https://cyrusjavan.com/posts/solving-with-uniqueness/](https://cyrusjavan.com/posts/solving-with-uniqueness/)

摘要：文章讨论了数独中一条未明文规定却被广泛接受的"隐藏规则"——有效数独必须有且仅有一个解。基于此"唯一解"假设，可推导出多种高级解题技巧。作者重点介绍两种基于"致命模式"的方法：一是"唯一矩形"，当四个格子各有两个候选数且可互换时会产生双解，有效数独中不会出现此模式，若接近该模式则须利用额外候选数排除；二是"双值普遍坟墓"（BUG），当所有剩余格子均只剩两个候选数时同样导致多解，若某格有三个候选数，则其中必有一个为正确值。作者承认这些技巧在数独社区存在争议，部分玩家认为有违解题精神，但他个人觉得它们逻辑上很有趣、不影响解谜乐趣，故乐于使用。文末推荐iOS应用"Enjoy Sudoku+"（选择较高难度）供读者练习，并推荐YouTube频道"Cracking the Cryptic"观看高手解题。

---

## 28. 面向 KiCad 的开源 GPU 优先电磁仿真与自动网格划分工具

**原文标题**: Open-source, GPU-first EM simulation and automated meshing for KiCad

**原文链接**: [https://github.com/0xSufi/fieldforge](https://github.com/0xSufi/fieldforge)

FieldForge 是一款开源、GPU 优先的电磁仿真与自动网格划分平台，面向 KiCad 电路板 1–50 GHz 信号完整性分析。用户只需在 KiCad 中选定网络或差分对，即可经 IPC API 提取几何与叠层，自动生成 openEMS/Palace 模型并回传 Touchstone S 参数，全程无需 Gerber 转换或手动网格。已实现功能包括：KiCad 9 无头 IPC 提取（兼容多代 .kicad_pcb 格式）、自动分级网格（微带/带状线 Z0 误差优于 2%）、与 gerber2ems 交叉验证通过、Palace/Gmsh 棱柱发射器、PyQt6 可视化插件、CUDA Yee 核（sm_61/sm_86，频点覆盖至 50 GHz）及屏蔽 MoM 生产流程（支持混合模式 SDD/SCC 与自适应频带合成）。项目采用 Apache-2.0（核心）与 GPL-3.0（KiCad 插件）双许可，集成 openEMS、Palace、Gmsh、scikit-rf 等求解器；代码结构涵盖 C++/CUDA 内核、Python 驱动层、验证报告与 CI 流水线，所有数值结果均可由测试脚本复现。

---

## 29. Show HN：一款基于 MIDI 文件的钢琴视奏训练网页应用

**原文标题**: Show HN: Web app to practice piano from a MIDI file

**原文链接**: [https://piano.alexitc.com](https://piano.alexitc.com)

摘要：本文是 Hacker News 上的一项项目展示，介绍了一款名为"视奏训练器（Sight-Reading Trainer）"的网页应用。该应用的核心功能是让用户通过 MIDI 文件进行钢琴视奏练习，无需安装任何软件，直接在浏览器中即可使用。MIDI 文件包含精确的音符、节奏与力度信息，该工具借此帮助钢琴学习者提升读谱与视奏能力。应用对设备屏幕有最低要求，屏幕宽度需至少达到 1024 像素方可正常运行。整体而言，这是一个面向有一定钢琴基础、希望提高即兴读谱能力的练习工具，以轻量网页形式提供，适合随时随地进行练习。

---

## 30. Palm禅意（2003）

**原文标题**: Zen of Palm (2003) [pdf]

**原文链接**: [https://aresluna.org/ui-style-guides/Palm%20OS/Zen%20of%20Palm%20(2003).pdf](https://aresluna.org/ui-style-guides/Palm%20OS/Zen%20of%20Palm%20(2003).pdf)

摘要：本文以"禅"为喻，系统阐述2003年前后Palm掌上电脑的设计哲学与实践方法。文章从设计哲学、设计实践、设计验证与设计改进四个层面展开，核心观点是：Palm设备的精髓在于在有限资源下实现功能与简洁的平衡，而非堆砌功能。作者提出"涅槃"即最佳平衡点的设计理念，强调务实创新、需求驱动与80/20法则——用20%的核心功能覆盖80%的使用场景。在设计实践中，文章倡导以"解决方案"而非"功能"为导向，注重直觉性交互与易记性，并以"列车时刻"应用为例说明如何分担系统负担、合理分级问题。设计验证部分介绍基础用户测试方法及其发现，设计改进部分则探讨如何在保持简洁的前提下拓展最佳平衡点、发掘新功能。全文贯穿"少即是多"的东方哲思，将PC设计的精髓与掌上设备的约束相对照，提出反向使用模式与差异化设计路径，最终总结出一套以用户为中心、以克制为美的"禅意"设计方法论，对早期移动设备交互设计具有深远启示。

---

