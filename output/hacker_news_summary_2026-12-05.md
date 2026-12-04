# Hacker News 热门文章摘要 (2026-12-05)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 我用绘图仪绘制了 secp256k1（比特币椭圆曲线）

**原文标题**: I pen plotted secp256k1 (Bitcoin's elliptic curve)

**原文链接**: [https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve)

近期关于密码学安全受威胁的焦虑——P=NP 争议、后量子密码迁移等——促使作者重新拾起一个搁置项目：用笔式绘图仪将椭圆曲线可视化。他受学者 Hajouji 与 Trettel 论文的启发，借助 AI 模型将数学论文转化为绘图代码，经多次迭代与修复，最终完成了一个可生成椭圆曲线艺术作品的工具。他特意选择比特币所用的 secp256k1 曲线，因其不含 NSA 提供的未经解释的常数；而广泛使用的 P-256 曲线自 1999 年起便因密钥种子来源存疑遭学界质疑，2007 年更被证实可隐藏后门。中本聪 2011 年坦言只是"随手选了一条"。作者将曲线绘制为神像、科幻世界、漫画英雄等风格，区别于原论文的素雅学术画风，每件商品页面均附绘图视频，供人购买或定制。文章呼吁公众关注支撑日常信息安全却"隐形"的高等数学之美。

---

## 12. 开源体积捕获系统

**原文标题**: Open Source Volumetric Capture

**原文链接**: [https://ritmps.github.io/chumps/](https://ritmps.github.io/chumps/)

OpenVolCap是一套免费开源的4D人体表演数据体积捕获系统，使用基于树莓派的DIY摄像头（代号"Chump"）实现低成本、模块化的同步拍摄。系统提供8面板GUI界面，集成相机控制、内参与标记标定、数据集准备等功能，支持一键将数据输出为Postshot或Instant NGP格式，兼容高斯溅射、神经辐射场等多种体渲染技术。硬件方面，Chump节点采用3D打印外壳，内置树莓派5与PoE扩展板，支持24或30fps同步捕获，可灵活配置为单目、立体或RGB-D模式。标定方面，系统采用Apriltag实现逐次或逐帧自动标定，无需依赖COLMAP等运动恢复结构算法，降低了搭建难度，适用于稀疏相机阵列。几何生成方面，系统通过立体投影与体素雕刻生成初始化点云，并自动创建Blender场景及预览网格序列，便于验证与预览。该项目为罗切斯特理工学院影视科学专业2026年毕业项目，由Aidan Montag与Flip Phillips完成，并制作了概念短片以验证系统可行性。

---

## 13. Wax：WebAssembly 的易写类 Rust 语法

**原文标题**: Wax: A User-Friendly Syntax for WebAssembly

**原文链接**: [https://tarides.com/blog/2026-11-26-wax/](https://tarides.com/blog/2026-11-26-wax/)

Wax 是由 OCaml 开发者 Jérôme Vouillon 编写的 WebAssembly 类 Rust 语法工具，旨在让手写 WebAssembly 代码更简便。其诞生背景是 wasm_of_ocaml 编译器运行时库包含近 27,000 行手写 WAT 代码，维护成本极高。Wax 支持 Wax、WAT、Wasm 二进制三种格式的双向转换，兼容 WebAssembly GC 提案中的 struct、array 与引用类型，编译结果与手写 WAT 逐字节一致。核心亮点包括：反编译可将现有 WAT/Wasm 转为等价 Wax 代码，往返编译保证指令流不变；类型检查器在源码层面精准定位错误；工具链涵盖格式化、lint、条件编译与 source maps；编辑器支持覆盖 VS Code、Neovim、Emacs 及所有 LSP 客户端。Wax 采用类 Rust 而非 OCaml 语法，以服务更广泛的 Wasm 开发者；C/Rust 因无法表达 GC 类型且无法精确控制指令级语义，不适用于此类运行时开发。目前 Wax 处于 0.3 版本，wasm_of_ocaml 已将其集成至 CI 流程。

---

## 14. 大语言模型以汇编语言为C64打造的3D第一人称游戏

**原文标题**: C64 3D first person game written in assembly by an LLM

**原文链接**: [https://github.com/needlestack/lest-c64](https://github.com/needlestack/lest-c64)

本文介绍了名为"Lest"的Commodore 64第一人称3D游戏，由Jonathan Field与Anthropic的大语言模型Claude协作开发，全部以6502汇编语言编写。游戏以《创世记》中伊甸园守门天使的经文为题，在未经改装的C64上实现了远超同期作品（如DOOM移植版）的流畅度与清晰度。渲染采用40×25字符模式而非位图模式，配合预计算字符集、垂直镜像场景、帧间射线提示、墙壁边缘插值、硬件精灵渲染及逐帧遮挡标记等大量技巧，并辅以激进的6502优化与内存对齐，榨尽每一点性能。游戏含10个关卡，每关可携带专属代码以节省资源；支持键盘与双端口手柄操作。发布形式包括磁盘镜像与EasyFlash卡带两种，卡带版无需磁盘、加载不足一秒；同时提供基于EmulatorJS的在线版本。构建系统基于Node.js与自研6502汇编器，支持Dvorak键盘布局及重SID芯片等变体，并配备完善的自动化测试与性能分析工具。全部代码、美术素材及关卡设计以MIT许可证开源。

---

## 15. 已部署后量子密码了吗？

**原文标题**: Got PQC?

**原文链接**: [https://www.gotpqc.com](https://www.gotpqc.com)

本文是一篇技术指南，面向已使用 HAProxy 作为反向代理或负载均衡器的运维人员，介绍如何在 HAProxy 中启用后量子密码学（PQC）并配置 TLS 终止。随着量子计算技术的发展，传统公钥加密体系面临被破解的风险，后量子密码学成为保障通信安全的关键方向。文章提供具体配置步骤，帮助读者将 HAProxy 的 TLS 终止层升级为支持后量子密码协议，实现混合加密方案——即在过渡期内同时兼顾经典密码与抗量子安全。内容涵盖 PQC 相关算法（如 ML-KEM、ML-DSA 等）在 HAProxy 中的集成方法、证书与密钥的配置要点，以及 TLS 握手过程中后量子密钥交换的启用方式，旨在为基础设施提前构建面向未来的安全防护能力。

---

## 16. 禁食对认知功能的急性影响：系统综述

**原文标题**: Acute Effects of Fasting on Cognitive Performance: A Systematic Review

**原文链接**: [https://psycnet.apa.org/fulltext/2026-76741-001.html](https://psycnet.apa.org/fulltext/2026-76741-001.html)

本文为一篇系统综述，旨在全面评估禁食（包括短期禁食与间歇性禁食）对认知功能的急性效应。研究系统检索并纳入相关随机对照试验及观察性研究，重点考察禁食状态下个体在注意力、工作记忆、执行功能、信息加工速度及决策能力等方面的表现变化。综述发现，短期禁食（约12至24小时）可能通过提升血液酮体水平、增加去甲肾上腺素分泌及激活脑源性神经营养因子等生理机制，在短期内增强部分认知指标，尤其是警觉性与专注力；然而，当禁食时间过长或个体处于低血糖状态时，认知表现可能出现明显下降。此外，研究指出禁食对认知功能的影响受禁食时长、个体营养基线、年龄、认知任务类型及测量时点等多因素调节，现有证据尚不完全一致，提示需更多设计严谨的高质量随机对照研究加以验证。本文系统梳理了当前证据，为后续研究设计及临床营养干预策略提供了参考依据。

---

## 17. 我险些发现eMudhra的d=4私钥

**原文标题**: How I almost found the eMudhra d=4 Private Key

**原文链接**: [https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html)

2026年10月，证书机构eMudhra被曝出多个ECDSA私钥严重不安全，私钥d值极小（其中一个仅为4），可签发受信任的Web证书。安全研究员Hanno Böck撰文回顾其检测工具badkeys险些发现该漏洞的经过。2025年11月，已有人建议检测小私钥椭圆曲线密钥，Böck认可该思路并已有覆盖到16的测试脚本，但为追求更优雅的算法（如Pollard's Kangaroo），迟迟未将简单黑名单方案落地。期间他转而发现并修补了RSA小d值问题。2026年10月，一位名为Wayne的研究者审计badkeys后推荐了Google的paranoid_crypto工具，该工具内置Baby Step Giant Step算法，扫描CCADB后立即发现eMudhra弱密钥并上报各浏览器根程序。Böck坦言自己曾读过该工具文档却遗漏了此功能。事件曝光后，他已将小d值椭圆曲线密钥加入badkeys黑名单，计划后续集成BSGS算法。文章以平和语气回顾这段"差之毫厘"的经历，强调事后诸葛亮易言，无需自责。

---

## 18. Show HN：塑料圆盘力链模拟器

**原文标题**: Show HN: Plastic disk force chain simulator

**原文链接**: [https://forcechains.jkool.dev/](https://forcechains.jkool.dev/)

这是一款在 Hacker News 社区分享的交互式颗粒力学模拟工具，用于可视化塑料圆盘（颗粒体）之间的力链传递现象。用户可通过拖拽圆盘、拉拽侧板、长按移除圆盘等操作直观探索颗粒在容器中的受力与连锁反应。模拟器支持将过滤角度设为 90°，并提供开放地板模式，便于观察不同边界条件下力链的分布与演变。该工具以轻量、易玩的方式呈现颗粒物理中的关键概念，适合用于教学演示、科研探索或科普互动。

---

## 19. 美国多家银行在用户未提交表单前即向X和Reddit泄露社保号等敏感信息

**原文标题**: US banks are sharing Social Security numbers with advertising giants Reddit, X

**原文链接**: [https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/)

摘要：安全公司梅尔纳（Melurna）研究发现，8家美国银行及信用合作社的在线开户页面存在严重隐私泄露：用户仅填写表单而未点击"提交"，浏览器便将姓名、邮箱、社会安全号码（SSN）、手机号、驾照号、护照号等敏感信息以SHA-256哈希形式发送至X（原Twitter）和Reddit的广告追踪服务器。其中一家银行的数据发往X的分析端点，另外七家发往Reddit，部分银行甚至将关联转入账户的账号和路由号一并外传。文章强调哈希并非匿名手段——由于哈希具有确定性，平台只需对自有用户数据库做相同哈希运算，即可将未完成的申请关联到具体广告账户。美国联邦贸易委员会（FTC）2024年7月亦确认，哈希数据仍可识别用户，且SSN因可能值仅约十亿个，其哈希可被穷举破解。研究提醒公众：网页表单在提交前即可能向第三方广告商泄露数据，网站运营者应在上线前审查表单的第三方数据外传行为。

---

## 20. 港湾男爵——一款仿《到港》风格的经济模拟游戏

**原文标题**: Hafenbaron – an economic simulation in the style of 'Ports of Call'

**原文链接**: [https://amiga-news.de/en/news/AN-2026-12-00023-EN.html](https://amiga-news.de/en/news/AN-2026-12-00023-EN.html)

"港湾男爵"（Hafenbaron）是一款Amiga平台上的经济模拟游戏，为经典作品《到港》（Ports of Call）的克隆版本。该游戏对硬件要求较高，需配备AGA芯片或独立图形卡，并搭配较快的处理器与充足的内存。目前游戏已发布主要更新补丁，玩家须分别下载两个文件并依次安装：基础版本"Hafenbaron-0.5.16-rc4"与更新文件"Hafenbaron-0.5.16-update1"。该消息于2026年12月3日发布于Amiga资讯网站amiga-news.de，截至目前尚无用户评论。

---

## 21. 守护 Chrome 中 HTTPS 连接安全

**原文标题**: Keeping HTTPS Connections Safe in Chrome

**原文链接**: [https://blog.google/security/keeping-https-connections-safe-in-chrome/](https://blog.google/security/keeping-https-connections-safe-in-chrome/)

Chrome 安全团队宣布加速推动后量子密码学（PQC）在 Web 生态中的全面部署。自 2027 年 3 月 15 日起，Chrome 将停止信任使用 ECDSA P-256（secp256r1）密钥的证书颁发机构（CA），证书链仍指向 P-256 CA 的网站须更换为由非 ECDSA P-256 密钥签发、最好符合 CNSA 1.0 标准的新证书，届时 Chrome 将向用户展示全页安全警告。Chrome 已通知所有受影响 CA，并强烈建议网站运营方迁移服务器密钥，采用 X25519MLKEM768 混合 ML-KEM 密钥协商方案，以抵御量子计算带来的安全威胁。此外，PQC 全面落地还需依赖默克尔树证书（MTCs）实现后量子身份认证，Chrome 计划于明年年初支持 MTCs，目前正与 CA 机构协作并开展互操作测试，其他主流浏览器亦已宣布支持。该计划体现了 Chrome 默认保护用户安全的核心承诺。

---

## 22. 谷歌将我送进催收：GCP 20分钟Vertex AI警报延迟10小时触发，产生7.6万美元账单

**原文标题**: Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)

**原文链接**: [https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/)

无法访问该文章链接

---

## 23. 无线程操作系统：Actor模型

**原文标题**: An OS with no threads: The Actor Model

**原文链接**: [https://www.timdbg.com/posts/dbgos-actor-model/](https://www.timdbg.com/posts/dbgos-actor-model/)

作者用Rust从零开发操作系统DbgOS，采用Actor模型实现无线程并发。每个Actor拥有独立邮箱，仅通过消息传递通信，彻底消除共享状态，从而规避并发缺陷。系统强制四条规则：不可写段、无阻塞、单Actor串行处理消息、处理器执行时间有界，由此自然推导出无抢占、无重入、无可写共享内存、无锁等特性。与线程相比，Actor内存开销极低——空闲实例无需栈和寄存器上下文；代价是CPU密集任务需重构为可让出的异步代码，但借助Rust的async/await与LLM辅助，此成本可大幅降低。文章最大亮点是热替换能力：因处理器执行有界且无阻塞，系统可在有限时间内到达安全点，再结合Schema派生宏生成的类型元数据进行层级化数据迁移，实现在运行中替换UI、驱动或应用模块而不丢失状态。作者已将该能力与AI编码代理结合，LLM推送新模块后即可立即迭代验证，极大加速开发流程。

---

## 24. 《Rust》正被C#重写

**原文标题**: Rust is being rewritten in C#

**原文链接**: [https://rust.facepunch.com/news/skin-deep#RustEngine](https://rust.facepunch.com/news/skin-deep#RustEngine)

《Rust》迎来PC端13周年，文章回顾游戏从简陋生存沙盒到成熟作品的蜕变，重点盘点2026年密集更新：海军更新带来可建造船只、深海探索与幽灵船；"Upgrade Hard, Raid Harder"推出工作台升级与迫击炮；年中上线全新玩家模型、动画及M16A2；"Common Ground"新增公寓、商铺与氏族系统；八月更新让玩家可自主维护卫星、圆顶及发电站；"Breach and Clear"革新战斗与进度机制；"Livestock Update"引入动物养殖与生物燃料发电机；十一月"Printed and Polished"全面重构蓝图与工作台、新增乌兹冲锋枪并完成史上最大性能优化。文章强调所有更新皆源于社区的测试、反馈与创意，向新老玩家致谢。文末预告即将公布的新路线图、周年限定物品及年末回顾视频，寄语未来更多惊喜。

---

## 25. 检验一枚复古RAM芯片，却发现了换芯假冒品（2017）

**原文标题**: Examining a vintage RAM chip, I find a counterfeit with a different die (2017)

**原文链接**: [https://www.righto.com/2017/08/inside-fake-ram-chip-i-found-something.html](https://www.righto.com/2017/08/inside-fake-ram-chip-i-found-something.html)

摘要：作者在分析Project 54/74项目中一枚标称德州仪器74LS189的64位静态RAM芯片晶圆照片时，发现其内部结构与RAM完全不符。通过逐步排查——电源引脚布局异常、晶体管为CMOS而非TTL、存在R-2R电阻梯网络——作者判断该芯片含有数模转换电路。进一步发现两枚小型ROM中存储着近似正弦波的波形数据，结合双路DAC和大量输入引脚，最终推断其为双音多频（DTMF）拨号芯片。经比对数据手册，确认该芯片实为类似Mostek MK5089的DTMF芯片，被非法重新封装并标记为74LS189。文章还深入剖析了该芯片的工作原理：以3.579545MHz时钟经分频器（行用6位计数器、列用5位计数器）驱动两路ROM查表，生成对应按键频率的正弦波，再由DAC输出模拟信号。此外，作者从硅层面解析了金属栅MOS管、CMOS反相器、P阱隔离及移位寄存器等结构，展示了如何通过晶圆照片逆向工程还原电路功能。

---

## 26. 傅里叶变换从何而来？

**原文标题**: Where does the Fourier transform come from?

**原文链接**: [https://fasterik.net/blog/where-does-the-fourier-transform-come-from/](https://fasterik.net/blog/where-does-the-fourier-transform-come-from/)

本文以"从离散到连续"的路径直观阐释傅里叶变换的起源。作者以图像行像素为离散信号，引入循环移位矩阵，求解其特征值与特征向量，发现特征值恰为n次单位根，特征向量构成傅里叶基；离散傅里叶变换（DFT）本质是从标准基到傅里叶基的基变换。进一步，循环移位矩阵属于循环矩阵，其作用等价于循环卷积，而傅里叶基是同时对角化一切循环卷积的唯一基，DFT将卷积转化为逐元素乘法。在此基础上，文章将有限维线性代数推广至无限维泛函分析：离散索引集扩展为实数轴，求和变为积分，Kronecker delta对应Dirac delta，傅里叶基变为复指数函数族，DFT自然过渡为连续傅里叶变换。由于实数轴无周期性，对应的不再是循环卷积而是普通卷积，傅里叶变换对角化所有卷积，由此导出卷积定理——卷积在傅里叶域中化为乘法。全文核心论点是：傅里叶变换并非凭空而来，而是"同时对角化所有卷积运算"这一需求的自然且唯一的产物。

---

## 27. 避免尴尬的代价越来越高

**原文标题**: Avoiding embarrassment is getting expensive

**原文链接**: [https://tornikeo.com/avoiding-embarrassment/](https://tornikeo.com/avoiding-embarrassment/)

文章引用X平台用户aporia9n的观点，指出过去高度智力化的职业（如工程师、分析师）之所以有吸引力，在于能让高智商者赚取高薪却无需亲自推销、承担财务风险或当众出丑——本质上，多年寒窗苦读换来的是一张"避免尴尬"的入场券。然而AI正在打破这一格局：无论AI降低还是提升脑力劳动的价值，久坐屏幕后的"安全"已不复存在，为保全体面而承受失业风险值得重新审视。文章还指出，智力无法解决多数现实问题。许多赚钱领域，难点不在于"知道做什么"，而在于愿意行动并承担被拒绝、亏损的代价；大量社会问题（如伦敦住房短缺）也非集体智商不足，而是各方理性维护自身利益的结果，赋予所有人超级智能不过换来更精致的利益角力。最终，作者呼吁人们重新权衡：在AI冲击下，"不丢面子"已不再是技术职业附赠的免费福利，保持体面是否值得以失业为代价，是每个人都该认真思考的问题。

---

## 28. Hacker News 招聘趋势

**原文标题**: HN Jobs Trends

**原文链接**: [https://hnjobs.mathieularose.com/](https://hnjobs.mathieularose.com/)

该页面由 Mathieu Larose 创建，专注于追踪 Hacker News（HN）招聘板块的职位发布趋势，最后更新于 2026 年 12 月 4 日。Hacker News 是 Y Combinator 旗下知名技术社区，其 Jobs 板块是全球科技行业求职与招聘的重要渠道，涵盖软件工程、数据科学、产品设计等多元技术岗位。该趋势页面旨在帮助求职者和招聘方掌握 HN 平台上招聘需求的动态变化，把握技术行业用人风向。

---

## 29. OpenAI恐未达营收目标引发科技股抛售

**原文标题**: Fears over OpenAI missing revenue targets prompt tech sell-off

**原文链接**: [https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off](https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off)

无法访问该文章链接

---

## 30. 从编码到氛围编程的光谱

**原文标题**: The spectrum between coding and vibe coding

**原文链接**: [https://dmitryfrank.com/articles/ai_for_coding_in_2026](https://dmitryfrank.com/articles/ai_for_coding_in_2026)

摘要：文章提出LLM参与编码的五级光谱：vibezero（不用LLM）、vibereview（人工写码、LLM审查）、vibetyping（LLM写码、人工全面审查）、vibejunior（人工仅把控设计）、vibefull（完全由LLM生成）。作者认为2026年常规开发中vibetyping已是最低实用级别，但生产系统不宜升至vibejunior或vibefull，因LLM缺乏战略思维，易选错抽象、过度工程化，快速积累技术债务。其工作流程为：先自行构思设计，再与LLM讨论达成一致后由其实现，随后按级别审查，最后用独立LLM实例交叉评审。作者同时指出LLM在注释、提交信息等自然语言写作上仍逊于人类，个人项目的时间节省可达数倍，非开发者亦能借此实现个性化功能。文章批评了开源社区全面禁AI与非技术人员直接交付生产代码两种极端，主张"用LLM做它擅长的事，但不过度依赖"，强调代码质量取决于人如何驾驭工具，而非AI参与的比例。

---

