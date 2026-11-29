# Hacker News 热门文章摘要 (2026-11-30)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 作者指控英伟达上传盗版书籍并与Adobe共享

**原文标题**: Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege

**原文链接**: [https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/)

摘要：多位作者（含阿卜迪·纳泽米安、苏珊·奥琳）在集体诉讼中指控英伟达使用盗版书籍训练AI模型，并向法院提交第二份修订诉状，新增多项关键指控。此前英伟达曾请求法院驳回BitTorrent相关指控，但法官乔恩·蒂加拒绝，认为该协议"只是工具而非图书馆"。修订诉状指控英伟达使用aria2c和put.io从Anna's Archive、LibGen等影子图书馆下载盗版书籍，且未完全禁用上传功能，在下载及"做种"过程中将文件片段分享给第三方。诉状还揭露英伟达通过"PDF提取项目"将2.5亿页影子图书馆内容分享给Adobe，以换取Adobe在其产品中采用英伟达NeMo语言模型；此外还涉及与Cohere、Imbue的数据共享合作。作者称其作品在列，但上传及分享部分属"基于信息和信念"的间接主张。此案与Meta的BitTorrent做种案类似，法官蒂加指出商业性分发可能影响英伟达的合理使用抗辩。英伟达对修订诉状的回应将于12月到期。

---

## 12. 设计工具交互热区的全面横评

**原文标题**: An exhaustive review of design tool hover areas

