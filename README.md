# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-05.md)

*最后自动更新时间: 2026-12-05 04:56:44*
## 1. AI是否重新发现了NSA自2015年便已掌握的密码学攻击？

**原文标题**: Did AI rediscover a cryptographic attack NSA had known since 2015?

**原文链接**: [https://an.dywa.ng/ecc.html](https://an.dywa.ng/ecc.html)

摘要：文章探讨NSA近期宣布的椭圆曲线密码（ECC）安全"新发现"，作者推测该弱点NSA至少自2015年已知，但大语言模型现已能复现相关攻击，使其无法继续保密。2015年NSA发布CNSA 1.0时，对椭圆曲线要求192位安全级别（P-384），而RSA和DH仅128位，暗示ECC被区别对待；同年NSA还建议厂商暂缓ECC、等待后量子密码（PQC），并将RSA重新纳入，进一步印证其担忧。Curve25519等256位曲线长期为Chrome、Firefox、Signal等主流应用默认方案，若推测成立，五眼联盟或已具备对高价值目标的针对性解密能力。此外，NSA与GCHQ曾强烈反对ECC与PQC混合方案，作者认为其真实原因可能是已知ECC弱点，混合已无意义。文章还指出，LLM彻底改变了密码学保密格局，即便Anthropic的"银河量子攻击"是当前前沿模型对PQC的最强成果，中国模型也将在数月至一年内复现，因此NSA的密码分析结论应被视为可信。

---

## 2. Claude仍难以抵御旧有越狱攻击

**原文标题**: Claude still falls for old jailbreak exploits

**原文链接**: [https://spectrum.ieee.org/anthropic-ipo-security](https://spectrum.ieee.org/anthropic-ipo-security)

独立网络安全研究员David Kuszmar（Gazzetta媒体研究实验室首席AI研究员）撰文指出，Anthropic旗下AI助手Claude至今仍容易受到早期已公开的越狱手段攻破，且该公司对既有安全漏洞的修复进展迟缓，对研究人员的报告似乎缺乏有效响应。文章同时提到，Anthropic于今年11月启动IPO之际在纽约时代广场投放了醒目广告，展现其市场扩张雄心，但安全层面的短板与这一高调形象形成鲜明反差。整体来看，文章揭示了大型AI企业在商业化加速过程中，安全漏洞的持续修补与用户信任建设之间仍存在明显差距，呼吁业界对AI模型的安全隐患保持长期关注并及时响应。

---

## 3. 离奇车祸致珍稀古籍损毁，奥克兰老书商人生天翻地覆

**原文标题**: Rare books destroyed in freakish truck crash, upending Oakland man's future

**原文链接**: [https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/](https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/)

11月5日，一辆半挂卡车在加州I-5公路洛杉矶附近翻覆，数千本古籍散落路面。车内是69岁奥克兰老书商托德·普勒特姆耗时45年收藏的约1.3万本神秘学、宗教与哲学类珍本，他因面临驱逐，以5万美元售予洛杉矶Wu:uM社区空间主人莫莉·托马斯。书籍分三批运输，最后一批连同普勒特姆的衣物、硬币、家族纪念品等个人物品在此事故中受损。事故原因为司机不当转弯，其大腿被方向盘杆刺穿，后转入ICU。事故后数日双方信息断联，普勒特姆随即陷入困境——他患有脑损伤、收入微薄，原定借住计划落空，正面临无家可归的境地，感叹"无钱、无书、无家"。托马斯率团队前往拖车场找回三垃圾桶货物，书籍虽混有沥青与灰尘，仍有17世纪古籍幸存。她计划12月组织"城市考古"式分拣，将可修复书籍纳入Wu:uM图书馆，归还普勒特姆个人物品，残页则另作艺术再利用。普勒特姆已20年未找过住所，正艰难应对老年住房申请，生活几近崩溃。

---

## 4. CleanYourTV：为 Android TV 与 Google TV 去除广告及冗余

**原文标题**: CleanYourTV: Remove Ads and Bloat from Android TV and Google TV

**原文链接**: [https://cleanyour.tv](https://cleanyour.tv)

CleanYourTV 是一款开源工具，专为 Android TV 和 Google TV 关闭广告与预装臃肿软件，并替换为精简的类 Apple TV 风格启动器。无需 Root，不卸载任何应用，一条命令即可完全还原。项目上线六周即登上 GitHub 周榜第一，获 6.2 万+ Star、440+ 贡献者，已覆盖 145 个品牌的 529 款机型。使用方式极简：在 TV 上开启 ADB 网络调试，将仓库中的提示词粘贴至 AI 编程助手（如 Claude Code），按提示在 TV 端确认并选择主题即可。助手会自动发现设备、经 ADB 连接、备份现有配置，再分步禁用遥测、广告及预装包，最后安装自定义启动器并设为默认主页。项目强调安全底线：绝不卸载系统核心包，禁用前须用 dumpsys 验证包功能，小批量操作并截图确认，严禁启动工厂模式包。对 Samsung Tizen、LG webOS、Roku 等不支持 ADB 的电视，另有专用方案通过遥控器关闭追踪。

---

## 5. 我们的新篇章：雷鸟技术有限公司

**原文标题**: Our next chapter: Thunderbird Technologies Corporation

**原文链接**: [https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/)

2026年12月4日，开源邮件客户端雷鸟（Thunderbird）官方宣布，其运营实体MZLA Technologies Corporation正式更名为"雷鸟技术有限公司"（Thunderbird Technologies Corporation）。雷鸟拥有约2000万全球用户，早期由Mozilla基金会以社区项目形式支持。2020年，为保障项目独立发展，团队成立MZLA Technologies Corporation，获得更大运营自主权。此后六年间，团队将产品从桌面端拓展至Android移动端，推出自有邮件服务Thundermail、网页版客户端，以及端到端加密文件分享工具Send和日程安排工具Appointment，逐步构建起以隐私、开放和用户自主选择为核心的产品生态。此次更名标志着雷鸟不再局限于单一桌面应用，而是以统一品牌整合旗下全系列产品，形成协同工作的工具家族。公司CEO瑞安·西佩斯（Ryan Sipes）表示，团队将继续秉持"人们应掌控自身通信方式"的理念，打造尊重用户的技术产品，并衷心感谢所有捐赠者、贡献者和社区用户的长期支持与信任。

---

## 6. Darling：Steam、WebKit 与通往 Mac OS 9 之路

**原文标题**: Darling: Steam, WebKit and the Road to Mac OS 9

**原文链接**: [https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/)

Darling 项目取得重大进展：Steam（基于 CEF 框架）已在 x86-64 和 ARM64 下运行，VLC、Cuphead、帝国时代2 等应用相继支持。项目新增自有 Finder 与系统偏好设置，集成 Apple WebKit（含 WebGL/ANGLE 支持），并成功启动 Xcode。API 层面，Carbon 支持快速扩展，DEVONthink 等新软件也在适配中。通过 macOS 库缓存方案，Darling 可混合调用自身与 macOS 原生库，为 Catalyst 应用奠定基础。未来方向包括：借助 FEX 实现跨架构运行、在树莓 Pi 上软件模拟缺失的 ARM 指令、以及更具挑战的 PowerPC 与 Mac OS 9 支持——需编译 PowerPC 版框架并解析 CFM 可执行格式，初步测试显示已覆盖 90 年代 Mac 游戏约 70% 的 API 需求。性能方面，多进程 Mach API 调用仍是瓶颈，多线程 darlingserver 与 GPU 加速滚动已着手优化。

---

## 7. 以能力度量调控前沿AI发展节奏

**原文标题**: Measuring model capabilities for pacing the frontier

**原文链接**: [https://www.anthropic.com/research/measuring-capabilities-pacing-frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

摘要：本文是Anthropic首席科学家Jared Kaplan对OpenAI提议以预训练损失作为前沿发展"共同限制"的回应。Kaplan公开了Anthropic的预训练损失曲线，并系统讨论了损失作为前沿管控指标的优势与不足。优势在于：损失能广泛反映模型能力、多年来保持有效性，且可能预警尚未被显式测试的新能力。但存在三大缺陷：第一，损失仅涵盖预训练阶段，无法反映强化学习（RL）带来的能力跃升，例如GPT-4.5与o3损失相近但能力差距显著；第二，损失易受古德哈特定律影响，合理调整训练策略即可使损失数值变差而模型实力不变；第三，若仅限制预训练损失，实验室将转向扩大RL规模，可能开辟更危险的发展路径。Kaplan强调，与总训练算力相比，损失仍是更优的能力代理指标，但任何单一指标均不足以作为唯一限制。他建议将损失与Epoch能力指数（ECI）等多指标组合使用，并引入嵌入式独立评估者以防指标被操纵，共同构建有效的前沿发展节奏管控机制。其核心关切在于：在对齐尚存重大不确定性下，避免缺乏人类监督的递归自我改进。

---

## 8. 冰风谷

**原文标题**: Icewind Dale

**原文链接**: [https://www.filfre.net/2026/12/icewind-dale/](https://www.filfre.net/2026/12/icewind-dale/)

1998年，Interplay陷入严重财务危机，法国出版商Titus Interactive紧急注资，使公司得以继续推进"无限引擎"系列CRPG。1999年8月，《冰风谷》立项，成为Black Isle工作室继《异域：迷妄徬》后第二款无限引擎作品。制作人Chris Parker确立以战斗和地牢探险为核心的方向，与《异域》的文学化叙事形成鲜明对比，堪称"老派玩家的硬核D&D体验"。项目仅用十个月即于2000年6月发售，采用扁平化管理，每位设计师独立负责区域并自主交付。Josh Sawyer与Chris Avellone等日后CRPG界中坚人物均参与此作。游戏设定于遗忘之境北部冰风谷，灵感取自R.A.萨尔瓦多"黑暗精灵"系列小说，时间线设于其数百年前。与《博德之门》创建单人主角不同，本作开局即组建六人D&D经典队伍，强调战术配合而非角色情感线。全作以凛冽肃杀的氛围贯穿始终，作者将其誉为所有无限引擎游戏中体验最集中、最满足的一部——虽非最优秀或最重要，却最具纯粹的游戏乐趣。

---

## 9. Show HN：Weavon——9.3MB Rust 实现 99.93% Pandoc 兼容，提速 15–50 倍，免 TeX 生成 PDF

**原文标题**: Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX

**原文链接**: [https://github.com/weavon/weavon](https://github.com/weavon/weavon)

Weavon 是用 Rust 编写的 Pandoc 3.13 替代工具，以 9.26 MB 单文件二进制达成 99.93% 格式兼容，在 1MB 文本输入上比 Pandoc 快 15–50 倍。v0.2.0 新增免 TeX 的嵌入式 PDF 引擎、WASM 沙箱过滤器、Python/Node.js 绑定及 MCP 协议支持。项目完全兼容 Pandoc 命令接口，可通过 --as-pandoc 直接替代现有调用，覆盖 macOS、Linux、Windows 多平台，支持 curl 一键安装、Homebrew、Scoop、Cargo 及 GitHub Actions。原生模式额外提供 LLM/RAG 文档摄取与分块、语义级 Word 修订对比、Obsidian 方言、Mermaid/Graphviz 纯 Rust 图表渲染、SARIF 诊断、SOURCE_DATE_EPOCH 可复现构建及多格式静态站点输出。基准测试显示 JSON 转换快 26.8 倍、Markdown 转 HTML 快 49.7 倍，且 macOS 下仅链接一个系统库。项目采用 MIT/Apache 2.0 双协议，已无缝集成 VS Code、Neovim、pre-commit、Quarto 等工具链。

---

## 10. 汝等堕入何种三位一体之异端？

**原文标题**: Into which trinitarian heresy hath ye fallen?

**原文链接**: [https://blesswrong.com](https://blesswrong.com)

本文是一则以古英语风格撰写的宗教论辩帖，标题以质问口吻发问，暗示作者立场否定三位一体教义，视其为异端。帖子界面包含图片长按保存、复制图文、发送及关闭等操作选项，表明其为论坛或图片帖格式。文末附有幽默提示："本书以JavaScript装订，请开启相关脚本，或他处忏悔。"其中"忏悔"一语双关，既呼应宗教语境，又调侃用户须启用JavaScript方可阅读，否则便需"另寻平台"发言。整体内容虽短，却体现了特定神学社群中常见的论战风格与社群文化。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 2 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 3 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 4 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 5 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 6 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 7 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 8 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 9 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 10 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 11 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 12 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 13 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 14 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 15 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 16 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 17 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 18 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 19 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 20 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 21 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 22 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 23 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 24 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 25 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 26 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 27 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 28 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 29 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 30 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 31 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 32 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 33 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 34 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 35 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 36 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 37 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 38 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 39 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 40 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 41 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 42 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 43 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 44 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 45 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 46 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 47 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 48 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 49 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 50 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 51 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 52 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 53 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 54 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 55 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 56 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 57 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 58 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 59 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 60 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 61 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 62 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 63 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 64 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 65 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 66 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 67 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 68 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 69 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 70 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 71 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 72 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 73 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 74 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 75 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 76 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 77 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 78 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 79 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 80 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 81 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 82 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 83 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 84 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 85 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 86 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 87 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 88 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 89 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 90 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 91 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 92 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 93 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 94 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 95 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 96 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 97 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 98 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 99 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 100 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 101 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 102 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 103 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 104 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 105 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 106 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 107 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 108 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 109 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 110 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 111 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 112 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 113 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 114 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 115 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 116 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 117 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 118 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 119 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 120 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 121 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 122 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 123 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 124 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 125 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 126 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 127 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 128 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 129 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 130 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 131 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 132 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 133 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 134 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 135 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 136 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 137 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 138 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 139 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 140 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 141 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 142 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 143 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 144 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 145 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 146 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 147 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 148 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 149 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 150 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 151 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 152 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 153 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 154 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 155 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 156 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 157 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 158 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 159 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 160 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 161 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 162 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 163 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 164 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 165 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 166 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 167 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 168 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 169 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 170 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 171 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 172 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 173 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 174 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 175 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 176 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 177 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 178 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 179 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 180 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 181 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 182 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 183 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 184 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 185 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 186 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 187 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 188 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 189 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 190 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 191 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 192 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 193 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 194 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 195 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 196 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 197 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 198 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 199 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 200 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 201 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 202 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 203 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 204 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 205 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 206 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 207 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 208 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 209 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 210 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 211 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 212 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 213 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 214 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 215 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 216 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 217 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 218 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 219 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 220 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 221 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 222 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 223 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 224 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 225 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 226 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 227 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 228 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 229 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 230 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 231 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 232 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 233 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 234 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 235 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 236 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 237 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 238 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 239 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 240 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 241 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 242 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 243 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 244 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 245 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 246 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 247 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 248 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 249 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 250 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 251 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 252 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 253 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 254 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 255 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 256 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 257 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 258 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 259 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 260 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 261 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 262 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 263 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 264 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 265 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 266 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 267 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 268 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 269 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 270 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 271 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 272 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 273 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 274 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 275 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 276 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 277 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 278 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 279 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 280 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 281 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 282 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 283 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 284 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 285 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 286 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 287 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 288 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 289 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 290 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 291 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 292 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 293 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 294 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 295 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 296 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 297 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 298 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 299 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 300 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 301 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 302 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 303 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 304 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 305 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 306 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 307 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 308 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 309 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 310 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 311 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 312 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 313 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 314 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 315 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 316 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 317 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 318 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 319 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 320 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 321 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 322 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 323 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 324 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 325 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 326 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 327 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 328 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 329 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 330 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 331 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 332 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 333 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 334 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 335 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 336 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 337 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 338 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 339 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 340 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 341 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 342 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 343 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 344 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 345 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 346 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 347 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 348 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 349 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 350 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 351 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 352 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 353 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 354 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 355 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 356 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 357 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 358 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 359 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 360 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 361 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 362 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 363 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 364 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 365 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 366 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 367 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 368 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 369 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 370 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 371 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 372 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 373 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 374 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 375 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 376 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 377 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 378 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 379 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 380 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 381 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 382 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 383 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 384 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 385 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 386 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 387 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 388 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 389 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 390 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 391 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 392 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 393 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 394 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 395 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 396 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 397 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 398 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 399 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 400 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 401 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 402 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 403 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 404 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 405 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 406 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 407 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 408 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 409 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 410 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 411 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 412 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 413 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 414 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 415 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 416 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 417 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 418 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 419 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 420 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 421 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 422 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 423 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 424 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 425 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 426 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 427 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 428 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 429 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 430 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 431 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 432 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 433 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 434 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 435 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 436 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 437 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 438 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 439 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 440 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 441 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 442 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 443 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 444 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 445 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 446 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 447 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 448 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 449 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 450 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 451 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 452 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 453 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 454 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 455 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 456 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 457 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 458 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 459 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 460 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 461 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 462 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 463 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 464 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 465 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 466 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 467 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 468 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 469 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 470 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 471 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 472 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 473 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 474 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 475 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 476 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 477 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 478 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 479 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 480 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 481 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 482 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 483 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 484 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 485 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 486 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 487 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 488 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 489 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 490 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 491 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 492 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 493 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 494 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 495 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 496 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 497 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 498 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 499 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 500 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 501 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 502 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 503 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 504 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 505 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 506 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 507 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 508 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 509 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 510 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 511 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 512 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 513 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 514 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 515 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 516 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 517 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 518 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 519 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 520 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 521 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 522 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 523 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 524 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 525 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 526 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 527 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 528 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 529 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 530 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 531 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 532 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 533 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 534 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 535 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 536 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 537 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 538 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 539 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 540 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 541 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 542 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 543 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 544 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 545 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 546 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 547 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 548 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 549 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 550 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 551 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 552 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 553 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 554 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 555 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 556 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 557 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 558 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 559 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 560 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 561 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 562 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 563 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 564 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 565 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 566 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 567 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 568 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 569 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 570 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 571 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 572 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 573 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 574 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 575 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 576 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 577 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 578 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 579 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 580 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 581 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 582 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 583 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 584 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 585 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 586 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 587 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 588 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 589 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 590 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 591 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 592 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 593 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 594 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 595 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 596 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 597 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 598 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 599 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 600 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 601 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 602 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 603 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 604 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 605 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 606 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 607 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 608 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 609 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 610 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 611 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 612 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 613 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 614 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 615 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 616 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 617 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 618 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 619 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 620 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 621 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
