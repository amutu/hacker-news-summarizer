# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-11-30.md)

*最后自动更新时间: 2026-11-30 04:57:30*
## 1. 为何无法以1欧元的价格提供邮箱服务

**原文标题**: Why I can't sell you a €1 email inbox

**原文链接**: [https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)

无法访问该文章链接

---

## 2. 木马化视觉语言模型：基于权重空间编程的一次性后门植入

**原文标题**: TrojanMaxxing: One-shotting VLM backdoors with weight-space programming

**原文链接**: [https://arxiv.org/abs/2611.27425](https://arxiv.org/abs/2611.27425)

近期研究表明，大语言模型能够直接对其它神经网络的权重进行推理与编辑，无需梯度优化。这一能力被称为"权重空间编程"（WSP），已在数学推理、医学问答等任务中验证有效。本文提出TrojanMaxxing方法，将视觉语言模型（VLM）的后门植入问题重构为WSP任务。研究利用Claude Opus 5.5和Mythos 5.2智能体，无需任何训练或优化流程，仅通过检查模型权重、实施定向编辑并协同设计不可感知的视觉触发器，即可一次完成后门植入。实验在多个基准数据集上评估了后门模型表现：内容审核任务攻击成功率达93%–100%，OCR任务达78%–100%，且正常准确率未受影响。该研究最重要的启示在于：仅通过向智能体发出自然语言指令即可实现无训练后门注入，凸显了此类攻击的极低技术门槛与广泛安全风险。

---

## 3. 想让故障切换可靠，就频繁使用它

**原文标题**: If you want failover to work well, use it often

**原文链接**: [https://bencane.com/posts/2026-11-25-failover-often/](https://bencane.com/posts/2026-11-25-failover-often/)

本文指出，故障切换与备份同理，不经常演练便可能在关键时刻失效。热备环境看似就绪，但长期空闲会导致数据库连接过期、防火墙规则变更、凭证失效等隐患，而常规健康检查往往无法覆盖全部依赖。活跃-活跃架构虽能缓解此问题，但切换后剩余环境能否承受全部流量仍是未知数，多环境降级场景下风险尤甚。文章建议将故障切换融入日常运维：每次发布时利用切换机制迁移流量、验证变更再切回，既完成切换演练，也推动团队逐步实现自动化。频繁切换还能倒逼团队审视数据一致性、在途流量处理及切换时长等架构问题，从而在常态中持续加固平台。需注意，计划内流量迁移与突发故障本质不同，自动故障检测与恢复机制仍需独立测试。核心观点在于：在可控环境下暴露切换缺陷远胜于紧急时刻才发现——那时已无回退余地。

---

## 4. 近20亿条凭据因数据库公开暴露而泄露

**原文标题**: Nearly 2B credentials exposed in a publicly accessible database

**原文链接**: [https://www.expressvpn.com/research/2billion-credentials-exposed](https://www.expressvpn.com/research/2billion-credentials-exposed)

安全研究员Jeremiah Fowler发现一个未加密、无密码保护的公开数据库，含约20亿条凭据记录，涵盖邮箱、登录名、密码、会话令牌、Cookie、设备信息等，规模远超此前任何已知泄露事件。数据库包含8471个文件夹，部分按国家分类，还涉及数千个Tor暗网地址。数据可能源自地下黑市、数据聚合商或合法安全研究用途，但具体归属不明。研究员发现后已通知托管方，数日后公开访问被限制。文章指出，信息窃取类恶意软件一次感染即可暴露用户数十个账户，结合会话令牌与Cookie可绕过密码直接登录，风险远超单一密码泄露。防护建议包括：保持系统与浏览器更新、使用密码管理器和多因素认证、避免安装未知扩展、发现异常立即断网扫描并恢复出厂设置。需注意，20亿条记录不等于20亿受害者，数据中可能包含大量重复、过期或已泄露的凭据。

---

## 5. Google Antigravity 自定义Agent每Token消耗4倍Gemini配额

**原文标题**: Google Antigravity ACP using "custom-agent" consumes 4x quota per token

**原文链接**: [https://github.com/google-antigravity/antigravity-cli/issues/1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)

摘要：用户报告Antigravity CLI 1.5.17版本中，通过`--agent`参数调用自定义Agent时，每Token消耗的Gemini周/5小时配额为1.5.16版本的精确4倍，而默认Agent计费不变。复现条件极简：仅用无工具、单行提示的自定义Agent即可触发。维护者回复称这是"有意设计"——自定义Agent请求按更高费率计费，并建议用户改用规则文件（AGENTS.md）替代自定义Agent。该回复获得455个负面反应，社区强烈批评此举缺乏文档说明和提前通知，多位用户表示将取消订阅，有人呼吁法律介入。值得注意的是，企业版（Enterprise Plus）用户经测试未发现4倍差异，六次交替运行中自定义与默认Agent计费一致，推测该政策仅针对消费级计划。issue已被标记为"已完成"关闭，但用户持续呼吁在CLI中添加配额差异免责声明。

---

## 6. 家居灰尘中的微塑料

**原文标题**: Microplastics in household dust

**原文链接**: [https://idw-online.de/en/news881452](https://idw-online.de/en/news881452)

摘要：荷兰与德国研究团队合作，对乌得勒支105个家庭的208份灰尘样本进行系统分析，发现家庭灰尘中普遍存在微塑料和纳米塑料颗粒。研究采用被动式灰尘收集（培养皿放置四周）与裂解-气相色谱-质谱联用技术相结合，属首次大规模运用该方法的研究。结果显示，聚对苯二甲酸乙二醇酯（PET）最为普遍，在99.5%的样本中被检出，占总塑料质量的80%；聚苯乙烯见于98.5%的样本。平均每平方米每天沉降35微克微塑料，部分家庭年累积量高达200克。微塑料主要源自室内纺织品、窗帘、家具和包装材料，与室外轮胎磨损等因素无显著关联。多人口家庭浓度更高，秋冬高于夏季，有窗帘的家庭含量偏高。意外发现频繁吸尘反而使聚碳酸酯浓度升高，可能因搅动颗粒或吸尘器自身磨损所致。研究人员建议减少合成纤维和地毯使用、加强室内空气过滤。下一步将分析参与者血液样本，确认微塑料是否已进入人体。该研究为欧盟AURORA项目的一部分，发表于《危险物质进展》期刊。

---

## 7. 被低估的感恩理由（六）

**原文标题**: Underrated reasons to be thankful VI

**原文链接**: [https://dynomight.net/thanks-6/](https://dynomight.net/thanks-6/)

本文是系列感恩清单的第六篇，作者以幽默冷静的笔调列举诸多常被忽视却值得感恩之事。涵盖：日常人身安全（在人群中几乎不会遭遇暴力侵害）；生理与医学奇迹（泪液经鼻泪管排入咽喉、睾丸切除后另一侧通过LH代偿维持睾酮、创伤存活率从66%升至90%）；基本需求层次（空气、安全、水、食物等，多数读者前几项已得到满足）；工程成就（高压交流输电体系、公共图书馆以每人50美元成本运营）；地球系统负反馈（微生物分解有机物、闪电与氧气浓度的长期平衡）；快乐适应的正面作用（戒除加工食品后味觉可恢复）；人性中的光明面（人们往往确实如他们所言那样思考，冷战时期多数人仍选择生育）。此外还涉及人类在动物体型分类中的独特性、CO₂浓度上升对认知影响有限、地球曲率使单一核爆无法毁灭比西班牙更大的区域、音乐之不可思议等。全文兼具科学严谨与轻松诙谐，以"人不同于车，越用越灵活"收束。

---

## 8. 美国经济运行机制——交互式全景指南

**原文标题**: How the US Economy Works – an interactive map

**原文链接**: [https://economy.fogpier.com/](https://economy.fogpier.com/)

本文是一份截至2026年11月的美经济运行全景指南，涵盖核心数据、货币流通机制、学习路径与参考资料。数据层面：联邦基金利率维持3.75%–4.00%，核心通胀2.6%，失业率4.1%，GDP年化增长4.3%；联邦总债务40.6万亿美元，年度赤字1.99万亿；外国持有美债9.24万亿（日本居首）；美元占全球外汇交易89%、占各国央行储备56.7%；M2货币供应达23.53万亿美元。结构上，以"货币地图"为核心，通过互动图示展示各主体间资金流向及与全球经济的连接，并附七段动画演示真实交易全流程。学习路径分四条主线：经济学入门（价格、货币、银行、美联储）、新闻解读（通胀、就业、财政）、全球货币（美债、外汇、美元霸权）、市场与个人理财（债券、股票、衍生品、金融危机），共21章，每章含实例、互动工具、迷思纠正、要点总结及小测验。参考资料包括300余条术语表、经济史时间线（从古吕底亚金币至2026年日元干预）及文献索引。

---

## 9. 博兰DOS编译器：从自身二进制文件逆向重建

**原文标题**: Borland's DOS compilers, rebuilt from their own binaries

**原文链接**: [https://github.com/abedegno/borland-reborn](https://github.com/abedegno/borland-reborn)

摘要：borland-reborn 是一个开源项目，旨在从博兰（Borland）DOS 编译器已发布的可执行文件中逆向恢复其源代码。恢复后的 C 与汇编代码须用原始博兰工具链逐字节重建每个可执行文件，随后进行可读性改造——赋予真实名称、命名字段并添加注释。目前已完成 Borland C++ 2.0（1991 年版）的重建，涵盖 BCC.EXE、CPP、TLINK、TASM 等 22 个可执行文件及运行库模块，共 298 个源文件全部通过字节级校验。用户需自行从 WinWorld 下载原始程序，借助 Python 脚本与 DOSBox 完成构建与验证。项目另提供"modding"构建方式，允许函数增减与新增源文件，经 1836 组编译测试验证，代码覆盖率约 83%。脚本与文档采用 MIT 许可，恢复的源代码仅供研究与保存，不主张任何权利。

---

## 10. 四起联邦案件追踪9.74亿美元英伟达芯片及服务器走私至中国

**原文标题**: Four federal cases trace $974M in Nvidia chips and servers to China

**原文链接**: [https://ailately.com/articles/chip-smuggling-route-to-china](https://ailately.com/articles/chip-smuggling-route-to-china)

2025年11月至2026年10月，美国司法部连续公布四起联邦案件，揭露英伟达受限芯片经东南亚转运至中国的走私网络，涉案总额约9.74亿美元，共起诉11人，其中2人已认罪。四案手法高度一致：壳公司以虚假名称购入芯片，伪造文件隐藏真实买家，经马来西亚或泰国港口转运至中国。具体包括：坦帕"房产公司"走私400块A100芯片（389万美元）、休斯顿Hao Global公司出口超7000块H100/H200芯片（1.6亿美元）、Supermicro三名高管向东南亚转售商出售25亿美元服务器其中5.1亿美元流向中国、Earthmade公司从洛杉矶经吉隆坡转运3亿美元服务器。违反《出口管制改革法》最高可判20年监禁。值得关注的是，联邦2025年出口管制执法预算仅1.22亿美元，与单案25亿美元的规模严重失衡，专家指政府正在这场"军备竞赛"中落后。与此同时，特朗普政府于2025年12月宣布拟放宽英伟达H200芯片对华出口，但司法部强调仍须追诉违法存量。英伟达与Supermicro均声明与相关行为无关。英伟达CEO黄仁勋定于2026年12月出席参议院听证，此前已有报道称受限Blackwell硬件现身上海数据中心，司法部正就此展开调查。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 2 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 3 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 4 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 5 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 6 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 7 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 8 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 9 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 10 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 11 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 12 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 13 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 14 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 15 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 16 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 17 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 18 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 19 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 20 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 21 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 22 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 23 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 24 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 25 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 26 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 27 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 28 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 29 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 30 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 31 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 32 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 33 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 34 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 35 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 36 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 37 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 38 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 39 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 40 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 41 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 42 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 43 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 44 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 45 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 46 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 47 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 48 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 49 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 50 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 51 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 52 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 53 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 54 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 55 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 56 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 57 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 58 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 59 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 60 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 61 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 62 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 63 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 64 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 65 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 66 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 67 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 68 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 69 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 70 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 71 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 72 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 73 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 74 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 75 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 76 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 77 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 78 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 79 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 80 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 81 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 82 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 83 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 84 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 85 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 86 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 87 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 88 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 89 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 90 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 91 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 92 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 93 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 94 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 95 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 96 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 97 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 98 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 99 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 100 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 101 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 102 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 103 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 104 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 105 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 106 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 107 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 108 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 109 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 110 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 111 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 112 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 113 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 114 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 115 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 116 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 117 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 118 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 119 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 120 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 121 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 122 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 123 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 124 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 125 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 126 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 127 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 128 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 129 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 130 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 131 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 132 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 133 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 134 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 135 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 136 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 137 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 138 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 139 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 140 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 141 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 142 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 143 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 144 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 145 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 146 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 147 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 148 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 149 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 150 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 151 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 152 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 153 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 154 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 155 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 156 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 157 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 158 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 159 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 160 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 161 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 162 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 163 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 164 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 165 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 166 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 167 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 168 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 169 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 170 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 171 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 172 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 173 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 174 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 175 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 176 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 177 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 178 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 179 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 180 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 181 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 182 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 183 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 184 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 185 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 186 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 187 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 188 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 189 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 190 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 191 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 192 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 193 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 194 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 195 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 196 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 197 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 198 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 199 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 200 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 201 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 202 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 203 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 204 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 205 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 206 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 207 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 208 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 209 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 210 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 211 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 212 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 213 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 214 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 215 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 216 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 217 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 218 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 219 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 220 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 221 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 222 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 223 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 224 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 225 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 226 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 227 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 228 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 229 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 230 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 231 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 232 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 233 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 234 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 235 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 236 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 237 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 238 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 239 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 240 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 241 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 242 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 243 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 244 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 245 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 246 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 247 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 248 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 249 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 250 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 251 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 252 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 253 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 254 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 255 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 256 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 257 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 258 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 259 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 260 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 261 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 262 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 263 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 264 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 265 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 266 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 267 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 268 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 269 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 270 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 271 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 272 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 273 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 274 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 275 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 276 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 277 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 278 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 279 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 280 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 281 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 282 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 283 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 284 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 285 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 286 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 287 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 288 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 289 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 290 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 291 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 292 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 293 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 294 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 295 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 296 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 297 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 298 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 299 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 300 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 301 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 302 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 303 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 304 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 305 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 306 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 307 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 308 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 309 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 310 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 311 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 312 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 313 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 314 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 315 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 316 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 317 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 318 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 319 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 320 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 321 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 322 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 323 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 324 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 325 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 326 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 327 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 328 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 329 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 330 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 331 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 332 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 333 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 334 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 335 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 336 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 337 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 338 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 339 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 340 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 341 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 342 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 343 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 344 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 345 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 346 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 347 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 348 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 349 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 350 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 351 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 352 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 353 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 354 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 355 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 356 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 357 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 358 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 359 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 360 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 361 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 362 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 363 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 364 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 365 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 366 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 367 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 368 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 369 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 370 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 371 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 372 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 373 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 374 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 375 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 376 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 377 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 378 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 379 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 380 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 381 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 382 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 383 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 384 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 385 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 386 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 387 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 388 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 389 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 390 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 391 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 392 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 393 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 394 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 395 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 396 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 397 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 398 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 399 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 400 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 401 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 402 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 403 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 404 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 405 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 406 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 407 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 408 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 409 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 410 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 411 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 412 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 413 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 414 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 415 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 416 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 417 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 418 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 419 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 420 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 421 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 422 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 423 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 424 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 425 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 426 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 427 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 428 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 429 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 430 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 431 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 432 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 433 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 434 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 435 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 436 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 437 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 438 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 439 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 440 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 441 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 442 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 443 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 444 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 445 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 446 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 447 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 448 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 449 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 450 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 451 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 452 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 453 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 454 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 455 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 456 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 457 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 458 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 459 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 460 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 461 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 462 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 463 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 464 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 465 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 466 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 467 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 468 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 469 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 470 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 471 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 472 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 473 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 474 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 475 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 476 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 477 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 478 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 479 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 480 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 481 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 482 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 483 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 484 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 485 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 486 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 487 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 488 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 489 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 490 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 491 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 492 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 493 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 494 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 495 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 496 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 497 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 498 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 499 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 500 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 501 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 502 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 503 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 504 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 505 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 506 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 507 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 508 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 509 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 510 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 511 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 512 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 513 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 514 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 515 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 516 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 517 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 518 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 519 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 520 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 521 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 522 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 523 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 524 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 525 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 526 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 527 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 528 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 529 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 530 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 531 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 532 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 533 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 534 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 535 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 536 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 537 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 538 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 539 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 540 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 541 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 542 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 543 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 544 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 545 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 546 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 547 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 548 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 549 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 550 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 551 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 552 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 553 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 554 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 555 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 556 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 557 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 558 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 559 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 560 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 561 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 562 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 563 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 564 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 565 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 566 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 567 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 568 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 569 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 570 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 571 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 572 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 573 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 574 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 575 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 576 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 577 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 578 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 579 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 580 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 581 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 582 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 583 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 584 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 585 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 586 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 587 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 588 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 589 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 590 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 591 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 592 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 593 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 594 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 595 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 596 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 597 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 598 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 599 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 600 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 601 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 602 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 603 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 604 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 605 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 606 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 607 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 608 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 609 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 610 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 611 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 612 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 613 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 614 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 615 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 616 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
