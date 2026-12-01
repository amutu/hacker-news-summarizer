# Hacker News 热门文章摘要 (2026-12-02)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. Neo4j：二十年积淀，十周造库

**原文标题**: How Neo4j built a graph database in 20 years and 10 weeks

**原文链接**: [https://gdb-engines.com/blog/how-neo4j-built-a-graph-database/](https://gdb-engines.com/blog/how-neo4j-built-a-graph-database/)

2026年11月，成立近二十年的图数据库巨头Neo4j发布开源产品Relate——一款用Rust编写的嵌入式内存图数据库，专为AI智能体（Agent）记忆与沙箱设计，数据存于单个.rl文件，采用Apache 2.0许可。起因是CEO Eifrem当年四月在播客中被嘲讽"图数据库对Agent记忆属过度设计"，七个月后Neo4j便以产品回应。文章指出，AI时代图数据库赛道急剧升温：GDB-Engines追踪的90个开源项目中，近一年约六分之一的新提交声明使用AI辅助；LadybugDB、FalkorDBLite等纷纷转向嵌入式。Relate正顺应此趋势——Agent时代，开发者首个图数据库更可能是Agent工具自动生成的文件而非主动安装的服务器，若默认选项无Neo4j，用户漏斗便从别处开始。在Agent记忆领域，上下文窗口有限使Agent缺乏持久记忆，而事实间的实体、关系与时序变化天然契合图结构，Graphiti、mem0等记忆层普遍依赖图数据库。Relate以轻量、零配置、进程内运行的特性切入该需求，成为Neo4j在Agent时代重新触达开发者与创业公司的战略落子。

---

## 12. 目标无效，回归你的价值观

**原文标题**: Goals don't work. Rely on your values

**原文链接**: [https://adam.ci/train/goals-do-not-work/](https://adam.ci/train/goals-do-not-work/)

本文指出，人们热衷设定目标，但设定与实现之间并无必然联系。多数目标源于"希望成为的自己"而非"当下的自己"，落地意味着彻底重构日常习惯，往往令人望而却步。作者提出自下而上的替代思路：不问"我要达成什么"，而问"我的生活该由什么填充"。具体做法是划分工作、内容创作、旅行、生活方式、社交等领域，每晚反思四件事——各领域进步、身体愉悦时刻、今日记忆点与感恩之事，再为明天分配时间。长此以往，人会逐渐明晰自身价值观，能区分内心真实渴望与外界灌输的期望，变得更为坚定从容。与目标驱动相比，这种以价值观为导向的策略更具弹性：未达预期也不会觉得虚度光阴，也不至于陷入"达成即空虚、再追新目标"的无尽循环。作者认为，幸福与高效并非二选一——深度自我认知带来的内在动力，反而让人做得更多、活得更充实。

---

## 13. 巴金斯的终章

**原文标题**: Baggins End

**原文链接**: [https://www.bagginsend.net/](https://www.bagginsend.net/)

本专题以"巴金斯的终章"为名，汇集了大量初创时期的珍贵故事与老照片，旨在纪念并回顾一段跨越五十载的辉煌历程。内容以"从起点讲起"为线索，通过影像与文字交织的方式，生动再现了项目从诞生到发展的各个重要节点，既是一份珍贵的历史档案，也是一场对半个世纪风雨兼程的深情庆典。全文充满怀旧与致敬之情，让读者得以重温初心、回望来路，感受五十年传承中蕴含的温度与力量。

---

## 14. 超市的诞生

**原文标题**: The invention of the supermarket

**原文链接**: [https://www.worksinprogress.news/p/the-invention-of-the-supermarket](https://www.worksinprogress.news/p/the-invention-of-the-supermarket)

超市最初是冰冷而缺乏人情味的，但这恰恰是其优势。1912年，蒙大拿州博特市的Lutey兄弟开设Marketeria，率先采用自选货架模式：顾客提篮自选商品，至收银台结账，以此削减人工成本、压低售价。这一模式将任务在员工与顾客间重新分配，使购物成为个人判断的练习，也催生了价格标签、商品预包装和全国品牌等配套变革。1917年，田纳西州孟菲斯的Clarence Saunders申请专利，设计出现今常见的通道式布局与出入口旋转门，其Piggly Wiggly连锁大幅推广了自选模式。在美国南方，自选模式无意中促进了种族平等——旧模式下黑人须等白人顾客先被服务，而自选模式让所有顾客平等排队、平等接受服务。二战后该模式传入英国，此处阶级取代种族成为主要社会区分。Sainsbury's开设首批自选店时，部分上流社会女性因被要求自行取货而愤怒，但工人阶级主妇却赞赏其不视社会与经济地位而一视同仁的平等。自选商店以冷漠和理性为代价，换取了一种有限的平等。

---

## 15. 罗尔德·达尔对神经外科的贡献：韦德-达尔-蒂尔分流术

**原文标题**: Roald Dahl's contribution to neurosurgery: the Wade-Dahl-Till shunt

**原文链接**: [https://pmc.ncbi.nlm.nih.gov/articles/PMC3029661/](https://pmc.ncbi.nlm.nih.gov/articles/PMC3029661/)

无法访问该文章链接。

---

## 16. L3Harris公布FAA系统故障原因 全美航班一度停飞

**原文标题**: Cause of FAA systems failure that grounded flights identified, L3Harris says

**原文链接**: [https://www.local3news.com/regional-national/cause-of-faa-systems-failure-that-grounded-flights-nationwide-identified-contractor-says/article_194bc6e5-67cd-57e0-9cf9-ee66f381e067.html](https://www.local3news.com/regional-national/cause-of-faa-systems-failure-that-grounded-flights-nationwide-identified-contractor-says/article_194bc6e5-67cd-57e0-9cf9-ee66f381e067.html)

摘要：美国联邦航空管理局（FAA）及主承包商L3Harris于近日说明11月13日导致全美航班停飞数小时的系统故障原因。10月21日，一名L3Harris技术人员在阿肯色州FAA设施安装新电信路由器时因主光纤线路存在故障而未能成功。11月13日技术人员再次尝试，未察觉线路问题便强行完成配置，导致备份铜线网络产生"信号洪水"级联故障，每秒产生约1000次连接请求，造成全国22个区域空中交通管制中心中17个的无线电通信和雷达数据中断。L3Harris指出，根本原因为两种不同路由器之间的不兼容性，叠加近期铜线转光纤升级所引发。目前该公司已请求路由器制造商进行软件修改，FAA此前已暂停安装Juniper Networks品牌的新路由器。FAA局长贝德福德在众议院航空小组委员会作证，呼吁国会拨款500亿美元（较此前300亿大幅增加）用于升级仍依赖铜线、纸质记录和软盘电脑的老化空管系统。部分议员对预算骤增表示质疑，质疑政府是否有全面的安全升级策略。

---

## 17. 神经功放建模器（NAM）第二代架构 A2 发布

**原文标题**: Neural Amp Modeler (Nam) Architecture 2 (A2)

**原文链接**: [https://www.tone3000.com/blog/introducing-neural-amp-modeler-nam-architecture-2-a2](https://www.tone3000.com/blog/introducing-neural-amp-modeler-nam-architecture-2-a2)

TONE3000联合NAM创始人Steve Atkinson正式发布神经功放建模器第二代架构（A2），为功放、吉他/贝斯效果器及全信号链提供超精准神经捕获。A2实现三大突破：一是音质——在涵盖39种音色的定量测试及逾千人参与、超10万条评分的MUSHRA盲听测试中，A2全面超越Neural DSP V2、IK Multimedia ToneX V2及Line 6 Proxy；二是兼容性——A2-Full面向专业音频，较A1节省30%–40% CPU；A2-Lite面向嵌入式设备，可在仅3美元的ARM Cortex-M7芯片上以50% CPU运行，使TONE3000落地于大众市场硬件；三是完全开源——模型架构、训练代码及推理引擎均免费开放，任何厂商均可集成。Blackstar、HeadRush、Darkglass、Lava Music、Chaos Audio、Dimehead等品牌已宣布支持，更多厂商年内跟进。用户可通过免费TONE3000插件加载A2音色，NAM文件如IR/MIDI文件般跨平台通用，打破品牌封闭生态。TONE3000还开放API供第三方接入其数十万音色库。公司表示，A2旨在让任何设备、任何地区的音乐人都能获取高质量模拟音色，真正实现音色民主化。

---

## 18. Show HN：一款润色编程代理文本输出的图形界面工具

**原文标题**: Show HN: A GUI for polishing the text your coding agent writes

**原文链接**: [https://draftmux.raine.dev/](https://draftmux.raine.dev/)

Draftmux 是一款跨平台 GUI 工具（支持 macOS 11+、Linux、Windows），旨在帮助用户润色编程代理（如 Claude Code、Pi）生成的 PR 描述、Issue、Slack 更新等文本，解决代理聊天界面修改文本体验差的问题。核心功能：①边写边预览，编辑 Markdown 时实时查看在 GitHub、Slack、富文本或纯文本中的最终呈现效果；②选区操作，选中文字后可获取替代方案、缩短或精简，对话仅修改选中部分；③与草稿关联的代理对话，用自然语言要求修改，代理知晓草稿来源的完整会话上下文；④Slack 会话交接，可从 Slack 对话中 fork 并让代理根据已有讨论撰写初稿；⑤一键复制或回传，⌘⇧C 复制目标平台格式化内容，或指示代理"完成，提交 Issue"；⑥文件编辑模式，以 README.md 等文件为草稿打开并在其目录创建独立代理会话。macOS 可通过下载安装、Homebrew 或脚本安装。

---

## 19. Backblaze再度将B2文件名称发送至广告追踪平台

**原文标题**: Backblaze sending the names of files on B2 to an ad tracker again

**原文链接**: [https://bsky.app/profile/simon.overgrown.garden/post/3n2wkmsxzik2b](https://bsky.app/profile/simon.overgrown.garden/post/3n2wkmsxzik2b)

2021年，云存储服务商Backblaze曾承认意外将用户备份文件的元数据（包括文件名）发送给Facebook，引发安全社区广泛批评。近日，研究者Simon Fondrie-Teitler在Bluesky平台发帖指出，在Backblaze因新隐私政策再度引发争议后，他通过检测发现Backblaze正将B2存储平台上用户的文件名称传送给广告追踪方，此次接收方为LinkedIn。这是Backblaze继Facebook事件后又一次将用户文件信息外泄至第三方广告平台的记录，反映出该公司在数据隔离与隐私保护机制上存在持续性缺陷，也令用户对其"不主动分享用户数据"的承诺产生严重质疑。该帖以"又"字强调了事件的重复性，凸显用户信任危机。

---

## 20. C++亟待追赶

**原文标题**: C++ needs to catch up

**原文链接**: [https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast)

摘要：C++联盟主席、Boost核心作者Vinnie撰文指出，C++面临的最大危机并非内存安全，而是现代开发生态的系统性缺失。他本欲以C++开发AI运行时项目Runvil，却因C++缺乏统一包管理器、异步库互不兼容、跨平台依赖整合耗时数周，最终用Rust在50天内完成45个crate、21万行代码的全平台交付。文章以MCP、OpenAI等官方SDK无一收录C++为例，揭示其与现代技术栈的脱节：Rust中tokio、reqwest、serde等库一行引入即可跨平台编译，而C++开发者仍依赖CMake手工拼接，vcpkg和Conan使用率合计不足15%。作者驳斥"AI可弥合生态短板"之说，基准测试表明AI代理在Rust上成功率远超C++，因LLM擅长组合成熟库而非从零生成代码。在AI领域，C++仅存于CUDA内核等底层，上层应用均为Python、Rust或TypeScript，一如当年Fortran退居SciPy底层。文章批评C++标准化陷入"淘金热"，因第三方库分发困难，标准委员会沦为唯一发布渠道，致标准化脱离实际需求。作者呼吁社区正视生态鸿沟，否则C++将从通用语言滑向利基工具。

---

## 21. 假冒Meta广告管理器通过App Store审核 两款抢占苹果搜索广告首位

**原文标题**: Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad

**原文链接**: [https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/)

2026年11月，19款假冒"Meta Ads Manager"应用在12天内通过App Store审核，分属19个不同开发者账号。攻击者采用"远程开关"机制：审核时应用仅展示无害的报价工具或数据看板作为诱饵，获批后由服务端切换，同一应用随即变为仿冒Meta的登录界面，无需提交更新，苹果无法再次审核。两款应用还购买了苹果付费搜索广告，在"ads manager"关键词下排在Meta官方应用之前，图标和名称均高度仿冒。应用内置浏览器加载真实facebook.com登录页，用户输入密码及双因素验证码后，应用读取会话Cookie（c_user、xs等），完全绕过2FA保护。2025年测试表明，登录假应用后2至4小时内广告账户与业务资料即被清空，并以受害者身份发布推广危险组织的违规内容，导致账户永久封禁。作者自2025年7月已向苹果提交含样本、哈希及录屏的完整报告，苹果逐批下架后以"超出范围"关闭。值得注意的是，苹果2026年10月刚收紧了禁止隐藏功能的审核条款，但静态审核无法检测运行后激活的远程功能。该手法不限于Meta，任何依赖用户登录的服务均面临同类威胁。

---

## 22. 基于局域探针的单原子核磁共振

**原文标题**: Nuclear magnetic resonance on a single atom with a local probe

**原文链接**: [https://www.nature.com/articles/s41467-026-78801-5](https://www.nature.com/articles/s41467-026-78801-5)

摘要：原子核自旋因与环境高度隔离而具有长寿命，是量子信息技术的理想载体，但其小磁矩使控制与读出极为困难。本文利用扫描隧道显微镜（STM）中的电子-核双共振（ENDOR）方案，在吸附于MgO/Ag(100)双层的单个⁴⁷Ti原子（核自旋I=5/2）上实现了核磁共振驱动与读出。研究以ESR信号峰高比作为核自旋布居数的测量信号，在450 mT外场下通过双射频源同时驱动电子自旋共振与核磁共振，成功分辨出|↓,−5/2⟩↔|↓,−3/2⟩（约50 MHz）和|↑,−5/2⟩↔|↑,−3/2⟩（约85 MHz）两组核跃迁，并在共振时观察到相邻ESR峰等高，证实了核自旋的有效驱动与饱和。关键突破在于：该实验在电子-核自旋混合可忽略的高场条件下完成，克服了以往低场下NMR跃迁与电子自旋耦合混合、无法独立验证纯核自旋驱动的根本局限。结合有效自旋哈密顿量的数值计算，作者确定了超精细与四极耦合各向异性的物理本质。该工作在原子尺度操控平台上实现了纯核自旋的独立驱动，为核自旋长相干态的操控、STM平台的量子传感与量子模拟拓展奠定了基础。

---

## 23. 重返波士顿五十余载：从1975年VLDB会议中我们能学到什么？

**原文标题**: Return to Boston After 50+ Years: What can we learn from VLDB 1975? [pdf]

**原文链接**: [https://www.vldb.org/pvldb/vol19/p4983-srivastava.pdf](https://www.vldb.org/pvldb/vol19/p4983-srivastava.pdf)

摘要：本文作者时隔五十余年重返波士顿，回顾1975年首届VLDB（超大型数据库）国际会议的历史意义，并从中提炼对当今数据库研究与实践的启示。文章梳理了VLDB 1975会议召开的时代背景——彼时关系模型刚刚由Codd提出，数据库领域尚处于萌芽阶段，而该会议标志着一个跨学科、跨机构学术共同体的正式形成。作者通过对比半个世纪前与当下的技术格局，反思数据库系统在存储引擎、查询优化、事务处理、分布式架构等方面的演进轨迹，同时关注数据湖、云原生、AI驱动分析等新趋势对传统数据库范式的冲击。文章强调，VLDB 1975所确立的开放交流、理论联系实际、跨领域协作的学术传统，对当前面对大规模异构数据与智能计算融合挑战的数据库社区仍具有深远指导价值。作者呼吁学界在追逐新技术的同时，不忘基础理论建设与学术共同体的凝聚力，以历史镜鉴指引未来方向。

---

## 24. 年度最繁忙的一周，Anthropic 却暂停了我们的服务

**原文标题**: Anthropic suspended us in the busiest week of the year

**原文链接**: [https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/)

AI客服公司Konvo AI在黑色星期五后业务最关键的时段遭遇Anthropic突然停用Claude模型。一周前该公司收到通知，称其流量疑似蒸馏行为，限24小时内说明。被标记的实为自动化测试套件——以固定脚本对话验证客服agent质量，并非训练自有模型。团队数小时内即回复，提交代码、日志等全部证据并主动询问合规方案，却换来一周沉默，随后模型被直接停用，无通知、无原因、无申诉渠道。得益于预设的多模型备用机制，商户服务未受中断。该公司日均Claude支出约1300美元，作者认为Anthropic有权做蒸馏检测，问题在于标记后的处理：不回应、不给理由、不给人工对接，在业务高峰直接切断服务。此外，因客户隐私承诺，该公司全程走零数据保留通道，作者质疑注重隐私的合规客户是否反而更易被误伤。文章呼吁Anthropic做到：及时回复、暂停须附理由与申诉途径、提前通知，"把客户当人而非流量"。

---

## 25. Show HN：GoModel——开源AI网关，LiteLLM替代方案

**原文标题**: Show HN: GoModel – an open-source AI gateway – LiteLLM alternative

**原文链接**: [https://gomodel.enterpilot.io/](https://gomodel.enterpilot.io/)

GoModel 是一款用 Go 语言编写的开源 AI 网关（MIT 许可），定位为 LiteLLM 的高性能替代方案。它提供统一的 OpenAI 与 Anthropic 兼容 API，支持 39 家 AI 提供商（OpenAI、Anthropic、Gemini、Bedrock、Groq、Ollama、vLLM 等），开发者仅需更改 base_url 即可切换供应商，无需改动应用代码。核心功能涵盖：模型别名与虚拟模型、自动故障转移与熔断、按用户/团队的用量与费用追踪、精确匹配及语义缓存、按路径的作用域工作流（可独立配置缓存、审计、预算、限流），以及完整审计日志。性能上，中位延迟 2.32ms（LiteLLM 为 79ms），峰值吞吐 4350 请求/秒，内存仅 83MB。部署极为轻量：单二进制文件，内置管理面板，存储从 SQLite 起步可扩展至 Postgres/Mongo，支持 Docker、K8s 及裸机运行，适配本地模型场景。商业版 Pro 额外提供提示词压缩、OIDC 单点登录、智能路由等能力，21 天免费试用。

---

## 26. 红发与麻醉耐药性：MC1R基因突变的影响

**原文标题**: Red heads are linked to a mutation that makes them resistant to anesthesia (2024)

**原文链接**: [https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia](https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia)

红发人群（全球不足2%）因MC1R基因突变产生红色色素而非黑色素，该突变可能同时影响大脑中其他黑皮素受体，导致痛觉更敏感、对麻醉药更耐受。2004年《麻醉学》杂志研究指出，红发者全身麻醉用量可能多约20%；局部麻醉方面，利多卡因对红发人群效果较差，注射型尤为明显。疼痛测试显示，红发者对冷热刺激更敏感，但对电刺激痛觉无显著差异。不过研究并非完全一致，2012年和2020年部分研究未发现明确关联，或认为红发与痛觉敏感由两个独立基因突变引起。麻醉专家塞斯勒医生建议红发人士：主动向医生或牙医告知自身发色特征；局部麻醉起效可能较慢，应多等待数分钟；切勿因怕痛而回避必要的医疗和牙科护理。他强调，麻醉剂量均为个体化调整，红发者无需过度担忧。

---

## 27. Clairic与Clairic-flash正式开放模型权重

**原文标题**: Clairic and Clairic-flash are now open-weight

**原文链接**: [https://blog.cloudflare.com/open-clairic/](https://blog.cloudflare.com/open-clairic/)

Cloudflare宣布推出Clairic和Clairic-flash两款开放权重提取模型，标志公司转型为前沿AI"新实验室"。Clairic为预览版的重大升级，采用全新并行槽位自回归生成架构，大幅提升文本、图像及PDF的提取准确率，支持跨页读取最多四页内容，新增对表格、列表、日期及算术运算的处理能力。Clairic-flash为90亿参数轻量版，兼顾速度与精度。内部评测显示，两款模型在多项基准上优于Liquid AI D1.2和Scaledown Extract，响应延迟均低于一秒。模型已在Workers AI上线，完整权重同步开放至Hugging Face。定价方面，27B版Clairic为每百万输入tokens 0.24美元，9B版Clairic-flash为0.10美元，仅收取输入费用；2026年12月1日前两者均享0.10美元促销价。Cloudflare将开发团队重新定位为"Workers AI超级智能团队"，旨在以专用小模型帮助用户降低对大型LLM的依赖与成本。

---

## 28. 吃胖到无法飞行的"胖妞"鹰减重后重获自由

**原文标题**: 'Big fat lady' hawk who ate too many chickens to fly soars free once again

**原文链接**: [https://www.cbc.ca/radio/asithappens/hefty-hawk-released-9.7439479](https://www.cbc.ca/radio/asithappens/hefty-hawk-released-9.7439479)

摘要：美国弗吉尼亚州罗阿诺克市一只红肩鹰因大量捕食居民区散养鸡只，胖到无法飞行，被居民仰面朝天发现于车道上。西南弗吉尼亚野生动物中心排除伤病后确诊其体重达910克，接近该物种平均体重的两倍，遂将其昵称为"大胖妞"并收入院治疗。中心为她制定每日仅20克鼠类食物的饮食方案，并通过在围栏中驱赶她来回飞行的方式强制锻炼。经约一个月"健身训练营"，该鹰减重230克，恢复飞行能力。11月27日，中心在罗阿诺克一所高中外举行释放仪式，数十名曾关注她网络故事的民众到场见证。运营总监麦格拉斯表示，邻居养鸡户已获预警，鹰身已安装追踪标签以防再犯。她坦言虽不舍，但"希望再也别见到她"。麦格拉斯还幽默指出，被关押和强制节食的经历大概率让本就不亲近人类的鹰更加警惕人类，这反倒有助于她远离居民区的鸡群。麦格拉斯认为，野生动物在寒冬前大量进食是天性，不必苛责，自由才是对动物最好的归宿。

---

## 29. 以Clojure视角看Chez Scheme

**原文标题**: Chez from a Clojurian perspective

**原文链接**: [https://get-aksh.com/blog/chez-from-a-clojurian-perspective](https://get-aksh.com/blog/chez-from-a-clojurian-perspective)

作者是一名Clojure开发者，因Clojure启动时间不适合富文本编辑器而转用Chez Scheme，历经一年实践，从语法、多态、宏、续延、交互开发与库生态六个维度展开对比。语法上，Scheme缺乏向量、映射等数据字面量，依赖括号与引号，略显繁琐；let绑定对需显式分组。多态方面，Clojure提供统一泛型接口，Chez则需类型特定函数，但这也促使开发者构建领域模型。宏系统中，syntax-rules易上手，syntax-case功能强大但学习曲线陡峭，作者最终认为Scheme宏在编写大型宏时更具优势。续延功能虽强大，实际仅用于协作式线程与提前返回；条件系统比异常通用，但作者倾向于规避。交互式开发是Chez短板，模块不可变使体验不及Clojure。库生态薄弱，但C语言FFI能力出色，GTK等可无缝集成。总结：Scheme工具正交且强大，但缺少现代语言便利；适合对二进制体积与启动速度有要求的场景，否则Clojure或Racket更为合适。

---

## 30. 航海考古中的防水涂层：罗马共和国时期沉船材料研究

**原文标题**: Adhesive coatings in naval archaeology: Materials from Roman Republican wreck

**原文链接**: [https://www.frontiersin.org/journals/materials/articles/10.3389/fmats.2026.1758862/full](https://www.frontiersin.org/journals/materials/articles/10.3389/fmats.2026.1758862/full)

摘要：船舶建造与维护中，防水涂层对船体水密及防腐蚀至关重要。本文以克罗地亚帕日内湾发现的罗马共和国时期沉船Ilovik–Paržine 1（约公元前170年，榫卯结构）为研究对象，首次将分子分析、花粉分析与统计指标相结合，系统研究古代船舶防水涂层。研究采用衰减全反射傅里叶变换红外光谱（ATR-FTIR）和气相色谱-质谱联用（GC-MS）获取涂层结构分子信息，通过生物标志物判定材料来源与变质程度；同时借助花粉组合分析揭示涂层生产地与施用地的植被环境。文章还回顾了从美索不达米亚沥青、地中海与亚得里亚海地区松焦油、蜂蜡混合物（即老普林尼所载"zopissa"）到东南亚龙脑香树脂等全球船舶涂层材料的历史演变，展现了显著的地理多样性与技术传承。该沉船的年代由AMS碳十四测年及陶器类型学共同确证。本研究表明，这一跨学科方法不仅能解析材料性质与制造工艺，更能还原航海技术、船舶全生命周期及其环境背景，为航海考古学开辟了新路径。

---