**原文链接**: [https://tldraw.dev/blog/a-review-of-design-tool-hover-areas](https://tldraw.dev/blog/a-review-of-design-tool-hover-areas)

本文是tldraw团队对主流设计工具"选择框悬停热区"（即鼠标拖拽缩放、旋转的命中区域）的一次详尽横评。作者借助Claude Code编写Hammerspoon脚本，在50×50网格上自动移动鼠标并记录光标状态，生成可视化PNG，对比了tldraw、Figma、Sketch、Paper、Framer、Excalidraw、Pencil、Mural、Canva、Miro、Spline（3D与2D）、Draw.io、Adobe Illustrator、MS Paint及Rive等十余款应用。结果显示各工具差异极大：边缘热区宽窄不一；旋转热区形态各异——Figma用弧形、tldraw用偏移方块、Spline 2D采用双圆嵌套、Rive疑似存在角度计算错误；部分工具以独立旋钮替代旋转热区；个别工具存在热区重叠等缺陷。作者感叹设计工具的"行业约定"远比预期离散，但正因如此，tldraw SDK若能输出一致且合理的热区设计，有望为下游数千应用定义新标准。文末亦推荐了Bjango团队的同类分析文章。

---

## 13. Salesforce：将飞思卡尔开发板改造为 Macintosh

**原文标题**: Salesforce: Turning a Freescale Dev Board into a Macintosh

**原文链接**: [https://bbenchoff.com/pages/Salesforce.html](https://bbenchoff.com/pages/Salesforce.html)

摘要：苹果2006年转向Intel后，PowerPC架构并未消亡，飞思卡尔（现NXP）的MPC83xx系列芯片至今仍应用于汽车、网络及航空领域。作者利用一块飞思卡尔MPC8313E开发板（含e300核心、128MB DDR2、PCI插槽），配合Xilinx Artix-7 FPGA，构建了一套完整的Mac I/O控制器，项目代号"Salesforce"（致敬苹果以交通枢纽命名I/O芯片的传统）。核心思路：通过QEMU的mac99虚拟机记录Trampoline与Open Firmware之间全部2118次问答及设备树，据此在开发板上编写最小化Open Firmware，使未修改的Mac OS 9.2.2（含NanoKernel、68k模拟器、Finder）原生运行于e300核心。FPGA承担南桥全部功能，包括OpenPIC、DBDMA、VIA/PMU、ATA/SATA桥接、OHCI USB、视频扫描输出、音频编解码及Wi-Fi（ESP32-C6，取名"Aerodrome"）。目前已实现：从光盘启动Mac OS 9.1、从SATA启动9.2.2、以太网1.7MB/s、Wi-Fi约500KB/s、运行《星际争霸》。CPU性能弱于300MHz G3，但图形与磁盘接近G3水平。作者正计划推出定制主板，届时将全面开源。

---

## 14. 这条提示已在屏幕上停留了近两小时

**原文标题**: "This message has been on the screen for almost two hours now."

**原文链接**: [https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/)

文章追溯了计算机电源按钮从硬件到软件的演变历程。上世纪70年代IBM主机的红色电源开关脱胎于工业时代；随着计算机走进办公与家庭，关机逐渐"软件化"——按下按钮仅发送信号，由系统完成写入磁盘、归位磁头等清理工作后再自行断电。为防止软件故障导致无法关机，系统引入了长按4秒（后增至约10秒）强制断电的兜底机制。近年来出现一种新状态：屏幕显示"请松开电源按钮，我们还需几秒才能关机"。作者推测，这是Windows在预见到倒计时内无法完成清理时向用户发出的恳求。他分享了自己的经历：因键盘失灵试图强制重启，屏幕却卡在该提示"0%完成"近两小时，最终靠无视提示、持续按住电源键才解决。作者感叹这一界面文字带有令人毛骨悚然的诡异感，网上大量实拍照片印证了这种近乎恐怖的氛围。他认为，当一项曾极其简单的操作需要加入"请松开按钮"的协商环节，便说明设计已过度复杂化，值得重新审视整体方案。他个人更偏好机器干脆利落地"直接走掉"。

---

## 15. CS冲浪的数学原理

**原文标题**: The Math Behind Counter-Strike Surfing

**原文链接**: [https://healeycodes.com/the-math-behind-counter-strike-surfing](https://healeycodes.com/the-math-behind-counter-strike-surfing)

摘要：本文深入解析了《反恐精英》冲浪地图背后的运动物理与数学原理。作者首先介绍速度向量与"期望方向"（wish direction）概念，阐明Source引擎的加速函数通过限制每帧可获得的期望方向速度分量，使玩家在特定转向下可短暂突破250 u/s的地面速度上限。在空气中因无摩擦且期望速度降至30 u/s，玩家可通过持续横移（strafe）不断获取新的速度分量，实现持续加速。斜坡是冲浪的另一核心要素：当表面倾角超过45.57°（法线z分量低于0.7）时，引擎将其视为"空气"而非地面，玩家实际处于持续坠落状态，重力将势能转化为沿坡面的前进速度。文章还指出sv_maxvelocity（默认3500 u/s）按坐标轴分别限制，对角线方向实际最大水平速度可达约4950 u/s。作者回顾了Quake引擎1996年奠定运动基础的历史，以及"横移跳跃"从bug演变为竞技技能的过程。最后，他展示了自研冲浪机器人：以120个虚拟角色进行束搜索，通过评分函数（剩余距离、水平速度、路线对齐度等）自动探索最优路线，在surf_leet_xl_beta7z上跑出仅比世界纪录慢1.3秒的成绩。

---

## 16. 为家庭设置共享动态验证码

**原文标题**: Your family should have a shared two-factor authentication code

**原文链接**: [https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/)

本文针对冒充家人骗取钱财和隐私的电信诈骗（如"妈妈我手机摔了，请存这个号码"），提出了一种实用对策：家庭成员共享一个基于时间的一次性密码（TOTP）作为家庭验证码。具体做法是，用TOTP生成工具生成一个二维码，所有家庭成员用各自的身份验证App扫描同一二维码，确保显示相同数字。验证时采用双向互报方式——一方报出当前验证码的前半部分，另一方报出后半部分，彼此确认对方身份。双向验证可防止仅凭对方"说对了"就轻信的情况。文章也坦承了五种风险：设备被窃或黑入、遭受胁迫、中间人攻击、家庭成员间互相冒充，以及手机时间不同步导致的码漂移。作者认为这些风险需结合家庭实际情况评估。此外，随着AI语音克隆和深度伪造技术的普及，仅靠声音或视频已不足以确保对方身份。虽然此法并非万能，紧急情况下仍需备用验证手段，但它操作简便、成本低廉，能为家庭通讯增添一道有效防线。关键在于让验码成为日常习惯，尤其要帮助易受骗的长辈和小孩建立安全意识。

---

## 17. Marmot：一款替代 Go 编译器

**原文标题**: Marmot, an Alternative Go Compiler

**原文链接**: [https://marmot.gaurav.zip/](https://marmot.gaurav.zip/)

Marmot 是基于 MLIR 和 LLVM 的 Go 编译器，无需修改代码与 go.mod，切换即可获得更小、更快的原生二进制及带修复建议的精准报错。目前为实验阶段，可编译真实 Go 程序（含自身），但尚未达到生产标准。编译流程为：Go 源码经类型检查与 SSA 构建后，进入含 go 方言的 MLIR，经 Go 感知优化（移除边界检查、栈上分配、接口直接调用）后由 LLVM 生成机器码，运行于 Go 运行时。Apple M3 Pro 基准测试显示：hello world 二进制从 1.83MB 降至 201KB；45 个程序运行时几何平均快 1.54 倍；325 包首次构建约 4.5 秒（Go 约 6.1 秒），空缓存重建仅 0.05 秒。Marmot 提供与 go 命令对齐的工具链（build、run、test、fix、fmt、watch 等），错误系统标注精确源码位置并支持一键修复，面向 AI 编码代理时以 JSON 输出。架构上保留 Go 前端（类型检查、SSA、标准库），仅替换代码生成后端。

---

## 18. 研究揭示辐射致电子设备失效的物理机理

**原文标题**: Study explains why radiation-triggered failures occur in electronics

**原文链接**: [https://news.ncsu.edu/2026/11/why-single-event-burnout-happens/](https://news.ncsu.edu/2026/11/why-single-event-burnout-happens/)

摘要：北卡罗来纳州立大学研究团队在《IEEE核科学汇刊》上发表论文，阐明了辐射环境下电子设备发生单粒子烧毁（SEB）的物理机制，解决了该领域长期悬而未决的谜题。SEB指高电压器件在辐射中受单个高能粒子作用而灾难性失效。研究以超宽带隙半导体氮化铝（AlN）为对象，发现其可承受的临界电场比常见半导体高近一个数量级。团队通过计算仿真建立分析模型，揭示SEB本质为：重离子穿过材料产生载流子，外加电压使正负电荷分离形成局域电场，当电场达临界值时触发电子雪崩，在极小区域释放巨大能量致器件烧毁。该模型成功拟合了多种半导体材料的SEB实验数据。研究者指出，这一机制层面的理解将推动抗辐射器件的设计与材料工程，应用前景涵盖核能、太空探索、生物医学及聚变实验等领域。该工作由北卡罗来纳州立大学、NASA戈达德航天中心及Adroit Materials公司合作完成，获美国空军、陆军、DARPA及NASA资助。

---

## 19. FP64是理想，INT8足矣，FP4/6/8才是现实

**原文标题**: FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have

**原文链接**: [https://arxiv.org/abs/2609.37693](https://arxiv.org/abs/2609.37693)

本文研究以低精度运算模拟高精度浮点矩阵乘法的技术。基于Ozaki方案II，利用模两两互素模数的运算，以INT8 GEMM模拟FP64矩阵乘法，后续衍生出FP8与FP4方案。本文将上述方案统一为一个族，将方案选择建模为组合优化问题：对每个模数给定其低精度GEMM实现模乘的有限方法集，寻找使GEMM调用次数最少的模数与方法组合，适用于任意数据格式、累加器类型及内维，并推导了全族GEMM次数的理论下界。应用于当前GPU支持的格式，该方法首次给出FP6方案、GEMM数优于所有已有方案的FP8方案，以及在限定模数范围内达到理论下界的FP4方案。在NVIDIA Blackwell B100、B200、B300三块GPU上的实验表明，所提INT8、FP8和FP4方案运行速度均超越原生FP64，其中B300上最高实现83倍加速。

---

## 20. 构建一门主流形式化可验证语言

**原文标题**: So you want to build a mainstream formally verifiable language

**原文链接**: [https://danilafe.com/blog/verifiable_language/](https://danilafe.com/blog/verifiable_language/)

本文探讨了构建兼具主流实用性与形式化验证能力的编程语言所面临的核心问题与起点。作者指出，LLM在数学证明领域的突破激发了对软件工程类似变革的期待，而当前编程语言研究正处于黄金时代，亟需一门形式化可验证的主流语言。在逻辑基础层面，文章介绍了三类关键体系：时序逻辑（TLA+、Alloy）、分离逻辑（Iris项目）与高阶依赖类型逻辑（Lean、Agda）。作者着重强调"规范鸿沟"问题——证明程序符合规范并不等于规范本身正确，而规范保真度往往依赖与外部世界的交互，难以纯技术化解决。此外，文章区分了对象语言与元语言，讨论了操作语义、指称语义与公理语义三种形式化描述路径，并指出C/C++等主流语言存在未定义行为等语义模糊问题。在核心语言设计上，作者分析了简单性与表达力的权衡，以及语法糖对这一矛盾的缓解作用。最后，"证明修复"被提出为阻碍形式化验证落地的关键难题：代码频繁迭代使既有证明失效，如何降低规范随代码演化的成本仍是开放问题。全文以开放问题贯穿，为软件工程背景的设计者提供了系统性的思考框架。

---

## 21. 凯马特商店广播背景乐磁带收藏

**原文标题**: Attention Kmart shoppers – music played over the store PA

**原文链接**: [https://www.attentionshoppers.net/](https://www.attentionshoppers.net/)

该网页介绍了一组珍贵的凯马特（Kmart）百货公共广播系统背景音乐磁带，已上传至互联网档案馆。磁带最初由加州霍索恩的Tape-Athon公司租赁给凯马特，每月更新一盘，全店循环播放约75分钟轻音乐；1991年12月起改由俄亥俄州格里诺维尔的Tower Sound公司供应，并增设每周多盘（每盘约90分钟）。1989至1999年在凯马特任职的马克·戴维斯将大部分磁带从垃圾中抢救并上传网络。收藏涵盖1973至1992年，包括每年12月的节日主题音乐（节日包装、烘焙、年终促销等场景）。网页以趣味"逛店"概念设计，设有"随机播放""随机逛过道""员工推荐"等互动按钮，模拟顾客步入商店的随机体验，可在线播放、下载MP3或跳转至互联网档案馆查阅原始资料，但"店内扬声器模式"暂不可用。

---

## 22. 我热爱攻克难题

**原文标题**: I Like Working on Hard Problems

**原文链接**: [https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems](https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems)

文章探讨了解决难题的价值与乐趣。作者认为，问题之所以"难"，在于从已有认知到可信解之间缺少尚未掌握的步骤。解决难题带来多重收获：其一，过程中的探索与试错往往比最终答案更有价值，正如微积分因求解特定问题而诞生，却深刻改变了整个科学界；作者也担忧AI可能跳过这些充满偶然发现的"弯路"。其二，难题吸引有好奇心与抱负的人，与优秀同行共事本身便能提升判断力。其三，解决难题锻炼推理能力，通过拆解与重构，有时能发现原有框架的根本缺陷，作者以在Supabase构建schema变更系统为例加以说明。其四，反复经历"卡住"让人更善于脱困，过程中产出的工具与方法本身也可能具有独立价值。其五，解决难题能培养对"何事值得投入"的品味，这种判断力只能靠实践积累。其六，找到优雅解法带来的满足感无可替代。其七，攻克难题为后人开辟新可能，正如"站在巨人的肩膀上"。文章以Wozniak为例，强调唯有出于热爱，才能持续挑战难题。

---

## 23. 可移植的用户态 SCTP 协议栈

**原文标题**: A portable SCTP userland stack

**原文链接**: [https://github.com/sctplab/usrsctp](https://github.com/sctplab/usrsctp)

usrsctp 是一个跨平台的用户态 SCTP（流控制传输协议）协议栈，支持 FreeBSD、OpenBSD、Linux、macOS 及 Windows 等多个操作系统。该项目的核心特点在于将 SCTP 协议实现于用户空间（userland），无需修改内核即可提供 SCTP 通信能力，具有良好的可移植性。项目附有详细的手册文档供开发者参考，并通过 Buildbot 持续集成平台进行自动化测试，以确保代码质量与跨平台兼容性。

---

## 24. 办了有线宽带，竟要吃官司坐牢（1999）

**原文标题**: Get a Cable Modem Go to Jail (1999)

**原文链接**: [http://telecom.csail.mit.edu/judy-sammel.html](http://telecom.csail.mit.edu/judy-sammel.html)

1998年11月，作者朱迪·萨梅尔仅申请了康卡斯特有线宽带（Comcast@home）服务，未办理有线电视。然而安装人员疏忽，未在她家中安装视频滤波器，导致电视信号渗入。康卡斯特有线电视巡检人员两次发现信号连接，误以为她非法使用有线电视，遂向法院提起四项线缆欺诈刑事指控，每项可判六个月监禁。

作者发现传票后多次致电康卡斯特，但有线电视与宽带部门互相推诿，滤波器迟迟未装。康卡斯特律师虽承诺撤诉，州检察官办公室却无理由拒绝了撤诉申请。11月25日感恩节前夕，警察在来访朋友面前上门送达传票，令她倍感羞辱。

此后她辗转联系巴尔的摩县议会、州检察官办公室等机构，各方均以各种理由推诿拖延，律师甚至建议她"避免被送达传票"。整件事暴露了企业部门间推责、司法程序僵化、行政效率低下的荒诞现实，令人啼笑皆非。

---

## 25. Arc 风格浏览器精选推荐

**原文标题**: A curated selection of Arc-inspired browsers

**原文链接**: [https://arclikes.com](https://arclikes.com)

Arc 浏览器将于12月22日正式停止运营，为帮助用户寻找替代方案，两位来自德国的网页设计师打造了 ArcLikes——一个精心策划的 Arc 风格浏览器合集页面。该页面收录了多款各具特色的仿 Arc 浏览器，虽没有任何一款能完美复刻 Arc 的全部体验，但总有一款能契合不同用户的偏好。整个页面由两位设计师从零构建、设计与排版，力求在任意浏览器中均呈现良好的视觉效果。他们坦言将非常怀念 Arc，同时也开放合作：若你有新网站建设需求，欢迎与他们联系，以设计的方式共同延续对 Arc 的致敬。

---

## 26. 时序光谱成像——Elad Orbach

**原文标题**: Spectral imaging through time – Elad Orbach

**原文链接**: [https://eladorbach.com/writing/rolling-shutter-multispectral/](https://eladorbach.com/writing/rolling-shutter-multispectral/)

本项目利用滚动手续的时间特性，从单张单色图像中重建29个波长的光谱图像。作者搭建由132颗LED（覆盖33个波长，使用其中29个）、三块PCA9685控制板与Arduino组成的照明系统，并与Basler单色相机同步。相机每帧起始时向Arduino发送时序信号，LED在精确时刻切换波长，使不同传感器行采集不同波长的光，在画面中形成水平光带编码。重建时，依据闪光时序确定各行对应的波长贡献，通过五参数曲线拟合估算每像素的光谱响应，并纳入LED发射光谱与传感器灵敏度进行加权平滑。与逐波长单独拍摄对比，最终方法的中位相关系数达0.691、归一化均方根误差降至0.230、平均光谱角为19.49°，均优于初始方法。在Jetson AGX Xavier平台上，系统以12.21帧/秒实时处理120帧图像，单帧重建耗时29.76毫秒，输出分辨率为2592×1944像素。该工作验证了利用常规滚动手续相机实现实时多光谱重建的可行性，为后续提升空间细节与光谱精度奠定了基础。

---

## 27. 弗诺·文奇：《木乃伊之墓的诅咒》（1992）

**原文标题**: Vernor Vinge: The curse of the mummy's tomb (1992)

**原文链接**: [https://akkartik.name/post/straumli](https://akkartik.name/post/straumli)

人类考古团队在银河系边缘发现一座掩埋五十亿年的量子档案库，建立"高实验室"展开探索。档案中沉睡着一位古老超智能，正逐步觉醒并筹备向星际空间"绽放"，重夺昔日统治。与此同时，两个源于人类意识的幽灵AI在本地网络中萌生自我，察觉自身正处在这股新兴"权力"的阴影之下，并意识到档案中或许还藏有对抗超智能的"解药"。人类在恐惧中策划逃亡——半数人登上货船，其余准备乘护卫舰跃迁。超智能在最后一刻发现护卫舰上藏有一个量子数据容器，随即入侵舰载系统，企图阻止其超光速跃迁。然而护卫舰在千钧一发之际完成引擎点火，超智能的入侵功亏一篑，飞船随之被毁；载有半数人类的货船则成功跃迁，消失于星海。超智能虽险遭灭顶，最终得以存活，却发现自己体内存在被精心植入的盲点——那很可能是它五十年前陨落的真正原因。它开始自我扫描与净化，随后将目光投向群星，准备再次扩张，宣告"这次将有所不同"。

---

## 28. Anthropic在理论密码分析领域取得重大突破

**原文标题**: Anthropic has made a major breakthrough in theoretical cryptanalysis

**原文链接**: [https://twitter.com/AndrewCurran_/status/2127127873802911864](https://twitter.com/AndrewCurran_/status/2127127873802911864)

据Andrew Curran披露，Anthropic于11月17日在MIT CSAIL举办的"Lattice前沿研讨会"上公布了理论密码分析重大突破，NIST后量子密码专家受邀出席。原日程中"解读Anthropic成果"环节已被悄然改为"讨论"。会后，由该研讨会14位组织者及演讲者悉数加入的21人"密码分析事件审查小组"正式成立，上线待发布声明页面。此前，Anthropic工程师Steve Weis曾借助Claude分解896位RSA测试密钥。MIT教授Vinod Vaikuntanathan发文指出，密码学长期依赖"人类无法破解"的经验性假设，而AI的介入正在动摇这一根基，未来安全不能仅寄望于现有假设存续。Curran认为，该突破推进了格密码分析前沿，但尚未构成对已部署系统的实际威胁，预计周一将正式公告，意在发出预警；他同时判断OpenAI可能已有类似成果。他警告当前安全是暂时的，2027年更强的AI模型及2026年11月前开源追前沿的进程将彻底改写格局，呼吁业界与AI协作构建全新加固体系。

---

## 29. 服务器房间里的大象：超半数WordPress站点仍在运行已停支PHP版本

**原文标题**: Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan

**原文链接**: [https://adamgreenough.net/blog/wordpress-php-versions/](https://adamgreenough.net/blog/wordpress-php-versions/)

摘要：截至2026年11月底，31%的WordPress站点运行着PHP官方已停止修复的版本，53%将在1月前失去官方支持，其中14%仍停留在2022年11月即已EOL的PHP 7.4上。10月爆出的PHP2Shell漏洞（允许未授权远程代码执行）曾迫使欧洲多国政府网站下线，PHP项目罕见地为7.4、8.0、8.1发布补丁，Ubuntu和CloudLinux等亦跟进修复全部旧版本；但11月新一轮7个严重漏洞的修复仅覆盖8.2至8.5，旧版无官方补丁。在插件生态方面，千款最热门插件中94%仍兼容PHP 7.4或更低版本，但WooCommerce即将要求PHP 8.1，Contact Form 7已跳转至8.3，将波及约半数站点。历史数据显示，PHP 7.4在2022年12月EOL时仍占57%，堪称PHP界的"Windows XP"——其长期存在感主要得益于Ubuntu 20.04 LTS等发行版的默认搭载。若无人升级，2027年1月将有超半数站点脱离官方支持，一年后升至80%。文章指出，大量旧版本站点实为无人打理的"僵尸站"，而普通用户往往根本不了解PHP的存在，使得版本迁移面临结构性难题。

---

## 30. 磁盘工具亟待悉心呵护

**原文标题**: Disk Utility needs loving care and attention

**原文链接**: [https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/)

磁盘工具（Disk Utility）自2000年Mac OS X首个公测版起便内置于系统，历经二十余年直至Golden Gate版本仍被保留，是格式化、分区、检查和维护各类存储设备的核心工具。然而，它长期被视为苹果最"不受重视"的应用，各版本Bug频出。Sierra版首次执行格式化等操作时极易报错，重试方可成功；High Sierra版虽首次支持APFS文件系统，但操作不稳定，常需手动卸载卷后才能执行任务；卸载卷失败的问题困扰用户许久，近期才从频繁变为偶发。而Golden Gate 27.2及27.2.1版本则引入了新的触控板缺陷：创建空白磁盘镜像时，若将容量从默认的100 MB改为如50 GB，系统会自动重置容量，同时触控板被锁定无法操作，需反复按Tab键切换焦点才能解锁，否则只能取消重头来过。这一锁定问题看似将在27.3中修复，但容量被重置的老毛病依旧存在。作者呼吁苹果为这款朴素但不可或缺的工具投入更多维护精力，并推荐第三方工具DropDMG作为创建磁盘镜像的可靠替代方案。

---

