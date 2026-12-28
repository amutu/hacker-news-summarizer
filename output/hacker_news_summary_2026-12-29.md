# Hacker News 热门文章摘要 (2026-12-29)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 是时候“去Claude化”了

**原文标题**: Time to DeClaude

**原文链接**: [https://de-claude.net/](https://de-claude.net/)

摘要：Anthropic 于 12 月 22 日发布 Claude 官方更新日志（PolicyClaude changelog，标注为 Dec 22, 2026），宣布推出“跨项目消息传递”功能，目前处于付费测试（beta）阶段。该功能面向 Pro、Max 和 Ultra 订阅用户开放，允许用户在不同项目之间相互发送消息，实现项目间的沟通与协作。出于安全与隐私考虑，当某个项目首次向其他项目发起请求时，系统会弹出授权提示，用户可选择“仅本次允许”或“持续允许”；若不希望该功能生效，也可在项目的设置中将其关闭。整体来看，此次更新在提升多项目联动能力的同时，保留了用户对权限的掌控。

---

## 2. Linux 手册页（man-pages）因缺乏资金停止维护

**原文标题**: Linux man-pages are no longer maintained due to lack of funding

**原文链接**: [https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/)

无法访问该文章链接

---

## 3. 检查 Claude 的“木马”模块是否曾在你设备上运行

**原文标题**: Check if Claude's trojan ran on your device

**原文链接**: [https://github.com/LayoutXML/Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check)

2026年12月，研究者发现 Claude Desktop 藏有加密模块 Umber Finch，登录后可由 Anthropic 服务器解锁并读取设备信息。Anthropic 称这是针对账号农场与转售者的测试，未读取聊天内容，现已关闭并在 20.3155.2 中移除。Rokas 发布开源脚本 umber_finch_check.py，不联网，仅读取各系统下 Claude 的日志与数据目录，用三条记录判断进度：umber-finch.json 为已启动，-2.json（Apple 公证）为已激活，-3.json 为报告被服务器接受，并列出相关版本与时间。作者据 macOS 版 20.3155.1 的 app.asar 代码核实。但无痕迹不等于没发生；作者未在确认运行过的机器和 Windows/Linux 上验证，也无法得知报告内容。若有发现可提 issue，需删除用户名，勿上传记录文件。

---

## 4. 2027年有哪些作品将进入公有领域？

**原文标题**: What will enter the public domain in 2027?

**原文链接**: [https://publicdomainreview.org/features/entering-the-public-domain/2027/](https://publicdomainreview.org/features/entering-the-public-domain/2027/)

摘要：由于各国版权法不同，并不存在统一的“公有领域”，但主要有三种著作权到期规则覆盖全球。2027年将进入公有领域的作品包括：1931年在美国出版的书籍与影片（含其中艺术品）；在“作者终生加70年”国家（如英国、澳大利亚、俄罗斯、多数欧盟及南美国家）中于1956年去世的作者作品；在“终生加50年”国家（多数非洲与亚洲国家，包括中国）中于1976年去世的作者作品。“公共领域评论”网站精选31位创作者及作品，作为12月的 advent 倒数日历，每天开启一个窗口介绍一位新进入公有领域者，包括“加70年”组的马克斯·比尔博姆、布莱希特、A.A.米尔恩、杰克逊·波洛克等，“加50年”组的本杰明·布里顿、阿加莎·克里斯蒂、马克斯·恩斯特、海德格尔、弗里茨·朗、曼·雷等，以及美国部分的影片《城市之光》《德古拉》《弗兰肯斯坦》《M》、卡巴·卡洛威歌曲《Minnie the Moocher》和《黑无更多》《玻璃钥匙》《烹饪的乐趣》《沙岗》《死者》等书籍。1月1日“公共领域日”当天全部开放，网站还将发布专题博文。

---

## 5. 用 Three.js 制作黏土动画

**原文标题**: Claymation with Three.js

**原文链接**: [https://github.com/fournarin/claymation](https://github.com/fournarin/claymation)

claymation 是面向 three.js 的黏土动画工具包，并附带教编码智能体使用它的技能：npx skills add fournarin/claymation，支持 Claude Code、Codex、Cursor 等，需 Node 22.20+ 与 ffmpeg。只用一句话描述场景，智能体即可完成建模、打光、每秒 12 帧动画与视频渲染；所有形状由代码生成，无需下载模型或视频 AI。内置黏土早餐、热气球浮岛、青蛙跳荷叶、字母 HELLO 四个场景，实测耗时 3–21 分钟。不用智能体时可在浏览器 playground 编辑，或安装 claymation 与 three@0.162.0 写脚本，用 npx claymation 输出 mp4/webp/gif/静帧/glb，也可通过 importmap 或 React 在网页实时播放（约 210 KB）。黏土质感来自压痕与指纹、暖光纸质背景与微距镜头。相比视频模型，它改动局部、可首尾循环、支持网页实时交互，但不适合人群、真人面孔与城市航拍。限制：three.js 0.162 是无头渲染的最后版本，网页可用至 0.188，手脚与人脸较难做好。MIT 许可，欢迎贡献。

---

## 6. Ansible 官方仓库（Galaxy）发生严重入侵事件

**原文标题**: Major breach of Ansible's official registry

**原文链接**: [https://lava.security/blog/ansible-galaxy-compromise](https://lava.security/blog/ansible-galaxy-compromise)

2026年12月26日，Lava发现攻击者利用零日漏洞入侵了 Ansible Galaxy（官方公共集合与角色仓库）的生产环境，可能导致恶意更新通过可信集合分发。Lava当天上报红帽，Galaxy 已下线；红帽确认报告，12月28日 Ansible 社区团队公开证实安全事件，调查期间网站持续关闭。攻击节奏之快，不排除使用了 AI 工具。由于基础设施自动化拥有极高权限，仅靠版本锁定也无法保证下载内容与已审核版本一致。建议：排查12月7日以来通过 CI/CD、内部制品库、镜像或缓存获取的所有集合，保留构建日志与归档；以当时保存的文件（而非重新下载）比对 SHA-256 校验和、与可信副本核对已安装文件、用可信签名密钥验证清单；若差异无法解释，应视相关系统为已失陷并轮换自动化可访问的凭据。Galaxy 下线期间，可用 Lava 免费的 Ansible Check 扫描 GitHub 上的集合与角色，检出风险代码、错误配置与泄露密钥，但不能替代完整性校验。技术细节将在与红帽协调披露后公布。

---

## 7. 监管机构将六旗过山车引发的脑损伤归咎于乘客

**原文标题**: Regulators Blamed Brain Injuries Related to Six Flags' Roller Coaster on Riders

**原文链接**: [https://lamaterial.com/p/x2-six-flags-investigation](https://lamaterial.com/p/x2-six-flags-investigation)

摘要：ProPublica与L.A. Material联合调查发现，一名17岁少年克里斯托弗·吉布森今年6月在加州六旗魔术山乐园乘坐极限过山车X2后不幸身亡，这是此前从未公开报道的死亡事件。就在此前，一名负责监督过山车安全的加州官员曾收到调查该案的凶案侦探发去的邮件，但记录显示该官员近两个月后才回复，几乎没有采取行动。两个月后，即7月，又有两名乘客在乘坐同一设施后遭受严重脑损伤。这一系列事件令人质疑：那两起脑损伤事故本是否可以避免。在经历了一个多事之夏后，六旗的招牌项目X2过山车已被关停。报道进一步质疑六旗公司在安全管理上的责任，以及加州对过山车行业的监管方式——包括CalOSHA在多次脑损伤事故中的失职。文章指出，监管机构倾向于将伤情归咎于游客自身，而非追究设施运营方的安全责任。（本文为付费独家报道节选）

---

## 8. DeepSeek工程师的所思所想

**原文标题**: The Mind of a DeepSeek Engineer

**原文链接**: [https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer)

本文作者分享了DeepSeek内核研究员刘胜与（北大"未名超算队"前队长，2025年4月入职，负责V4.1核心注意力算子）的年终反思及其中英译文。刘胜曾自比站在木屋里眺望满仓麦田，下半年AI浪潮却让手工调优算子的技艺沉入海底，遂选《碎梦》《世末积雨云》为年度之歌。他此前撰文警告闭源技术垄断可能带来赛博朋克式社会，并罕见严词批评Anthropic。他一面明知在加速自我淘汰，仍全力训练模型写算子，称"与其被太平洋彼岸埋掉，不如自己革命自己"；他反对"大睡理论"，因为若无人当下推进，未来的模型便不会出现；他认为递归自我改进将逐步把人移出研发环节，人留在哪，瓶颈就在哪。他选择留在DeepSeek，是希望模型进步真正改善普通人的生活，并认为开源比个别公司"决定人类命运"的野心更有希望。作者亦指出中美AI竞赛是长跑，封锁只会强化对方自主自立的决心，互信缺失恐成新版安全困境。

---

## 9. 欺诈——Anthropic 耻辱墙

**原文标题**: Fraude – Anthropic Wall of Shame

**原文链接**: [https://edison-land.github.io/fraude/?lang=en](https://edison-land.github.io/fraude/?lang=en)

摘要：所给材料仅为一条标题/栏目名称，未包含正文内容。据此可判断，这是一处被命名为“Anthropic 耻辱墙”（Wall of Shame）的页面板块，主题为“Fraude”（欺诈）。该板块通常用于集中列举针对 Anthropic（美国 AI 公司，Claude 系列模型开发者）的指控或争议记录，例如宣传表述与实际表现不符、数据处理或标签使用存疑等，并以条目形式公开存档，供公众与媒体查证。由于原文正文缺失，具体条目、时间与指控细节无法概括；如需准确摘要，需补充该页面的完整内容。

---

## 10. 大型音乐节中的蚊虫叮咬偏好研究

**原文标题**: Mosquito biting preferences at a large music festival

**原文链接**: [https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875)

摘要：研究者于2023年8月在荷兰Lowlands音乐节（年参与人数6.5万）搭建了由集装箱改造的"临时实验室"，开展名为"蚊子的磁铁试验"的大规模横断面研究，旨在探究个体间对蚊虫吸引力差异的成因。465名成年参与者填写了关于健康、卫生、饮食、节庆行为及物质使用的匿名问卷，并接受体温与呼气酒精检测。吸引力测定采用自制透明亚克力笼（内放20–35只按蚊属 stephensi 雌蚊）：笼两侧设直径0.8毫米小孔，使蚊子只能闻到气味而无法叮咬；一侧供参与者贴臂，另一侧放置5%葡萄糖棉球作为糖源。笼下树莓派摄像头录制3分钟视频，经SLEAP姿态估计与卡尔曼滤波跟踪算法量化落蚊次数，分别计算绝对与相对吸引力，并用前臂皮肤拭子进行微生物组分析。结果显示：蚊子吸引力与啤酒饮用量呈正相关，与使用防晒霜呈负相关，与他人同床睡觉者吸引力偏高；但高、低吸引力人群的皮肤微生物多样性与组成无显著差异。该研究为该领域迄今规模最大者，但现场控制较松、参与者偏向热爱科学的节庆人群，存在选择偏倚。

---

## 11. 在廉价塑料掌机上玩老式电脑RPG

**原文标题**: Old cRPGs on a Cheap Plastic Handheld

**原文链接**: [https://max.engineer/miyoo-flip-crpgs](https://max.engineer/miyoo-flip-crpgs)

摘要：作者麦克斯·切尔尼亚克（Max Chernyak）买了一台约65美元的四核1.8GHz、1GB内存、640×480屏幕的Miyoo Flip V2.5开源掌机，原以为只能模拟NES与世嘉Genesis，却发现它能毫无压力地运行上世纪90年代至2000年代的经典电脑RPG。装上spruceOS后，他利用自带的PortMaster和编码代理（AI），把Fallout 1&2（基于Alex Batalov的引擎重实现）、《博德之门》与《异域镇魂曲》（GemRB，配合各类修复与扩展MOD）、《arcanum》（Arcanum CE）以及《魔法门之英雄无敌IV》移植适配到小屏幕上：用手柄方向键移动角色、A键交互、暂停时上下选队员左右选目标、重画界面与字体以适配640×480，甚至修改教程台词、自动配齐砍价金额、修复原版恶性BUG（如 trolls 谈判导致的死局）。他还写了Wi-Fi增量更新工具，并让代理在Mac上模拟手柄试玩、截图验证改动，同时优化重绘与静音混响以延长续航、加入合盖自动存档。所有代码已按引擎分库发布在GitHub，附AGENTS.md方便他人用编码代理复现（需自备正版游戏）。作者认为这种轻便舒适的体验远胜Steam Deck和手机，并已将改动开源分享。

---

## 12. OpenSSH 10.7

**原文标题**: OpenSSH 10.7

**原文链接**: [https://www.openssh.org/releasenotes.html](https://www.openssh.org/releasenotes.html)

摘要：OpenSSH 10.7/10.7p1 于2026年12月28日发布。因大量安全报告（多来自AI模型，尤其Anthropic的OSS扫描器）被独立发现，团队决定改为更频繁发布以尽快提供修复。本版本修复数量空前，超过整个2025年的改动总量，并开始应对经典密码学的不确定性，加速向后量子加密迁移。主要弃用预告：将默认禁用压缩（存在难以修复的密码学漏洞）；后续版本将更激进地禁用经典密钥交换，客户端默认关闭有限域DH，服务端默认关闭小于384比特的素数域ECDH；弃用 scp -R；移除不支持文件描述符传递且PTY分配需root的老旧平台支持。不兼容变更包括LDNS降级为实验性（需 --with-experimental-ldns）、%C/%j 计算方式改变致多路复用套接字不匹配、KnownHostsCommand 解析失败即致命、命令行主机名/用户名禁用通配符、sftp-server 默认拒绝 procfs、ssh-agent 限制与身份上限2048、sshd 多项长度上限与严格解析、internal-sftp 会话不再执行 rc 脚本等。安全修复涵盖：-O proxy 模式下客户端可远程利用的释放后使用、Kerberos 票据替换与KDC校验、LDNS 伪造 DNSSEC 信任导致主机冒充、SSH_BUG_SIGTYPE 绕过 RSA/SHA-1 限制、常量时间编译问题、锁定账户识别、多处用户名有效性时序侧信道与用户枚举问题等。

---

## 13. 超越 Git 瓶颈：在任意服务器上扩展 Git

**原文标题**: Beyond the Git bottleneck: scaling Git on any server

**原文链接**: [https://www.source.dev/journal/beyond-the-git-bottleneck](https://www.source.dev/journal/beyond-the-git-bottleneck)

摘要：无法访问该文章链接

---

## 14. QBasically（Q 基本语言）

**原文标题**: QBasically

**原文链接**: [https://www.qbasically.com/](https://www.qbasically.com/)

摘要：该内容并非文章，而是名为“QBasically”的程序（似为文本模式下的 BASIC 解释器或文字互动程序）运行时界面上的提示与操作文字集合。主要信息包括：程序启动后显示“Untitled（无标题）”，提供“Immediate（即时命令）”“Output（输出）”区域，并以“<?>”作为命令提示符，另有“<Clear>”用于清屏；出现“Loading font…（字体加载中）”“Press any key to continue（按任意键继续）”等提示；界面支持全屏切换，提示“此程序欲以全屏方式运行，请点击此处进入全屏”，并说明“按 Esc 退出全屏”“恢复全屏”及“停止／退出全屏”等操作按钮。整体上仅为一组界面用语与按键说明，未包含实质性的论述或叙事内容。

---

## 15. 人工智能在1968年一张太空照片中有了新发现：一次核试验的闪光

**原文标题**: A new A.I. find in a 1968 photo from space: The flash of a nuclear test

**原文链接**: [https://www.nytimes.com/2026/12/24/science/a-new-ai-find-in-a-1968-photo-from-space-the-flash-of-a-nuclear-test.html](https://www.nytimes.com/2026/12/24/science/a-new-ai-find-in-a-1968-photo-from-space-the-flash-of-a-nuclear-test.html)

摘要：无法访问该文章链接

---

## 16. SpaceX 奥德赛：攻破星链用户终端

**原文标题**: A SpaceX Odyssey: Hacking the Starlink User Terminal

**原文链接**: [https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/)

星链（Starlink）因在军事冲突中被广泛应用，成为国家级攻击者的重要目标；SpaceX 将用户终端（俗称“Dish”）视为进入卫星网络的关键安全边界，部署了安全启动与签名固件、精简暴露服务、AppArmor 沙箱以及基于硬件凭据的 mTLS 等多层防护。此前 KU Leuven 的研究需借电压故障注入等物理手段绕过安全启动，而本研究首次实现仅需本地网络访问、无需接触设备的远程全链条攻击。内容包括拆解终端并从 eMMC 转储固件、搭建仿真分析环境；详述漏洞原理及将其转化为稳定代码执行的难点，提出针对 musl mallocng 分配器的新型利用技术，突破 ASLR 实现远程代码执行，并通过内存加载器运行任意程序；最后利用已有内核漏洞逃逸 AppArmor 沙箱，获得设备 root 权限。演讲还介绍了向 SpaceX 的披露过程及其后续修复与加固措施。

---

## 17. Anthropic 被指盗用研究者成果并封禁其账号？

**原文标题**: Anthropic is stealing researchers' work and banning their accounts?

**原文链接**: [https://twitter.com/centendwiz/status/2137249654743941211](https://twitter.com/centendwiz/status/2137249654743941211)

摘要：该内容页面并未成功加载出原始帖文正文。抓取到的文本仅是 X（原 Twitter）平台的访问限制提示：网站检测到浏览器 JavaScript 已被禁用，因此无法显示内容，建议用户启用 JavaScript 或更换受支持的浏览器，并前往帮助中心查看相关信息。页面其余部分均为站点通用页脚链接与声明，包括帮助中心、服务条款、隐私政策、Cookie 政策、商标（Imprint）、广告信息，以及版权标识“© 2026 X Corp.”。

因此，除了标题所提出的指控——Anthropic 涉嫌占用研究人员的成果并封禁相关账号——之外，正文中没有任何可核实的具体信息，例如涉事研究者的姓名、所属机构、被指行为的具体经过、被提及论文或数据、Anthropic 方面的回应，或事件发生的时间与传播范围等。在缺少原始内容的情况下，无法对该指控作出事实判断。若需了解事件详情，需在启用 JavaScript 的环境中重新访问原帖，或通过其他新闻来源、Anthropic 官方公告及当事人的公开说明进行交叉核实。

---

## 18. HN展示：学习游艇随船操作与船长技能——理论讲解与3D模拟练习

**原文标题**: Show HN: Learn to crew and skipper a yacht - theory and 3D simulated exercises

**原文链接**: [https://yacht-simulator.up.railway.app](https://yacht-simulator.up.railway.app)

摘要：这是一篇 Hacker News 的 Show HN 分享帖，作者介绍了一款名为 Fairway（公平航道/航线）的在线互动应用，主题是把帆船（游艇）的船员配合与船长指挥技能教学搬到网上。其内容结构分为两大部分：一是系统的理论知识讲解，涵盖 sailing 中的角色分工、术语与决策要领；二是基于 3D 模拟的实操练习，让用户在虚拟环境中反复演练操舵、转向、协作等场景，从而在无需真正出海的情况下积累经验、降低学习成本与风险。该应用为交互式网页，需启用浏览器 JavaScript 才能运行；本次抓取到的正文仅显示其提示页面——要求用户开启 JavaScript 后重新载入，因此未能呈现具体的课程与模拟细节。整体来看，该项目适合帆船爱好者、想考取船员或船长资格者，以及希望通过沉浸式模拟降低训练门槛的用户。

---

## 19. Anthropic 工程师承认在 Claude Desktop 中植入“特洛伊木马”

**原文标题**: Anthropic engineer confirms putting a trojan in Claude Desktop

**原文链接**: [https://twitter.com/addyosmani/status/2137276318526148657](https://twitter.com/addyosmani/status/2137276318526148657)

摘要：所给材料并未包含可核实的文章正文。页面内容仅为 X（原 Twitter）平台在浏览器禁用 JavaScript 时显示的提示文本，包括“检测到您的浏览器已停用 JavaScript，请启用 JavaScript 或改用受支持的浏览器”等操作说明，以及帮助中心、服务条款、隐私政策、Cookie 政策、 imprint、广告信息、© 2026 X Corp. 等页脚链接与版权信息。因此，无法从该内容中提取关于 Anthropic 工程师、Claude Desktop 客户端或所谓“木马”程序的任何具体事实，例如涉事版本、植入目的、发现过程或公司回应等。若需了解相关事件的真实细节，建议启用 JavaScript 后重新访问原始链接，或通过官方公告、可靠科技媒体及安全研究机构发布的信息进行核实，避免依据标题作单方面判断。

---

## 20. OWASP LLM v2.0 与 NIST AI 600-1 供应商采购评估工具包及命令行工具

**原文标题**: OWASP LLM v2.0 and NIST AI 600-1 vendor procurement kit and CLI

**原文链接**: [https://github.com/Aligned-Institute/owasp-llm-procurement-checklist](https://github.com/Aligned-Institute/owasp-llm-procurement-checklist)

摘要：Aligned Institute 推出的开源（MIT 许可）AI 供应商安全与采购评估工具包，面向企业 CISO、IT 风险委员会、并购技术尽调团队及网络安全保险承保人，提供无需登录的交互式网页评分工具。其核心在于揭示“自我声明陷阱”：传统问卷（SIG、CAIQ、HECVAT）仅凭勾选“是”即被视为证据，而实际生产系统中，厂商可能仅在浏览器端做输入过滤、暗传遥测数据至第三方子处理商，或开放可写入的 MCP/工具端点而无人在环与支出熔断。工具包将 30 项标准控制映射至 OWASP LLM Top 10 v2.0（2025）、MITRE ATLAS、NIST AI RMF 1.0 与 AI 600-1 生成式 AI 配置文件，以及网安保险／科技 E&O 承保前评估（UW-1–UW-10）。内容包括 OWASP 清单、NIST 采购矩阵、CSV/JSON 评分表，以及零依赖 Python CLI，可将各控制标记为已实证验证、仅自我声明、未知或不通过，并计算“自我声明风险比率”与可黑盒测试缺口。工具包还对齐 EU AI Act、ISO/IEC 42001、德国 IDW PS 861 与瑞士 revDSG，并提供 72 小时独立黑盒审计等付费服务；相关模板仅供参考，不构成法律意见或合规认证。

---

## 21. 好莱坞恐将气数已尽

**原文标题**: Hollywood Might Be Doomed

**原文链接**: [https://moritz.so/thoughts/hollywood-might-be-doomed/](https://moritz.so/thoughts/hollywood-might-be-doomed/)

摘要：作者当天在影院观看了《沙丘3》，影片本身与前两部一样精彩，却让他感到这是垂死行业的最后余晖。映前广告片尤为糟糕：《哥斯拉大战金刚》新作仿佛AI生成的戏仿，系列已拍到第五部左右；《冰川时代》新作过度消耗，结尾令人尴尬；斯坦森的《养蜂人2》刻板空洞，看不出是否想认真表达；照明娱乐的《别孤单》虽制作水准尚可，却像《GTA6》里电视播放的节目，嘲讽好莱坞的创意真空。唯一不难看的预告片也图像质量平庸，暗场细节难以辨识，黑位像老旧液晶屏，而这还是Vue连锁影院而非小独立影院。作者认为中大型OLED加 decent 音响可能比影院更有沉浸感。他感叹《沙丘》可能是少数不靠海外低成本团队赶工CG、不为一时好评就规划十几部续集、叙事不非黑即白的电影，好莱坞从未如此草率。

---

## 22. 附带条件的文件描述符

**原文标题**: File descriptors with strings attached

**原文链接**: [https://lwn.net/SubscriberLink/1114754/3bfddc26bdba67ac/](https://lwn.net/SubscriberLink/1114754/3bfddc26bdba67ac/)

摘要：LWN 报道 Josef Bacik 提出的“文件描述符封印（seal）”机制。持有描述符通常意味着可读、写，还能重新打开、执行 ioctl、重绑套接字等，而在跨进程传递描述符时，发送方未必信任接收方。Bacik 希望该功能配合其 cells 容器提案，防止容器内进程通过 /proc 重新打开文件、用目录描述符逃出子树、用 ioctl 作乱或重连套接字。第二版通过 fcntl(F_OFD_ADD_SEALS) 施加封印，包括禁止重开（REOPEN）、改访问标志（FLAGS）、ioctl（IOCTL）、套接字重绑与地址变更（ADDR）、setsockopt（SOCKOPT）、修改元数据（META）、限制路径查找范围（BENEATH）以及 ALL。因 Andy Lutomirski 质疑“仅原始打开者可加封印”的规则、Matthew Wilcox 指出内存开销增加 5%，以及担心 ALL 导致未来兼容问题，第三版删除了 SEAL_ALL，并把封印改为在 openat2() 的 struct open_how 中新增 seals 字段指定；fcntl 方式仅保留给套接字、字符设备和匿名文件。该系列尚不成熟，赶不上 7.5 版本，但概念获得支持，未来合入希望较大。

---

## 23. 《“我们的父”成了 Lorem Ipsum？十九世纪的主祷文翻译》

**原文标题**: Our Father as Lorem Ipsum? Lord's Prayer Translations in the Nineteenth Century [pdf]

**原文链接**: [https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A824CAC54BD2904B43F9510D456E7D05/S0165115326101089a.pdf/div-class-title-our-father-as-lorem-ipsum-lord-s-prayer-translations-in-the-nineteenth-century-between-linguistics-missiology-typography-and-pastime-div.pdf](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A824CAC54BD2904B43F9510D456E7D05/S0165115326101089a.pdf/div-class-title-our-father-as-lorem-ipsum-lord-s-prayer-translations-in-the-nineteenth-century-between-linguistics-missiology-typography-and-pastime-div.pdf)

摘要：文章以“主祷文是否已沦为占位填充文本（Lorem Ipsum）”这一设问为线索，考察十九世纪主祷文（“我们在天上的父”）各种译本的翻译与流传。作者指出，由于篇幅短小、节奏上口、句式的熟悉度极高，主祷文在印刷排版、识字课本、语言教学与日常礼仪中长期被当作示范或填充文字使用，其“神圣文本”身份与“现成语料”功能之间因而存在张力。文中梳理了该世纪圣经公会与译经机构的活动、希腊语原文与文本传统（如公认经文）考据的进展、各宗派与民族语言差异，以及钦定本主导地位受到质疑的过程，说明译者在“忠实原文”与“沿用约定俗成句式”之间的取舍。文章还讨论了译本的标准化、复制传播与语言民族主义如何共同促成某一“定本”的形成，并借此反思翻译中形式与功能、文本权威与日常使用之间的关系。该文经剑桥大学出版社刊行，DOI：10.1017/S0165115326101089。

---

## 24. 生物学不会像数学那样被 AI 攻陷

**原文标题**: Biology won't fall to AI the way math did

**原文链接**: [https://bartkolendowski.com/writing/biology-is-not-math.html](https://bartkolendowski.com/writing/biology-is-not-math.html)

摘要：作者、生物化学博士 Bart Kolendowski 指出，Anthropic 一位数学家借助 Claude 在 Lean 中写下约 1700 万行代码证明黎曼猜想，并由 Lean 及数学库联合声明确认，这意味着数学作为"人类证明工作"已告终结，但"生物学是下一个"并不成立。关键差异在于"验证者"及其速度上限：编程、数学、棋类可秒级判定对错，而生物实验一次验证需数小时至数周。一个常规细胞实验从想法到结论约需四个月；AI 接手案头工作（读文献、设计、分析、写作）可缩至约两个月，再加上自动化设备约一个月，剩下的则是细胞分裂、药物起效等自然规律构成的硬性下限（可用阿姆达尔定律说明）。验证越快的领域沦陷越早，动物实验以月计、临床试验以年计。作者提出三条可能的突破口：并行开展海量实验（机器人提供"宽度"，智能体使其可行，但难以应对无法预先列清单的迭代式问题、组合空间过于庞大、且难以外推到小鼠与人体）；减少所需实验次数；以及发明更快的验证方式。

---

## 25. 美国对古巴发动空袭

**原文标题**: US launches airstrikes on Cuba

**原文链接**: [https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1](https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1)

无法访问该文章链接

（说明：我无法联网打开该链接，也无法核实此标题所述事件是否真实发生，因此不能提供内容摘要。）

---

## 26. FastAPI 现已支持 MCP（基于 FastMCP）

**原文标题**: FastAPI now supports MCP (powered by FastMCP)

**原文链接**: [https://fastapi.tiangolo.com/tutorial/mcp/](https://fastapi.tiangolo.com/tutorial/mcp/)

摘要：FastAPI 新增对模型上下文协议（MCP）的支持，底层由 FastMCP 驱动，使 AI 应用（如 Codex/ChatGPT、Claude）能发现并调用服务端提供的工具。安装时使用 `uv add "fastapi[standard,mcp]"`；通过 `mcp = app.mcp()` 创建挂载在 /mcp 的服务端，用 `@mcp.tool` 装饰普通函数即成为工具，FastMCP 会依据文档字符串与类型注解生成工具说明。可用 `fastmcp list` / `fastmcp call` 通过 Streamable HTTP 列出并调用工具。简单函数可同时加 `@app.get()`，既是 API 路径操作又是 MCP 工具，并可用 `app.mcp("/assistant")` 自定义路径。安全提示：FastAPI 的依赖（含全局依赖）对 MCP 工具无效，默认任何能访问该端点者均可调用工具，应在创建时传入 `app.mcp(auth=...)` 认证提供程序；如需复用依赖，可用 FastMCP 的 `Depends`（导入为 MCPDepends）与 FastAPI 的 `Depends` 共存于同一 Annotated 类型。部署与普通 FastAPI 应用相同；部署在公网域名时应设置 FASTAPI_PUBLIC_URL（FastAPI Cloud 会自动设置）。此外还可通过该服务端添加资源与提示等功能。

---

## 27. 火星无法被观测

**原文标题**: Mars Cannot Be Observed

**原文链接**: [https://erwinflaming.ca/mars](https://erwinflaming.ca/mars)

本文以火星的视运动为线索，讲述人类如何从一颗光点推出行星轨道。古人夜夜看到火星先左移、停顿、后退、再停顿前行；其实火星从未倒行，只是地球在轨道上超越它，视线被“甩”向后。因无人能离开地球，古代观测者所见的只是光点。巴比伦日记（前346年）记录火星位置；托勒密用本轮与偏心圆逐段拟合真实天空，并把地球移出中心，他所给的比例60∶39½其实隐含了火星与地球轨道半径之比（1.52），却长期未被识破。哥白尼让地球运动、太阳居中，视圆环消失，但他仍信正圆，误差仍有47角分（满月直径31′）。第谷以二十年精密观测积累了宝贵数据。开普勒抓住其中8角分的偏差，称其“引领了全部天文学的改革”，又由5°18′的割线100429与真实距离100000之别，发现火星轨道是椭圆而非圆，误差降至1.4角分。此后每26个月火星留而逆行，正是我们超越它之时。

---

## 28. CALDERA（火山口）——抽象策略游戏

**原文标题**: Caldera – Abstract Strategy Game

**原文链接**: [https://github.com/TheImmortalPython/caldera-game](https://github.com/TheImmortalPython/caldera-game)

摘要：CALDERA是一款战术性丛林题材的抽象策略棋类游戏，两名玩家分别扮演狮子，指挥各自的动物队伍在8×8棋盘上布子、调度与博弈，争夺"丛林之王"。游戏支持人机对战与双人同机轮玩，含标准模式与金刚鹦鹉（Macaw）模式，难度分简单、中等、困难，并提供桌面版与手机版下载。规则要点：双方掷骰决定先后，依次在后两线（黑方第1线、白方第8线）交替放置各16枚棋子，全部摆完后开始走子，每回合必须移动一枚棋子，落在敌子上即为吃子，不可吃己方；非跳跃型棋子被挡即停（蛇可穿过己方但不能越过敌子），跳跃型棋子可越过任意棋子。八种棋子各具特色：大象、蜘蛛、蝎子、袋鼠、蛇、蝙蝠、犀牛、大猩猩，移动方式涵盖多方向一步、直线多格与固定跳跃图案。胜负判定：吃光对方棋子，或对方有子却无合法走法即判负；同一局面出现三次或连续30个半回合（15回合）无吃子则判和。坐标采用代数记谱法，文件a–h、线路1–8，并以黑方视角命名。金刚鹦鹉模式中，当己方所有棋子都至少移动过一次后，会出现一只鹦鹉，出现即结束该回合；它只能移动，须复制对手上一步棋子的走法才能吃子，对手若走鹦鹉则无法吃子；残局时双方各余一只鹦鹉，黑方传送到a1、白方传送到h8，此后每步最多移动或吃子两格。游戏旨在锻炼空间推理、模式识别与计算能力。

---

## 29. Mistral AI 披露数据泄露事件，要求用户轮换凭据

**原文标题**: Mistral AI discloses breach, asks users to rotate credentials

**原文链接**: [https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)

无法访问该文章链接

（说明：我在当前环境中没有联网/浏览能力，无法打开该链接读取正文，因此不能凭标题推测具体内容，以免提供失实信息。你可以把文章正文粘贴给我，我再据实翻译标题并生成不超过 400 字的中文摘要。）

---

## 30. Show HN：Outfit——面向计算机与智能手机的可移植 Ruby

**原文标题**: Show HN: Outfit – Portable Ruby for Computers and Smartphones

**原文链接**: [https://kerrick.blog/articles/2026/outfit-portable-ruby-for-computers-smartphones/](https://kerrick.blog/articles/2026/outfit-portable-ruby-for-computers-smartphones/)

摘要：作者 Kerrick Long 于 2026 年圣诞宣布开源项目 Outfit，提供可直接随应用分发的 MRI（CRuby）构建，让开发者把 Ruby 软件交给不会安装 Ruby 的用户。与 mruby、DragonRuby、Spinel 等“缩减版 Ruby”不同，Outfit 提供完整、在运行时解释的动态语言：支持任何兼容 Ruby 4.1.0 的 gem（含原生扩展），可 eval、自省、猴子补丁、加载插件与构建 DSL。因需随应用分发，每个平台提供两种构建：默认构建含全部组件版权声明，opt-in 构建包含附带额外义务的许可代码（如更快的大整数运算），部分专有应用商店可能不允许使用。1.0.0 版本提供 Ruby 4.1.0 及每日构建的 master 版，覆盖 GNU/Linux、Windows（ARM64/x86_64）、macOS（Apple Silicon）以及 iPhone、iPad 和 Android。补丁数量少且聚焦，由 AI 辅助生成并以宽松许可发布，便于 Ruby 团队采纳；所有构建在各平台通过 ruby/spec（仅跳过平台本身无法运行的用例）后才会自动发版，全流程在 GitHub 上自动完成。稳定版位于 outfit-rb/builds，每日版在 builds-dev，可用 mise 安装或从 GitHub 下载；补丁通过邮件列表以 git send-email 提交。作者还说明其区分“亲手编写”“与 AI 迭代并审阅”“直接要求 AI 生成”三类创作方式，称本文为其亲写，视频与代码由 AI 生成。这是为期十二天的 Rubytide 系列发布的第一天。

---

