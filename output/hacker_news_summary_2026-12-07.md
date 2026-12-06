# Hacker News 热门文章摘要 (2026-12-07)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 让开源模型成为数学家可靠的研究助手

**原文标题**: Making open-source models reliable research assistants for mathematicians

**原文链接**: [https://hy.tencent.ai/research/hymath?langVersion=en](https://hy.tencent.ai/research/hymath?langVersion=en)

无法访问该文章链接

---

## 2. HN 展示：德军英格玛密码机全解

**原文标题**: Show HN: German Enigma Machine Walkthrough

**原文链接**: [https://raemond.com/enigma/](https://raemond.com/enigma/)

摘要：作者用系列交互演示，把英格玛密码机从里到外拆解清楚。英格玛本质是一个电路：26 个按键是开关，26 个灯泡是指示灯，中间导线经过打乱的接线盒，构成单表替换密码，但替换密码太弱，频率分析即可破解。为此把接线盒做成可转动的“转子”，每按一键换一次线路，形成多表密码。机器串联三个转子，左端加装固定反射器：一来使加密与解密互为逆运算，收发双方只需同样设置；二来任何字母永不变回自身，这一漏洞被布莱切利园利用。右侧转子每次按键步进一格，并通过棘轮与缺口环、三个卡爪的联动带动中间转子，产生并非刻意设计的“双步进”，使周期为 16900 而非 17576。字母环可 26 档调整，改变接线核心与缺口位置；前面板插线板用十根电缆交换字母，单独看只是替换，却带来约 150.7 万亿种组合。加上转子选择顺序、环位与初始位置，总配置约 1.6×10²⁰ 种。逐一穷举在当时不可行，波兰的列沃夫斯基、罗日茨基和齐加尔斯基以及图灵、韦尔奇曼的炸弹机都是靠机器自身结构与操作员失误分批排除，最终破解。

---

## 3. 破解苏黎世一家律所橱窗上的密码文字

**原文标题**: Cracking the cryptogram in a Zürich law firm's window

**原文链接**: [https://www.dogatekin.com/blog/zurich-cryptogram/](https://www.dogatekin.com/blog/zurich-cryptogram/)

作者在苏黎世Höschgasse电车站旁Walder Wyss律所大楼橱窗发现一组奇异符号，判断为密码。每个符号可编为“角字母+左右高度”的代号（如A13，最多48种）；文本右对齐、似从右向左读，但作者认为只是从背面观看，实际应从左到右，故第6幅为开头、第1幅为结尾。转录后发现重复词组多，属简单替换密码。作者用模拟退火加四元组（quadgram）统计评分求解：德语语料的结果看似通顺却非德语，却出现拉丁语后缀；改用拉丁维基语料后，各次起点均收敛到同一段可读拉丁文。第1幅是题记：受苏黎世法学专家Silvanus与Albanus之托，Ursus Beatus Ruber于2015年依奥维德《变形记》第一卷以密码文字写下世界四个时代。Silvanus（森林）＝德语Wald，Albanus（白）＝Wyss，Ruber（红）＝Rot，作者即瑞士建筑师、自称“几何工程师”的Urs Beat Roth。其余五幅为《变形记》第89—150行；此前不解的竖线实为诗行结束标记。

---

## 4. 你能多快破解一条椭圆曲线？

**原文标题**: How fast can you break an elliptic curve?

**原文链接**: [https://ecdlp.live/](https://ecdlp.live/)

摘要：ecdlp.live 是一个每日运行、公开可查的“金丝雀”项目，用于追踪素数域与配对友好型椭圆曲线在现实中究竟能被多快破解，覆盖从浏览器端可解的 36 位小曲线到 TLS、比特币、以太坊及 BLS12-381 等生产级曲线。站点列出 12 条素数曲线与 6 条配对友好曲线，并标注各自的 Pollard's rho 工作量（如 ECDLP-36 为 2^18 次运算，secp256k1 与 P-256 约 2^128，P-384 为 2^192）以及对应的 RFC 9380 哈希到曲线方案（SSWU、SVDW、Elligator 2、3-或 11-同构等）。配对曲线部分还涉及离散对数难点：SS-128 约需 2^42 次 NFS，BN254 约 2^100 次 exTNFS，BLS12-381 约 2^124 次 SexTNFS。项目由 cryptography.consulting 运营，并提供开源 Rust 命令行工具。

---

## 5. 卢特尼克干预英伟达调查，商务部下属官员只好求助联邦调查局

**原文标题**: Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI

**原文链接**: [https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi)

美国CBS新闻称，商务部长卢特尼克与出口管制局（BIS）负责人凯斯勒多次阻挠本部门对英伟达芯片输华的内部调查，约五六十起案件在与黄仁勋及其首席法律顾问泰特会谈后被“砍掉”，调查人员最终不得不把材料转交联邦调查局，部分线索牵出涉案金额数十亿美元的芯片走私案。涉案公司Megaspeed的CEO爱丽丝·黄与英伟达CEO黄仁勋有婚外情，Megaspeed最终购入130亿美元英伟达服务器。卢特尼克发言人否认干预，称相关说法“完全虚假”。黄仁勋在参议院银行委员会作证时否认违反出口管制，但承认婚外情一直持续到2026年初、并指示公司对外发言人隐瞒，还透露特朗普与万斯曾亲自致电劝他复职；沃伦等参议员指出特朗普家族与卢特尼克家族均持有英伟达股份。特朗普随后在Truth Social上攻击沃伦，并称不愿成为“胡佛”。文章另提及鲁比奥对俄和谈的表态与特朗普特使说法相左。

---

## 6. 我无意间开始在意椰子水

**原文标题**: I randomly started caring about coconut water

**原文链接**: [https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html](https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html)

摘要：作者26岁时在Trader Joe's偶然喝到一瓶粉红色的椰子水，发现其配料只有椰子水，粉红色来自氧化，类似苹果切开后褐变。文章解释了橙汁多放在冷藏柜、苹果汁多常温 shelf-stable 的原因：巴氏杀菌会破坏香气物质，椰子水同样如此。2011年前美国超市几乎全是经过巴氏杀菌的椰子水；当年Harmless Harvest推出用高压处理（HPP）杀菌的“生”椰子水，需冷藏且价格约为普通产品两倍，但营养略好。作者认为因此大多数人从未喝过未杀菌椰子水。椰子需热带气候，美国本土柑橘84%产自加州，椰子则不行。喝惯粉红椰子水后能分辨出young/old椰子、泰国与越南产地的风味差异：有的厚重深沉，有的清爽刺激，且很难再回到杀菌产品。作者因此建立评分表格，并“凭感觉”写了个网站，公开40多款、30个品牌的评测排名，结果杀菌产品几乎普遍得分更低；前三名为Harmless Harvest、Nana's Farms和Costco自有品牌Kirkland。他每周仅数十访客，希望爬虫能传播评测， subtly 影响大众。

---

## 7. 大语言模型生成的 UI 异味及如何避免

**原文标题**: LLM UI smells and how to avoid them

**原文链接**: [https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)

摘要：文章以电影摄影中"无动机的镜头运动"作类比，指出 LLM 生成的界面同样充满炫技式装饰：滚动视差、紫色渐变、玻璃拟态、等宽字体标签等。成因有三：模型趋向训练数据的"统计均值"（2019–2024 年通用 Tailwind/Dribbble 模板）、RLHF 评审者偏好看起来"高投入"的炫目输出，以及提示词上下文泄漏进用户可见文案。文中归纳八类异味：等宽"眉标"（如 01 — FUNCTION）、上下文泄漏（向用户解释技术栈与架构）、脉冲徽章与伪遥测、泛滥的紫/极光配色、"指甲盖"卡片与卡片嵌套、emoji 过度装饰、浮夸营销话术（Elevate、Supercharge 之类），以及为避俗而落入"独立黑客审美"（奶油底色、衬线体、双斜杠）的第二重陷阱。修复原则：动效与边框只为传达状态或层级，徽章仅用于异常与进行中状态，容器靠留白与排版建立层级，图标用统一单色图标集。最后附上线前自查清单：动机、眉标、遥测、泄漏、文案语气、容器、图标。核心是：只为展示技巧而存在的设计，一律删掉。

---

## 8. 运营 LLM 蜜罐网络的收获

**原文标题**: Learnings from running an LLM honeypot network

**原文链接**: [https://vectoral.com/blog/llm-honeypot-network](https://vectoral.com/blog/llm-honeypot-network)

为收集欺诈与滥用数据，团队搭建了模拟配置错误的 LiteLLM、Ollama、vLLM 诱饵服务。四周内共收到 11,312 个 IP 的 42.6 万次请求，首个恶意请求 5 小时内到达；38% 的地址只出现一次，仅约 6% 真正调用模型生成内容。流量中 76.5% 为侦察（模型列表、版本、健康检查），7.5% 寻找 .env、.git 和云凭据，6.4% 针对其他软件漏洞利用，5.8% 未授权调用，1.8% 越狱，1.4% 探测 MCP 服务，0.7% 篡改管理路由。攻击者常用变换数字的谜题和唯一标记验证模型真伪，单一地址曾重复同一提示 7,613 次。越狱很少（约 33 个地址），多用于网络攻击或窃取系统提示词。Ollama 无鉴权的管理接口可被用来读取系统文件、外连探测、扫描内网，并有 175 次从陌生 IP 拉取伪造“模型”，甚至试图替换底层模型以污染客户端。结论：这类组件一旦无鉴权暴露公网，几分钟内就会被扫描发现。

---

## 9. 12年后，Mt. Gox 仍未完成对债权人的赔付

**原文标题**: Mt. Gox still hasn't finished paying creditors, 12 years on

**原文链接**: [https://blog.everstrike.io/mt-gox-repayment-timeline/](https://blog.everstrike.io/mt-gox-repayment-timeline/)

Mt. Gox 受托人于2026年10月16日获法院许可，第四次将偿债期限推迟至2027年10月31日，距该交易所停止提币已逾13年。2014年2月约85万枚BTC被盗，3月在旧钱包中找回约20万枚，成为后来赔付的主要来源。2021年11月通过的重整计划改以BTC与BCH偿还约2.4万名债权人，规模约90亿美元；2024年7月开始赔付，通过Bitbank、Kraken、Bitstamp、SBI VC Trade等交易所发放，首月已付逾1.7万人，2025年3月约1.95万人。债权人须先在赔付交易所开户并通过身份验证，未走完流程者仍未获偿，案件无法结案。链上机构Arkham估算，遗产钱包现持约34387枚BTC，为最初约14.1万枚的24%，一年多来几乎未变；受托人未公布剩余欠款或下次赔付时间。官方通知仅发布于mtgox.com，勿轻信索要“确认债权”的链接。

---

## 10. 以旋转傅里叶代理实现无处不在的量化

**原文标题**: Quantization Everywhere with Rotated Fourier Surrogate

**原文链接**: [https://arxiv.org/abs/2612.00568](https://arxiv.org/abs/2612.00568)

摘要：量化是神经网络高效部署的关键，但其优化几乎完全依赖直通估计器（STE）：STE 用恒等映射代替量化算子的导数，丢弃了算子结构，导致前向与反向传播不一致，从根本上限制了量化模型的质量。为此本文提出旋转傅里叶代理（RFS），一种在 STE 基础上引入更具原则性梯度估计的统一框架，以解析方式反映量化算子结构，同时保持稳定且计算高效。作者给出严格理论保证，说明 RFS 梯度条件良好、优化性质有利；该方法即插即用，配合优化核后额外开销可忽略。实验覆盖整数与浮点量化、权重与激活量化，以及量化感知训练、量化感知蒸馏和训练后量化等范式，架构包括大语言模型、扩散语言模型、视觉 Transformer 与卷积神经网络，应用涵盖生成式推荐、图像分类、预训练和推理后训练。结果一致优于强 SOTA 量化基线，显示其在量化范式、模型架构与应用上的广泛适用性。

---

## 11. 2026年使用初代Kindle Paperwhite（第5代）

**原文标题**: Using Kindle Paperwhite first gen (5th gen) in 2026

**原文链接**: [https://issei.space/blog/kindle-paperwhite-5th-gen-2026/](https://issei.space/blog/kindle-paperwhite-5th-gen-2026/)

摘要：作者为减轻手机阅读造成的眼疲劳，花20美元买了二手初代Kindle Paperwhite（官方第5代，6英寸E Ink、2GB存储）。文章指出纯读书无需越狱，用Calibre把epub转成azw3即可；作者是为了运行自制脚本才动手。由于老机型无法登录亚马逊、旧浏览器HTTPS故障导致WinterBreak 2失效，他改为先降级到5.4.4安装K5越狱，再升级到5.6.1.1并打热补丁（降级→越狱→升级→热补丁）；切勿恢复出厂设置，否则无法重新注册，也需用能传数据的USB线。安装全靠USB手动复制：KUAL的.azw2放documents/，KOReader压缩包内容复制到根目录，kterm文件夹放进extensions/，层级放错就不会显示。实际读书流畅，大PDF略慢，飞行模式下没有通知干扰。用“no framework”方式启动KOReader可避免原厂界面闪烁，并装SimpleUI插件精简界面；缺点是退出后重启慢、连电脑前须先退出KOReader，可改用SSH/SFTP、网盘或OPDS传书。后盖发黏，建议配翻盖保护壳；电池仍约90%。作者认为物有所值，还计划把它用作Miniflux的RSS阅读器，或Grafana、Home Assistant的DIY墨水屏。

---

## 12. 线粒体究竟有多热？

**原文标题**: How Hot Are Mitochondria?

**原文链接**: [https://matthewleighton.substack.com/p/how-hot-are-mitochondria](https://matthewleighton.substack.com/p/how-hot-are-mitochondria)

2018年有研究团队用荧光温度探针MitoThermo Yellow测得线粒体内部约50℃，而细胞其余部分仅38℃；此后多个小组用不同探针重复实验，均发现代谢活跃的线粒体比 surroundings 环境高1至10℃，即使化学阻断质子梯度作对照也存在差异。然而热传导估算显示，直径1微米、置于38℃体液中的球体若要维持10℃温差，需要持续1000万皮瓦的功率，而单个线粒体的功率预算只有约0.1皮瓦，整个人类细胞也仅约100皮瓦，即便按最乐观的热传导参数估算，差距仍达约八个数量级，在物理上不可能成立。这一理论与实验的长期矛盾被称为“热点线粒体悖论”。文章进一步解释：线粒体直径约1微米、由约10纳米厚的双层膜包裹，是细胞的能量工厂，功率密度高达每立方米10万瓦，远超太阳核心的约300瓦；而温度概念本质上依赖平衡态下对大量自由度的平均，在线粒体这种极小且远离平衡的系统中本身定义模糊。因此结果可能是测量失真或另有物理机制，谜底仍未解开。

---

## 13. 蛇也能“翻跟头”：最新慢动作影像揭示其翻滚绝技

**原文标题**: Snakes can cartwheel, hilarious new slow-motion footage shows

**原文链接**: [https://www.sciencefocus.com/news/snakes-cartwheel-footage](https://www.sciencefocus.com/news/snakes-cartwheel-footage)

摘要：日本东邦大学的一项研究发现，没有四肢的蛇也能像侧空翻一样快速翻滚前进。生物学家从多个角度拍摄了分布于东南亚的侏吕草蛇（蛇类）翻滚的画面。这种“翻跟头”式移动速度可达每秒3.7米（约12.1英尺），是其最快爬行速度的近四倍，且能在仅20厘米宽的窄道上精准行进，是遭遇危险时极有效的逃生方式。慢动作分析显示，蛇并非像人那样整体旋转身体，而是将身体向左、向右交替甩动，以身体两侧轮流触地，同时头部始终保持抬起、朝前且相当稳定——正如芭蕾舞者旋转时保持头部不动，从而减少翻滚对头部和感觉器官的干扰。第一作者、东邦大学生物学家小岛洋介表示，结果令人惊讶：只有通过视频分析才发现蛇能稳定头部，并依靠一套出人意料且复杂的协调动作实现。他认为该研究“比滑稽更有趣”，但也能理解有人会觉得这些动作很好笑。

---

## 14. Mirage：22 MB 模型一体化完成视觉理解、OCR、检测、分割与决策

**原文标题**: Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB

**原文链接**: [https://cactuscompute.com/blog/mirage](https://cactuscompute.com/blog/mirage)

Cactus 发布端侧视觉模型 Mirage：5130 万参数、约 22 MB（2-bit Cactus 量化），在 Galaxy S26 NPU 上端到端 74 ms、CPU 107 ms，与 Needle、Whistle 共用同一引擎，面向手机、穿戴设备与机器人。单次前向输出结构化 JSON，涵盖场景描述（英德法西意荷波七语）、开放词表的目标框与属性（颜色、形状、材质，同一实体共享 id）、实例分割掩码、仅支持拉丁文的 CTC OCR（306 字符集）、空间关系与事件，以及可选决策表单（枚举、计数、文本框）。架构上编码器共享：5 阶段卷积干、16×16 特征图、16 个 HConvGLU 块与 12 个 GQA 注意力块、4 个 register token，产生 256 个图像单元；检测与掩码头复用早期细节特征。HConvGLU 用固定 Walsh-Hadamard 变换加 65 通道带状卷积，权重比全 512×512 矩阵少约 8 倍。多数矩阵 2-bit，词嵌入与 mHC 路由 4-bit，卷积带保持 16 位浮点。8 层解码器写短引用以省 token。与 Qwen3-0.6B 组合在 256 道 VQAv2 题上得 31.3 分，加入推理轨迹无明显收益。pip 安装 cactus-compute 即可试用，权重与配置已上 Hugging Face。

---

## 15. 智能体记忆的残酷教训

**原文标题**: The bitter lesson for agent memory

**原文链接**: [https://hatchery.build/blog/the-bitter-lesson-for-agent-memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

摘要：文章借《记忆碎片》与Sutton“残酷教训”提出：通用方法胜过人工领域知识，智能体记忆亦然。模型如患顺行性遗忘，需外部系统维持跨会话上下文。作者认为专用记忆系统在压缩阶段就会丢失任务相关信息，而让智能体用SQL与FTS5检索自身事件日志，可把压缩推迟到查询时，在主流记忆基准上比肩或超越专用系统，并随模型智能提升而扩展。文中按编码、巩固、检索三个阶段，以及开环/闭环两类机制，梳理Mem0、Supermemory、Mastra、Codex、Letta、Claude等方案，主张以不可变事件日志加派生视图（笔记、wiki）的层级设计最大化检索的认知价值。实验选取DolphinBench、LongMemEval V1/V2、BEAM、Continual Learning Bench五个基准，区分“回忆”与“迁移”两类测试，在GPT-6.1 Sol/Terra、GPT-6 Luna及Claude系列模型上验证。

---

## 16. 特朗普豁免得州一工厂 pollution 规定，该厂正排放致癌物

**原文标题**: Trump Waived the Pollution Rules at a Texas Plant. It's Spewing Carcinogens

**原文链接**: [https://www.nytimes.com/2026/12/06/climate/port-neches-chemical-trump-waiver-tests.html](https://www.nytimes.com/2026/12/06/climate/port-neches-chemical-trump-waiver-tests.html)

无法访问该文章链接

---

## 17. Artie（YC S23）正在招聘资深/专家级工程师与企业级客户经理

**原文标题**: Artie (YC S23) Is Hiring Senior/Staff Engineers and Enterprise AES

**原文链接**: [https://artie.com/careers](https://artie.com/careers)

摘要：YC S23 批次创业公司 Artie 目前开放 5 个全职岗位，工作地点均在美国旧金山，且要求到岗坐班（on-site）。岗位分为两大类：工程类为资深软件工程师（Senior Software Engineer）；销售与客户类包括企业客户总监/企业客户经理（Enterprise Account Executive）、创始客户成功经理（Founding Customer Success Manager）、销售开发代表（SDR）以及解决方案工程师（Solutions Engineer）。招聘信息中同时提供产品入口，鼓励用户“免费开始使用”并“观看数据实时同步/复制”，或“预约演示”以进一步了解详情。整体来看，公司正处于团队扩张期，既补充研发力量，也在搭建完整的企业级销售与客户成功体系。

---

## 18. 关键矿物回收如何做到“可融资、可承保”

**原文标题**: What It Takes to Make Critical Mineral Recovery Bankable and Insurable

**原文链接**: [https://ccsi.columbia.edu/news/what-it-takes-to-make-critical-mineral-recovery-bankable-and-insurable/](https://ccsi.columbia.edu/news/what-it-takes-to-make-critical-mineral-recovery-bankable-and-insurable/)

摘要：该文为Lisa专栏（Lisa’s Take）“循环经济”板块2025年11月8日发表的文章，题为《韧性缺口暴露无遗》，聚焦关键矿物回收要让项目具备可融资性（bankability）与可保险性（insurability）所需的前提条件。核心论点是：关键矿产供应链存在明显“韧性缺口”，回收技术与产能虽有潜力，却难以获得银行贷款与保险机构的风险认可。文中隐含的关键要素包括：经过验证的成熟技术与实际运行数据、稳定可追溯的废料原料供应、明确的产品出路（包销/承购安排）、可核查的环境与碳排数据、可预期的政策与监管支持，以及能把技术与市场风险转化为可承保风险的标准、认证与风险分担机制。需注意，本页提供的内容仅为标题与栏目导航信息，正文细节未包含在内，具体论证需查阅原文。

---

## 19. OpenAI 年末冲刺提升营收，仍落后于内部目标

**原文标题**: OpenAI trails internal targets in year-end push to increase revenue

**原文链接**: [https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56](https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56)

摘要：无法访问该文章链接。您仅提供了标题与网址，未附上正文内容，我也无法联网获取该网页，因此无法概括文章要点。若需摘要，请将文章正文粘贴过来，我会另行整理。

---

## 20. Gemini API 的会话中途系统指令

**原文标题**: Mid-conversation system instructions in the Gemini API

**原文链接**: [https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

摘要：Gemini API 通过 Interactions API（v1beta）推出预览功能，允许开发者在长对话中途更新系统指令或工具，同时保留提示词缓存。此前开发者只能把新指令塞进用户消息（权重低、易被模仿），或直接改写系统指令/工具，导致缓存失效、成本与延迟上升。新方案要求每轮保持顶层 system_instruction 与 tools 不变，在 input 数组中把 system_input 步骤放在 user_input 之前，并通过 previous_interaction_id 关联上一轮。system_input 与顶层指令同等权威、优先于用户消息，可持续生效至会话结束；冲突时以最新指令为准。每轮可发送一个 system_input，可含文本、工具更新或两者。工具方面，通过 added_tools 与 removed_tools 动态增减函数（API 先移除后添加，便于替换定义），暂不支持 MCP 工具，建议附文本说明以让模型解释原因。这些字段仅用于引导行为，后端仍须对每次函数调用做鉴权，并避免将不可信内容放入 system_input。适用场景包括会话相关约束、长对话指令强化、动态权限与模式切换、线上依赖变化应对及大型工具集按需加载。计费上无额外费用，system_input 令牌按标准输入价计费，早先轮次仍可享缓存价。目前面向全部 Gemini 4 模型开放，Gemini 企业版 Agent Platform 支持随后推出。

---

## 21. 让 Xbox 游戏的开发与发行更简单

**原文标题**: Making It Easier to Build and Ship Games on Xbox

**原文链接**: [https://news.xbox.com/en-us/2026/12/02/making-easier-build-and-ship-games-xbox/](https://news.xbox.com/en-us/2026/12/02/making-easier-build-and-ship-games-xbox/)

微软发布多项 Xbox 开发者更新，聚焦性能提升、发行提速与玩家触达。画面与性能方面：AMD FSR 4.1.2 及 Lite 超分辨率登陆 Xbox，在降低 GPU 占用的同时带来更清晰画面与更流畅帧率；GDK 新增 xdxc.exe，采用实验性 Mesa ACO 后端，编译速度快 4-5 倍，运行时性能最高提升 16%；通过高级着色器传递（ASD）可加快 PC 游戏加载；PlayFab Foundation Mode 让上架 Xbox 即免费获得匹配、组队、进度、游戏经济与实时运营等跨平台服务。发行方面：取消前置概念审核，最多节省 14 个工作日；ID@XBOX 开发者可将零售主机用作开发机；PC 远程工具把设备配置从 10-20 分钟缩短至约 1 分钟；docs.xbox.com 文档站开启公开预览。触达玩家方面：新 Xbox CLI 可将 Partner Center 任务脚本化；Playtest 支持向最多 1 万名玩家分发私有测试版本，无需认证与商店页面；12 月 4 日起提供单次使用的测试版兑换码；同时更新商店、成就与 Gamerscore 政策，取消跨平台重复成就。

---

## 22. 联发科 MT7601U USB WiFi 网卡的开源固件

**原文标题**: Open source firmware for MediaTek MT7601U USB WiFi cards

**原文链接**: [https://github.com/matu6968/open-mt7601u-fw](https://github.com/matu6968/open-mt7601u-fw)

本文介绍联发科 MT7601U USB 802.11n 网卡 RAM 固件的开源项目：Linux 的 mt7601u 驱动负责关联、密钥安装、信道与速率控制，MAC 处理硬件加解密，固件负责启动、USB/DMA、eFuse 读取与射频校准。构建需 Make、Python 3.10+ 和主机 C 编译器，引导交叉编译器另需 C++ 及 GMP/MPFR/MPC；make toolchain 从本地源码构建 nds32be-elf 的 GCC 16 与 binutils 2.47，不联网下载。默认 -Os 与 LTO，镜像 32,808 字节（无 LTO 为 35,360），仅向量、入口、IQ 跟踪、分组诊断和日志环使用固定地址。两种诊断镜像均内置 WPA/RSN 组密钥重协商；32 字节头以 UTC 记录链接时间，可用 SOURCE_DATE_EPOCH 实现可复现构建。固件应放入 /lib/firmware/updates/ 对应路径后重新插拔加载，回滚同理。配套驱动补丁支持 2.4 GHz 热点 AP、Wake on WLAN 和 Andes LED 命令；WEP40/104 与 TKIP 硬件密钥路径尚待端到端验证。源码采用 GPLv2 并附许可例外。

---

## 23. 本地模型如今已足够好用

**原文标题**: Local models are good enough now

**原文链接**: [https://www.potluria.com/blog/local-models-are-good-enough-now](https://www.potluria.com/blog/local-models-are-good-enough-now)

摘要：作者称几个月前因 Qwen3.8-27B 发布而缩减了 Claude 订阅用量，因为该开源权重模型已能解决其问题域中的大多数任务，新发布的 Inkling 2 Mini 则达到了“足够好”的美国模型水准。他指出，这类小模型的突出共性是：量化版可在 24GB 显卡上运行、支持视觉输入，配合 8 位量化 KV 缓存可容纳 20 万 token 以上上下文。量化造成的智能损失很小，一般 4 位以下才明显下降。24GB 显卡价格可承受（约千美元的 RX 7900 XTX 等 AMD/Intel 卡），社区生态也最活跃，且权重与上下文全载入显存更省心。20 万 token 上下文足以完成多数任务、减少压缩，超过则输出质量下降。但他提醒要放低预期：本地推理速度、并发能力不及服务商，尤其应警惕“多智能体并行”这类只有托管厂商能提供的范式。单机单卡难以并行多会话，因此需要自行编写智能体调度器排队使用 GPU。作者认为，花时间弄懂本地推理如何融入自身用法，是对未来托管模型不可用的一种对冲。其结论仅限于自身问题域，因人而异。

---

## 24. 盖亚发布含二十亿颗恒星的银河系及邻近天区星图

**原文标题**: Gaia unveils two-billion-star map of our galaxy and beyond

**原文链接**: [https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond)

摘要：欧洲空间局“盖亚”（Gaia）探测任务公布了最新天体测量星图，收录约二十亿颗恒星的精确位置、亮度、距离与自行等数据，把人类对银河系的三维刻画推进到新阶段。相关配图以侧向（edge-on）视角展示了银河系盘面及其邻近的卫星星系，直观呈现星系盘的薄平结构与周边伴星的空间关系。该星图不仅记录了银河系内恒星的天测信息，也延伸到更远的邻近天区，为天文学家研究银河系的结构、旋臂与晕族分布、恒星族群年龄，以及银河系与邻近星系的引力相互作用和演化历史，提供了迄今最系统的天体测量基础资料。

---

## 25. Minisign 2 Is Here

**原文标题**: Minisign 2 Is Here

**原文链接**: [https://00f.net/2026/12/04/minisign2/](https://00f.net/2026/12/04/minisign2/)

文章之前已经处理过

---

## 26. 英特尔确认多款CPU存在超线程缺陷

**原文标题**: Intel confirms Hyper-Threading flaw in several CPUs

**原文链接**: [https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m)

摘要：英特尔在2026年11月的规格更新中正式确认，一款超线程（Hyper-Threading）缺陷影响多代酷睿处理器，包括Alder Lake（ADL095）、Raptor Lake及Refresh（RPL081）、Meteor Lake（MTL085）以及部分Core Ultra 200U（ARL080）。该缺陷会在特定微架构条件下，当执行长延迟指令时，导致同一物理核心上的一个逻辑线程延迟另一线程的指令执行。英特尔将该问题标记为“无修复”（No Fix），不打算推出硬件修订版，但指出主板和笔记本厂商可能通过BIOS或固件更新缓解。英特尔未披露触发问题的具体指令、发生频率及实际性能影响，仅表示系统软件“可能表现异常”。该问题仅在启用超线程时出现，关闭超线程虽未被列为官方解决方案，但被部分评论者视为可能的缓解手段。此缺陷与此前Raptor Lake的RPL063电压问题无关。英特尔已在Arrow Lake、Lunar Lake中放弃超线程，计划2028年以Coral Rapids Xeon重新引入SMT。业界关注后续BIOS缓解进展及实际影响评估。

---

## 27. 破坏者将书籍页面改为链接农场，古腾堡计划被迫离线

**原文标题**: Project Gutenberg stuck offline after vandal turns book pages into link farm

**原文链接**: [https://www.theregister.com/security/2026/12/04/project-gutenberg-stuck-offline-after-vandal-turns-book-pages-into-smut-link-farm/5314326](https://www.theregister.com/security/2026/12/04/project-gutenberg-stuck-offline-after-vandal-turns-book-pages-into-smut-link-farm/5314326)

摘要：该页面正文并未成功加载，实际只显示"Are we human?"（你是否是人类？）的人机验证提示，因此无法获得事件的具体细节。仅从标题可推断：一名破坏者篡改了古腾堡计划（Project Gutenberg）中的电子书页面，把书籍内容替换或改造成堆砌外部链接的"链接农场"，即通过大量植入指向他人网站的链接来操纵搜索引擎排名。此类滥用行为导致相关页面乃至整个网站被迫下线，以便排查漏洞、清理被篡改内容并恢复服务，公益免费电子书库因此暂时中断。如需了解事件经过、影响范围与修复进展，建议直接访问原站点或查阅可靠的后续报道。

---

## 28. 亚历山大大帝之墓位于亚历山大港沙拉拉特花园的证据

**原文标题**: Evidence for the Tomb of Alexander the Great at Alexandria's Shallalat Gardens

**原文链接**: [https://www.academia.edu/182065274/The_Sema_of_Alexandria_Archaeological_Architectural_and_Topographical_Evidence_for_the_Monumental_Mausoleum_at_the_Shallalat_Gardens](https://www.academia.edu/182065274/The_Sema_of_Alexandria_Archaeological_Architectural_and_Topographical_Evidence_for_the_Monumental_Mausoleum_at_the_Shallalat_Gardens)

无法访问该文章链接。

---

## 29. Lisp机不会止步于历史的括号之中

**原文标题**: Lisp machines refuse to stay consigned to the parentheses of history

**原文链接**: [https://www.theregister.com/os-platforms/2026/12/06/lisp-machines-refuse-to-stay-consigned-to-the-parentheses-of-history/5314377](https://www.theregister.com/os-platforms/2026/12/06/lisp-machines-refuse-to-stay-consigned-to-the-parentheses-of-history/5314377)

摘要：该文标题表明，作者认为曾在上世纪七八十年代风行的Lisp机并未被彻底封存进历史，其思想与技术遗产仍在延续（如Emacs、Clojure、各类Lisp实现等），拒绝被简单地划为过时的历史陈迹。不过，所给正文内容仅有一句反问“Are we human?”，未提供可据以概括的论证、论据或关键事实，因此无法进一步提炼文章的具体要点；如需准确摘要，请补充完整正文。

---

## 30. OpenSSH 新增对组合密钥 ML-DSA 87 / ECDSA p384 的支持

**原文标题**: OpenSSH adds support for composite ML-DSA 87 / ECDSA p384

**原文链接**: [https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94)

摘要：本次 OpenSSH 代码改动引入新的混合（复合）密钥类型 MLDSA87-P384，将后量子算法 ML-DSA 87 与椭圆曲线 ECDSA P-384 组合使用。改动包括：Makefile.in 增加新模块 ssh-mldsa-ecdsa.o；libcrux-mlkem-mldsa.c 中移除 `#if 0` 屏蔽，正式启用 ML-DSA 87 的密钥对生成、签名与验证函数；pathnames.h 新增主机密钥文件路径 ssh_host_mldsa87_p384_key 和客户端默认身份文件 ~/.ssh/id_mldsa87_p384；readconf.c 与 servconf.c 在默认配置中自动加载该身份文件和主机密钥；ssh-add.c 在 WITH_OPENSSL 条件下将该文件加入默认加载列表；ssh-keygen.c 支持 -t mldsa87-p384 生成主机密钥并更新用法说明；ssh-keyscan.c 新增 KT_MLDSA87_P384 标志，可扫描该类型密钥及证书，并相应扩展 KT_MAX 与默认密钥类型集合；authfd.c、authfile.c 同步识别新类型及其证书形式。多数受 OpenSSL 编译开关控制。

---

