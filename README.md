# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-01.md)

*最后自动更新时间: 2026-12-01 04:56:12*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 2 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 3 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 4 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 5 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 6 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 7 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 8 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 9 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 10 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 11 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 12 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 13 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 14 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 15 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 16 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 17 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 18 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 19 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 20 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 21 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 22 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 23 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 24 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 25 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 26 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 27 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 28 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 29 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 30 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 31 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 32 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 33 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 34 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 35 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 36 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 37 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 38 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 39 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 40 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 41 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 42 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 43 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 44 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 45 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 46 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 47 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 48 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 49 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 50 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 51 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 52 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 53 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 54 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 55 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 56 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 57 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 58 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 59 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 60 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 61 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 62 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 63 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 64 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 65 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 66 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 67 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 68 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 69 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 70 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 71 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 72 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 73 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 74 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 75 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 76 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 77 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 78 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 79 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 80 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 81 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 82 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 83 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 84 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 85 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 86 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 87 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 88 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 89 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 90 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 91 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 92 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 93 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 94 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 95 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 96 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 97 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 98 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 99 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 100 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 101 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 102 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 103 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 104 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 105 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 106 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 107 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 108 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 109 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 110 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 111 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 112 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 113 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 114 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 115 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 116 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 117 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 118 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 119 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 120 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 121 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 122 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 123 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 124 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 125 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 126 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 127 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 128 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 129 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 130 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 131 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 132 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 133 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 134 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 135 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 136 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 137 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 138 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 139 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 140 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 141 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 142 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 143 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 144 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 145 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 146 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 147 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 148 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 149 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 150 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 151 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 152 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 153 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 154 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 155 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 156 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 157 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 158 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 159 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 160 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 161 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 162 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 163 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 164 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 165 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 166 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 167 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 168 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 169 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 170 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 171 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 172 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 173 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 174 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 175 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 176 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 177 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 178 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 179 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 180 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 181 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 182 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 183 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 184 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 185 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 186 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 187 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 188 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 189 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 190 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 191 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 192 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 193 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 194 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 195 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 196 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 197 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 198 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 199 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 200 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 201 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 202 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 203 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 204 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 205 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 206 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 207 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 208 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 209 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 210 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 211 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 212 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 213 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 214 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 215 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 216 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 217 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 218 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 219 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 220 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 221 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 222 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 223 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 224 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 225 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 226 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 227 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 228 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 229 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 230 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 231 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 232 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 233 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 234 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 235 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 236 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 237 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 238 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 239 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 240 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 241 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 242 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 243 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 244 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 245 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 246 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 247 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 248 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 249 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 250 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 251 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 252 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 253 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 254 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 255 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 256 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 257 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 258 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 259 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 260 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 261 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 262 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 263 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 264 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 265 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 266 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 267 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 268 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 269 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 270 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 271 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 272 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 273 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 274 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 275 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 276 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 277 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 278 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 279 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 280 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 281 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 282 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 283 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 284 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 285 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 286 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 287 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 288 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 289 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 290 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 291 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 292 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 293 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 294 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 295 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 296 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 297 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 298 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 299 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 300 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 301 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 302 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 303 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 304 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 305 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 306 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 307 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 308 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 309 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 310 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 311 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 312 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 313 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 314 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 315 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 316 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 317 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 318 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 319 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 320 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 321 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 322 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 323 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 324 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 325 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 326 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 327 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 328 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 329 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 330 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 331 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 332 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 333 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 334 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 335 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 336 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 337 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 338 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 339 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 340 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 341 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 342 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 343 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 344 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 345 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 346 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 347 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 348 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 349 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 350 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 351 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 352 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 353 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 354 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 355 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 356 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 357 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 358 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 359 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 360 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 361 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 362 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 363 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 364 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 365 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 366 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 367 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 368 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 369 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 370 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 371 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 372 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 373 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 374 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 375 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 376 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 377 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 378 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 379 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 380 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 381 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 382 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 383 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 384 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 385 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 386 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 387 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 388 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 389 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 390 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 391 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 392 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 393 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 394 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 395 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 396 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 397 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 398 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 399 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 400 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 401 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 402 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 403 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 404 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 405 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 406 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 407 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 408 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 409 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 410 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 411 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 412 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 413 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 414 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 415 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 416 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 417 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 418 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 419 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 420 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 421 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 422 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 423 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 424 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 425 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 426 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 427 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 428 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 429 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 430 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 431 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 432 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 433 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 434 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 435 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 436 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 437 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 438 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 439 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 440 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 441 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 442 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 443 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 444 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 445 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 446 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 447 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 448 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 449 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 450 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 451 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 452 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 453 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 454 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 455 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 456 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 457 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 458 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 459 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 460 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 461 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 462 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 463 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 464 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 465 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 466 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 467 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 468 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 469 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 470 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 471 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 472 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 473 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 474 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 475 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 476 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 477 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 478 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 479 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 480 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 481 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 482 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 483 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 484 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 485 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 486 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 487 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 488 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 489 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 490 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 491 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 492 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 493 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 494 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 495 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 496 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 497 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 498 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 499 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 500 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 501 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 502 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 503 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 504 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 505 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 506 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 507 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 508 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 509 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 510 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 511 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 512 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 513 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 514 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 515 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 516 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 517 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 518 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 519 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 520 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 521 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 522 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 523 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 524 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 525 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 526 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 527 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 528 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 529 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 530 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 531 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 532 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 533 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 534 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 535 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 536 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 537 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 538 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 539 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 540 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 541 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 542 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 543 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 544 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 545 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 546 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 547 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 548 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 549 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 550 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 551 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 552 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 553 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 554 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 555 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 556 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 557 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 558 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 559 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 560 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 561 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 562 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 563 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 564 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 565 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 566 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 567 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 568 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 569 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 570 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 571 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 572 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 573 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 574 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 575 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 576 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 577 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 578 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 579 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 580 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 581 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 582 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 583 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 584 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 585 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 586 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 587 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 588 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 589 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 590 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 591 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 592 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 593 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 594 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 595 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 596 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 597 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 598 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 599 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 600 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 601 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 602 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 603 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 604 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 605 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 606 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 607 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 608 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 609 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 610 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 611 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 612 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 613 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 614 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 615 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 616 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 617 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
