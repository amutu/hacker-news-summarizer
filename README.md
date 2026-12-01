# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-02.md)

*最后自动更新时间: 2026-12-02 04:59:07*
## 1. 2026年 Advent of Code

**原文标题**: Advent of Code 2026

**原文链接**: [https://adventofcode.com/](https://adventofcode.com/)

本文围绕 Advent of Code 2026 展开，该活动是每年圣诞季举办的全球性编程挑战。当前内容以 ASCII 字符艺术为主体，由斜线、竖线、下划线、星号等符号拼搭出多组图案，包含类似建筑结构、人物轮廓及抽象几何图形，并标有"1""2"等序号，推测对应挑战中不同关卡的图形化输入或输出示例。整体内容呈碎片化、多段落分布，缺少连贯文字说明，属于视觉素材或 ASCII 画展示性质。

---

## 2. 亚马逊Ergo：高速低成本的开源权重模型

**原文标题**: Amazon Ergo: A fast, cost-effective open-weights model

**原文链接**: [https://www.aboutamazon.com/amazon-ergo](https://www.aboutamazon.com/amazon-ergo)

摘要：亚马逊推出Ergo，一款面向企业代理与软件开发的推理模型，以完全开源权重形式发布，赋予用户自主部署与定制的自由。性能方面，Ergo在DeepSWE、AutomationBench-AA、Terminal-Bench Science等公开基准上位列美国开源模型第一，部分榜单进入全球开源前二；在内部FMR-Bench上以65.4分领先所有开源模型，超越GPT-5.5与Opus 4.8等上一代闭源模型。效率上，Ergo每任务仅耗时14.3分钟、成本1.41美元，较Kimi K3.1 Pro快50%、低10%。文章展示了多个无需人工介入的完整案例：从一句提示生成可玩的象棋网页、黑洞光线弯曲可视化、傅里叶描图工具、物理实验模拟；从设计文档构建限流库；62份发票三单匹配与付款决策；60封客服邮件自动分类与多语种回复。这些示例凸显Ergo自主完成长链多步任务、自我验证并交付可用成果的能力，兼具前沿性能与开放灵活性。

---

## 3. ATProto空间协议进入公开测试版

**原文标题**: ATProto's private data protocol is now in beta

**原文链接**: [https://atproto.com/blog/the-spaces-public-beta-is-now-live](https://atproto.com/blog/the-spaces-public-beta-is-now-live)

AT Protocol旨在解决大型社交平台的弊端，让用户掌控自身在线体验。如今，其最大扩展atproto spaces正式进入公开测试。Spaces允许用户向任意群体而非整个公共互联网共享数据，规模可从个人日志到百万级社区，延续选择权与互操作的核心理念。

Spaces是轻量级的小型化atproto网络：数据存于个人PDS，由词汇表定义、应用展示，支持跨模态复用。与面向公共的atproto不同，Space围绕社交场景划定访问边界，授权主体可访问空间内全部数据。

发布当日，Bluesky等主流应用及超1300个PDS主机已启用Spaces支持。开发者可在atproto.com获取文档、教程、TypeScript与Go SDK及Jetstream工具。经Alpha阶段社区反馈，Beta版已大幅改进。

作为应用示范，生态社区推出了Atmosphere Groups规范，实现开放社交群组跨应用、跨平台互操作，用户凭同一账号即可在多服务中使用。官方邀请开发者共同构建更丰富、更具韧性的开放社交互联网。

---

## 4. Ty 1.0：极速 Python 类型检查器与语言服务器正式发布

**原文标题**: Ty 1.0: Fast Python type checker and language server

**原文链接**: [https://astral.sh/blog/ty-1.0](https://astral.sh/blog/ty-1.0)

摘要：Astral 正式发布用 Rust 编写的 Python 类型检查器与语言服务器 ty 1.0，定位为 mypy、Pyright、Pyrefly 的高性能替代方案。ty 已成为 OpenAI 内部默认类型检查器，覆盖数百万行关键代码，迁移后中位速度提升 24 倍、峰值内存降低 73%。性能上，ty 在 18 个生态项目中 16 个最快，几何均值比 Pyrefly 快 1.46 倍、比 Zuban 快 3.56 倍；编辑器场景下比 Pyrefly 快 7.73 倍。核心特性包括：采用渐进式与集合论类型方法；强大的双向推断能力（如自动识别 TypedDict 键名拼写错误并提示修正、联合推断 Sized 与 Iterable 等约束）；内置 Pydantic、Django、pytest、attrs 等库支持；可选的无注解函数返回值推断；跨文件智能诊断与自动修复（ty check --fix）；迁移辅助工具（基线文件与 --add-ignore 一键抑制）；以及基于 PEP 723 的独立脚本检查，配合 uv 自动隔离依赖环境。用户可通过 uv tool install ty@latest 安装，也可在 VS Code 扩展中直接使用。

---

## 5. Claude 5分钟缓存与GPT 30分钟缓存：短暂暂停的隐形成本

**原文标题**: Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses

**原文链接**: [https://www.requesty.ai/blog/claude-5-minute-prompt-cache](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

基于2026年10至11月30天编码代理生产数据，文章揭示了Claude默认5分钟与GPT默认30分钟缓存TTL带来的显著成本差距。在开发者离席5至30分钟的"咖啡时间"内，Claude缓存过期率高达81%，15.2%的账单被缓存重建吞噬，GPT仅0.8%；总体分别为23.1%与9.3%。超过30分钟的暂停两者损失相近（约8%），核心差距完全来自5至30分钟区间。在相同$2/百万token定价下，Sonnet 5.5每次短暂停预期成本$0.28，GPT-6.1 Sol仅$0.008，相差34倍；20人工程团队月均多付约$1,380。文章测试了五种修复方案：自适应保活ping（每4.5分钟以max_tokens:0重发上一请求）净省8%–9%，效果最优；首暂停后冷切换1小时缓存可省5%–7%；但1小时缓存从首轮启用会使87%–89%会话反而更贵，且热5分钟缓存中途升级为1小时在Anthropic API和Vertex上会触发全量重写。建议：主线程第5轮后加入按深度递增的保活ping，子任务保持5分钟，模型选型须用含真实人类暂停的多小时工作场景测试，而非仅比对单价表。

---

## 6. 英国传奇影星迈克尔·凯恩逝世，享年93岁

**原文标题**: Michael Caine has died

**原文链接**: [https://deadline.com/2026/12/michael-caine-dead-2-1237237066/](https://deadline.com/2026/12/michael-caine-dead-2-1237237066/)

两届奥斯卡最佳男配角得主、英国传奇演员迈克尔·凯恩（Sir Michael Caine）于12月1日在伦敦家中平静辞世，享年93岁。其家人发表声明，称他在家人的陪伴下安详离世。凯恩1933年生于伦敦，原名莫里斯·米克尔怀特，出身贫寒，母亲为清洁工，父亲为鱼市场搬运工。他十岁步入演艺圈，一生参演约160部影片，跨越六个十年。其代表作涵盖各时代经典：六十年代《阿尔菲》《祖鲁》《意大利任务》奠定其英国电影巨星地位；七十年代凭《谍报员》《血浓于黑》等进一步巩固声望；八十年代凭伍迪·艾伦执导的《汉娜姐妹》首获奥斯卡最佳男配角；1999年凭《橘子树之谜》再夺该奖。此外，他凭《教育与启示》获英国电影学院奖，并于2000年获颁学院荣誉 Fellow。晚年，凯恩与导演克里斯托弗·诺兰合作七部影片，包括《蝙蝠侠：侠影之谜》《黑暗骑士》三部曲、《盗梦空间》《星际穿越》《敦刻尔克》等，成为年轻观众最熟知的英国演员之一。他还在《布偶圣诞颂歌》中饰演史克鲁奇，在《王牌特工》中亮相。凯恩于2023年宣布息影，最后一部影片为《伟大的逃跑者》。他留有三名子女及孙辈，妻子沙基拉·巴克什陪伴在侧。

---

## 7. 加密末日

**原文标题**: Cryptopocalypse

**原文链接**: [https://www.argmin.net/p/cryptopocalypse](https://www.argmin.net/p/cryptopocalypse)

作者Ben Recht批评了近期围绕AI公司"破解加密"的恐慌性谣言。他首先指出，Shor于1994年提出量子算法可破解RSA，但32年来量子计算机始终不存在，最大仅能分解15。随后，博主Scott Aaronson在感恩节发布恐慌帖，声称AI公司手握"炸弹级"加密突破，引发连锁反应——社交媒体上流传2048位RSA已被破解，《卫报》与马斯克纷纷放大恐慌。然而Anthropic最终公布的"炸弹"仅是一项针对某后量子加密方案的"银河级"准多项式量子算法，所需量子比特超过宇宙原子总数，且量子计算机本就不存在，实为毫无实际意义的纯理论结果。作者批评Anthropic本可将论文公开至arXiv，却选择保密并放任谣言蔓延，暴露出沟通能力的严重缺失。他还讽刺该公司员工随手在推特上发布黎曼猜想证明，与所谓"加密炸弹"相提并论，荒诞至极。作者总结认为，Anthropic以"AI安全"自居却行制造恐慌之实，其不当行为与不断膨胀的权力才是真正的安全威胁。

---

## 8. CellGemma：预测细胞反应，加速癌症研究

**原文标题**: CellGemma: Predicting cell responses to help accelerate cancer research

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

2026年12月，Google DeepMind发布CellGemma——一款面向细胞治疗反应预测的下一代开源基础模型。CellGemma基于Gemma 4 E4B架构，体量仅为其前代27B模型的六分之一，却能在单张工作站GPU上高效运行，支持科研人员本地、私密、低成本地开展大规模虚拟筛选。该模型基于超5.64亿个细胞状态训练，可预测细胞对小分子药物、免疫信号蛋白、CRISPR基因扰动及真实患者治疗数据四类干预的反应，并支持多基因组合扰动的交互预测。技术上，CellGemma采用三项关键创新：为近2万个基因建立专属词表、融入分子结构与蛋白网络等生物上下文、仅聚焦处理特异性基因变化，在32项基准评测中全面超越群体平均水平。应用验证方面，CellGemma与学术伙伴合作，对近2万个基因和1.5万种药物执行超百万次虚拟仿真，筛选出能提升甲状腺癌细胞表面GPNMB抗原表达的候选药物；实验证实，经这些药物预处理后，原本对GPNMB靶向CAR T免疫疗法抵抗的肿瘤细胞被成功清除。CellGemma以Apache 2.0许可证开源，已上线Hugging Face等平台，面向全球科研与制药社区开放。

---

## 9. LinHT手持电台实现无线TCP/IP传输

**原文标题**: TCP/IP over the air with LinHT

**原文链接**: [https://m17project.org/2026/11/27/tcp-ip-over-the-air-with-linht/](https://m17project.org/2026/11/27/tcp-ip-over-the-air-with-linht/)

摘要：2026年11月，三位业余无线电爱好者尝试在LinHT手持电台上跑通TCP/IP，由此诞生FART（快速业余无线电传输）协议。该协议运行于70厘米频段，采用类Wi-Fi共享信道机制，Linux可识别为普通网络接口，笔记本经USB连接即可用标准工具通信。团队六天内从零完成162公里实地测试。FART提供13种调制配置：窄带（25kHz，14–88 kbit/s）与宽带（约110kHz，142–400 kbit/s），涵盖GMSK至256-QAM。11月22日，团队在捷克Mokrá与奥地利Reisalpe间完成161.7公里链路，两台LinHT Rev C以2瓦功率、437MHz配八木天线，宽带16-QAM实测142 kbit/s、Ping 121毫秒。测试中尝试运行Quake III，但吞吐量仅约每秒4.5个数据报，游戏卡顿；优化协议支持多包发送与交互优先后，电缆下已可流畅游玩。此外，测试发现Rev C板载充电器抬升接收噪声底约5dB，团队已开发充电管理与GNSS时钟同步服务加以解决。项目计划支持树莓派搭配SX1255 HAT，代码与文档将开源发布。

---

## 10. 微死亡：用百万分之一概率量化日常活动的致死风险

**原文标题**: Micromorts – visualizing your chances of dying doing everyday activities

**原文链接**: [https://hugo0.com/micromorts](https://hugo0.com/micromorts)

"微死亡"（micromort）即百万分之一致死概率，由Ronald Howard于1970年代提出、David Spiegelhalter推广普及。本文是一个交互式可视化页面，以微死亡为统一单位，将177种日常及极端活动的致死风险并列呈现，便于横向比较。计算公式为"10⁶×死亡数÷暴露数"，基准取30岁美国人日均风险3.48微死亡；在英国驾车1000公里或普通人存活7天均约等于1个微死亡。每条数据附90%置信区间，由Poisson计数噪声与模型不确定度在logit尺度上合成，并标注来源、统计窗口及适用人群。风险仅涵盖活动窗口内的急性致死（如跳伞过程、术后90天），不含长期后果（如捐肾后肾衰竭）。数据几乎全部引自一手来源——国家统计、事故登记、运动致死报告或同行评审文献，经自动验证器重算并人工复核，已修正多项错误；缺乏原始统计的条目（如巴厘岛游客骑摩托）标为低置信度估计。页面提供CSV、JSON、SQLite格式数据，以CC BY 4.0协议开放使用。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 2 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 3 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 4 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 5 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 6 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 7 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 8 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 9 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 10 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 11 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 12 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 13 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 14 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 15 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 16 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 17 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 18 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 19 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 20 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 21 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 22 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 23 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 24 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 25 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 26 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 27 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 28 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 29 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 30 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 31 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 32 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 33 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 34 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 35 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 36 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 37 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 38 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 39 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 40 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 41 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 42 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 43 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 44 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 45 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 46 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 47 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 48 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 49 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 50 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 51 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 52 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 53 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 54 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 55 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 56 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 57 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 58 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 59 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 60 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 61 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 62 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 63 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 64 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 65 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 66 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 67 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 68 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 69 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 70 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 71 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 72 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 73 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 74 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 75 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 76 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 77 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 78 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 79 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 80 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 81 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 82 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 83 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 84 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 85 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 86 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 87 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 88 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 89 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 90 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 91 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 92 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 93 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 94 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 95 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 96 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 97 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 98 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 99 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 100 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 101 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 102 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 103 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 104 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 105 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 106 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 107 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 108 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 109 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 110 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 111 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 112 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 113 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 114 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 115 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 116 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 117 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 118 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 119 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 120 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 121 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 122 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 123 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 124 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 125 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 126 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 127 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 128 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 129 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 130 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 131 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 132 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 133 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 134 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 135 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 136 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 137 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 138 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 139 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 140 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 141 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 142 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 143 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 144 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 145 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 146 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 147 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 148 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 149 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 150 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 151 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 152 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 153 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 154 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 155 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 156 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 157 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 158 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 159 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 160 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 161 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 162 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 163 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 164 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 165 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 166 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 167 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 168 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 169 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 170 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 171 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 172 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 173 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 174 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 175 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 176 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 177 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 178 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 179 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 180 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 181 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 182 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 183 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 184 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 185 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 186 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 187 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 188 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 189 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 190 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 191 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 192 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 193 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 194 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 195 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 196 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 197 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 198 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 199 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 200 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 201 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 202 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 203 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 204 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 205 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 206 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 207 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 208 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 209 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 210 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 211 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 212 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 213 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 214 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 215 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 216 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 217 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 218 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 219 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 220 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 221 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 222 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 223 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 224 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 225 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 226 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 227 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 228 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 229 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 230 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 231 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 232 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 233 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 234 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 235 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 236 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 237 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 238 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 239 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 240 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 241 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 242 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 243 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 244 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 245 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 246 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 247 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 248 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 249 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 250 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 251 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 252 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 253 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 254 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 255 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 256 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 257 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 258 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 259 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 260 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 261 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 262 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 263 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 264 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 265 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 266 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 267 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 268 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 269 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 270 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 271 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 272 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 273 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 274 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 275 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 276 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 277 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 278 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 279 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 280 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 281 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 282 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 283 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 284 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 285 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 286 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 287 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 288 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 289 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 290 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 291 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 292 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 293 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 294 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 295 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 296 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 297 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 298 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 299 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 300 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 301 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 302 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 303 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 304 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 305 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 306 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 307 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 308 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 309 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 310 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 311 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 312 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 313 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 314 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 315 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 316 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 317 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 318 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 319 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 320 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 321 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 322 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 323 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 324 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 325 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 326 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 327 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 328 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 329 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 330 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 331 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 332 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 333 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 334 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 335 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 336 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 337 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 338 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 339 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 340 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 341 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 342 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 343 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 344 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 345 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 346 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 347 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 348 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 349 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 350 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 351 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 352 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 353 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 354 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 355 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 356 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 357 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 358 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 359 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 360 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 361 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 362 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 363 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 364 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 365 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 366 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 367 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 368 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 369 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 370 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 371 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 372 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 373 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 374 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 375 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 376 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 377 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 378 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 379 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 380 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 381 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 382 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 383 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 384 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 385 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 386 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 387 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 388 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 389 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 390 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 391 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 392 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 393 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 394 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 395 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 396 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 397 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 398 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 399 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 400 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 401 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 402 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 403 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 404 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 405 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 406 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 407 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 408 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 409 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 410 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 411 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 412 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 413 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 414 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 415 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 416 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 417 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 418 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 419 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 420 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 421 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 422 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 423 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 424 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 425 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 426 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 427 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 428 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 429 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 430 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 431 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 432 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 433 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 434 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 435 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 436 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 437 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 438 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 439 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 440 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 441 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 442 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 443 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 444 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 445 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 446 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 447 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 448 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 449 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 450 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 451 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 452 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 453 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 454 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 455 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 456 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 457 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 458 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 459 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 460 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 461 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 462 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 463 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 464 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 465 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 466 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 467 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 468 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 469 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 470 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 471 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 472 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 473 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 474 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 475 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 476 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 477 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 478 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 479 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 480 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 481 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 482 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 483 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 484 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 485 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 486 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 487 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 488 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 489 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 490 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 491 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 492 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 493 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 494 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 495 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 496 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 497 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 498 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 499 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 500 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 501 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 502 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 503 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 504 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 505 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 506 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 507 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 508 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 509 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 510 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 511 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 512 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 513 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 514 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 515 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 516 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 517 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 518 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 519 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 520 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 521 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 522 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 523 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 524 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 525 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 526 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 527 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 528 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 529 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 530 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 531 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 532 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 533 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 534 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 535 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 536 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 537 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 538 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 539 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 540 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 541 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 542 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 543 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 544 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 545 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 546 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 547 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 548 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 549 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 550 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 551 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 552 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 553 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 554 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 555 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 556 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 557 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 558 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 559 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 560 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 561 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 562 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 563 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 564 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 565 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 566 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 567 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 568 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 569 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 570 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 571 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 572 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 573 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 574 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 575 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 576 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 577 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 578 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 579 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 580 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 581 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 582 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 583 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 584 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 585 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 586 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 587 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 588 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 589 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 590 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 591 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 592 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 593 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 594 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 595 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 596 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 597 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 598 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 599 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 600 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 601 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 602 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 603 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 604 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 605 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 606 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 607 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 608 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 609 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 610 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 611 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 612 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 613 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 614 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 615 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 616 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 617 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 618 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
