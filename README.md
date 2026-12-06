# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-07.md)

*最后自动更新时间: 2026-12-07 06:45:05*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 2 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 3 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 4 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 5 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 6 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 7 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 8 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 9 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 10 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 11 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 12 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 13 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 14 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 15 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 16 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 17 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 18 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 19 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 20 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 21 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 22 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 23 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 24 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 25 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 26 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 27 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 28 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 29 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 30 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 31 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 32 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 33 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 34 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 35 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 36 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 37 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 38 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 39 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 40 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 41 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 42 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 43 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 44 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 45 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 46 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 47 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 48 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 49 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 50 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 51 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 52 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 53 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 54 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 55 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 56 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 57 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 58 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 59 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 60 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 61 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 62 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 63 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 64 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 65 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 66 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 67 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 68 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 69 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 70 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 71 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 72 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 73 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 74 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 75 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 76 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 77 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 78 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 79 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 80 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 81 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 82 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 83 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 84 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 85 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 86 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 87 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 88 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 89 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 90 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 91 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 92 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 93 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 94 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 95 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 96 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 97 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 98 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 99 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 100 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 101 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 102 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 103 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 104 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 105 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 106 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 107 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 108 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 109 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 110 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 111 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 112 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 113 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 114 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 115 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 116 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 117 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 118 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 119 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 120 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 121 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 122 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 123 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 124 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 125 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 126 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 127 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 128 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 129 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 130 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 131 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 132 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 133 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 134 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 135 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 136 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 137 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 138 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 139 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 140 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 141 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 142 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 143 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 144 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 145 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 146 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 147 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 148 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 149 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 150 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 151 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 152 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 153 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 154 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 155 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 156 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 157 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 158 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 159 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 160 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 161 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 162 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 163 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 164 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 165 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 166 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 167 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 168 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 169 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 170 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 171 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 172 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 173 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 174 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 175 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 176 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 177 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 178 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 179 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 180 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 181 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 182 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 183 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 184 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 185 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 186 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 187 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 188 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 189 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 190 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 191 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 192 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 193 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 194 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 195 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 196 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 197 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 198 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 199 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 200 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 201 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 202 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 203 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 204 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 205 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 206 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 207 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 208 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 209 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 210 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 211 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 212 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 213 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 214 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 215 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 216 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 217 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 218 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 219 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 220 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 221 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 222 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 223 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 224 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 225 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 226 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 227 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 228 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 229 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 230 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 231 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 232 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 233 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 234 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 235 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 236 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 237 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 238 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 239 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 240 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 241 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 242 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 243 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 244 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 245 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 246 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 247 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 248 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 249 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 250 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 251 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 252 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 253 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 254 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 255 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 256 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 257 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 258 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 259 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 260 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 261 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 262 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 263 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 264 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 265 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 266 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 267 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 268 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 269 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 270 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 271 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 272 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 273 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 274 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 275 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 276 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 277 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 278 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 279 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 280 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 281 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 282 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 283 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 284 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 285 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 286 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 287 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 288 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 289 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 290 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 291 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 292 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 293 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 294 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 295 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 296 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 297 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 298 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 299 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 300 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 301 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 302 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 303 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 304 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 305 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 306 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 307 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 308 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 309 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 310 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 311 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 312 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 313 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 314 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 315 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 316 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 317 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 318 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 319 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 320 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 321 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 322 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 323 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 324 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 325 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 326 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 327 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 328 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 329 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 330 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 331 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 332 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 333 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 334 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 335 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 336 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 337 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 338 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 339 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 340 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 341 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 342 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 343 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 344 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 345 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 346 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 347 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 348 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 349 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 350 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 351 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 352 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 353 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 354 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 355 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 356 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 357 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 358 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 359 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 360 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 361 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 362 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 363 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 364 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 365 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 366 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 367 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 368 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 369 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 370 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 371 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 372 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 373 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 374 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 375 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 376 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 377 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 378 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 379 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 380 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 381 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 382 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 383 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 384 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 385 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 386 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 387 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 388 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 389 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 390 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 391 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 392 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 393 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 394 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 395 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 396 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 397 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 398 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 399 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 400 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 401 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 402 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 403 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 404 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 405 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 406 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 407 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 408 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 409 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 410 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 411 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 412 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 413 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 414 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 415 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 416 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 417 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 418 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 419 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 420 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 421 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 422 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 423 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 424 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 425 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 426 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 427 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 428 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 429 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 430 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 431 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 432 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 433 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 434 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 435 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 436 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 437 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 438 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 439 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 440 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 441 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 442 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 443 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 444 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 445 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 446 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 447 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 448 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 449 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 450 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 451 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 452 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 453 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 454 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 455 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 456 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 457 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 458 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 459 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 460 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 461 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 462 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 463 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 464 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 465 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 466 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 467 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 468 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 469 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 470 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 471 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 472 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 473 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 474 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 475 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 476 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 477 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 478 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 479 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 480 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 481 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 482 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 483 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 484 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 485 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 486 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 487 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 488 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 489 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 490 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 491 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 492 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 493 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 494 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 495 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 496 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 497 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 498 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 499 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 500 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 501 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 502 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 503 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 504 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 505 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 506 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 507 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 508 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 509 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 510 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 511 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 512 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 513 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 514 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 515 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 516 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 517 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 518 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 519 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 520 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 521 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 522 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 523 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 524 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 525 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 526 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 527 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 528 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 529 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 530 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 531 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 532 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 533 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 534 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 535 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 536 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 537 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 538 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 539 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 540 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 541 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 542 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 543 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 544 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 545 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 546 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 547 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 548 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 549 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 550 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 551 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 552 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 553 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 554 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 555 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 556 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 557 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 558 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 559 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 560 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 561 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 562 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 563 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 564 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 565 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 566 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 567 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 568 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 569 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 570 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 571 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 572 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 573 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 574 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 575 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 576 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 577 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 578 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 579 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 580 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 581 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 582 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 583 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 584 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 585 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 586 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 587 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 588 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 589 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 590 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 591 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 592 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 593 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 594 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 595 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 596 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 597 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 598 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 599 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 600 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 601 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 602 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 603 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 604 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 605 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 606 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 607 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 608 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 609 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 610 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 611 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 612 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 613 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 614 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 615 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 616 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 617 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 618 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 619 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 620 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 621 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 622 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 623 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
