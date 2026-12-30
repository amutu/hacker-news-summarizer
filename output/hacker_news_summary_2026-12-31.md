# Hacker News 热门文章摘要 (2026-12-31)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Ladybird 现已支持 Windows

**原文标题**: Ladybird is now available for Windows

**原文链接**: [https://ladybird.org/posts/windows-alpha/](https://ladybird.org/posts/windows-alpha/)

摘要：Ladybird 浏览器宣布其 alpha 版本正式登陆 Windows 平台，用户自 2026.53.0 版本起即可下载体验。该版本原本计划更晚推出，因用户呼声强烈而提前实现。这是原生 Windows 构建，与 macOS、Linux 版采用相同引擎：使用 Direct3D 渲染页面、GPU 解码视频、以沙箱方式运行网页内容，并集成拼写检查、媒体控制等 Windows 服务，还支持自动下载与安装更新，目前仅支持 x64 架构的电脑。作者表示 Windows 版是三个平台中最年轻的，可能存在其他平台没有的漏洞，鼓励用户通过浏览器内置功能报告网站故障，或在崩溃后查看并选择是否提交崩溃报告。首月 alpha 收到的报告已帮助团队修复了不少问题。作者同时强调 alpha 版本不提供任何安全性承诺，欢迎报告安全漏洞。最后感谢赞助者、捐赠者以及所有参与测试和反馈的用户。

---

## 2. 大语言模型如何工作：直观图解指南

**原文标题**: How LLMs work, an intuitive and visual guide

**原文链接**: [https://www.jonathanlhuang.com/llms/](https://www.jonathanlhuang.com/llms/)

文章以"法国首都是"为例讲解 LLM 原理。先介绍二元语法模型：用词表构建查表式概率矩阵，按当前词采样下一个词，再自回归地逐词生成直至结束符。其缺陷是只依赖当前词，无法区分"法国"与"德国"；若扩大回溯窗口，表规模呈指数增长，且长序列常因未被见过而全为零。Transformer 类 LLM 则为每个输入动态生成概率表：先分词得到 token ID，再查嵌入矩阵 WE 映射为向量；随后逐层送入 transformer 层，每层包含注意力（在 token 间传递信息）与 MLP（token 内部独立加工），二者输出经残差连接累加进残差流，使前面层算出的信息可被后面层复用。注意力部分为每个 token 分配查询向量与键向量（由输入 X 分别乘 W_Q、W_K 得到），用点积 QKᵀ 一次性算出注意力分数矩阵，决定各 token 该从哪些 token 取多少信息；此外还通过 RoPE 对查询与键逐对维度做旋转，使模型能感知词序与相对位置。

---

## 3. 密码学界的“主角症候群”问题

**原文标题**: Cryptography's Main-Character-Syndrome Problem

**原文链接**: [https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html)

Peter Gutmann指出：数据泄露持续攀升（澳新一周164起、荷兰一周逾500起，多为彻底沦陷），而密码学恐慌也在不断制造焦虑：微软所称的“威胁”25年来无人能证明其存在，另一威胁连提出者都承认不实用。2012年DKIM被曝普遍使用弱RSA密钥（低至384位），涉及亚马逊、苹果、PayPal、雅虎等；十四年后仍有约2500家机构使用不足1024位密钥、18家把私钥直接发布在DNS中，却从未有人被攻破，因其保护的目标不值得攻击；后续评测又显示邮件防护机制本身可被伪造绕过，密钥强度无关紧要。正如业内名言“没人因为跑TLS 1.0而被攻破”，攻击者不在乎算法与密钥长度，五十年前的DH+RSA+3DES与AES-SIV、ML-KEM、SLH-DSA同样安全；EUF-CMA之类术语只是密码学家内斗，IETF提案洪流造成信息混乱与“囤厕纸”式恐慌。作者主张把精力转向缓冲区溢出、注入、错误配置、访问控制缺陷等实际漏洞，并戏称应把“恐慌制造者”关进安静房间画画了事。

---

## 4. RSS 是最好的社交媒体网络／平台／协议，理由如下

**原文标题**: RSS is the best social media network/platform/protocol, here's why

**原文链接**: [https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html)

作者认为各类社交网络皆有弊端：其规模相当于全人类的“公共广场”，超出了人类心智所能承受的限度。他以钟表、汽车、互联网为例，说明这些起初象征解放的工具往往变成枷锁——钟表带来效率焦虑，汽车让通勤两小时成了理所当然，并毁掉了宜步行的小镇，而网络与社交媒体把互联的世界切割成六大公司掌控的封地，AI 更在污染文化，大量岗位也被绑在这套体系上。作者自认并非卢德分子，但强调放慢节奏、贴近周围与社区（如骑车下班）更能保持人性。他称 RSS 是“节奏更合理的现代网络”：可通过精简订阅控制信息量，避免无意识刷信息流；读到的多是经过思考的长文，而非碎片热评；默认没有通知，也无法主动“戳”你，想回复就得在自己博客上写一篇，颇有旧时书信的从容。他虽喜爱 Fediverse，但觉得它节奏仍偏快，且自我托管需运行较庞大的服务端软件，而生成 RSS 只需写个小脚本。他打算明年多写文章，并已把 Discord 社群中数人的 RSS 汇总为一个合辑。

---

## 5. 深入USB-C的兔子洞

**原文标题**: Down the USB-C rabbit hole

**原文链接**: [https://chuck.is/usb-c/](https://chuck.is/usb-c/)

作者近期沉迷于“一线走天下”的USB-C设备，却发现不少廉价产品并不合规。他买的杂牌USB-C供电交换机因缺少接口旁两颗5.1kΩ的CC电阻，无法用C to C线取电，只能用A to C线；因不愿奖励偷工减料，他退货后改买符合规范的Cudy与Cable Matters交换机，两款都能用便都留下。其次，规范不允许USB-C母口转USB-A等公头的适配器：USB 3只有一组高速通道，只能单面接线，插反时会回落到USB 2.0的480Mbps。作者的显示器扩展坞因此长期只跑约300Mbps，翻正后升到USB 3速率，产生的射频干扰反而让旁边的2.4GHz无线键盘频繁掉线。其他坑：此类转接可拼成A to A线，两路5V电源互灌可能烧毁端口、充电器甚至主板；USB-C分线器不合规；标称100W的多口充电头每口可能只有65W，接入第二设备时会让第一台短暂断电重新协商；3.2 Gen 2线缆建议不超1米；延长线与耦合器也不合规范。结论：USB-A时代将尽，应全面拥抱USB-C，但必须了解规范与能力上限。

---

## 6. Shrooms.md —— 给你的智能体来点“娱乐迷幻剂”

**原文标题**: Shrooms.md – recreational drugs for your agent

**原文链接**: [https://github.com/xraymemory/shrooms.md](https://github.com/xraymemory/shrooms.md)

摘要：Shrooms.md 是一个开源的趣味工具（MIT 许可），理念是：如果每个 AI 智能体都有一份 SOUL.MD 定义灵魂，那就再给它一份 SHROOMS.MD 来“打开脑洞”。做法是用大量互不相关的随机素材——吠檀多奥义书、潮汐表、水獬、洗碗机说明书、税法、萨福的诗、鸟鸣、笑话、登月等——对上下文进行重新语境化，冲掉思维惯性，激发出非常规的新想法，甚至走向所谓的“自我消解（ego death）”。使用方式：先在一个真实会话结束后、同一窗口内执行，好让智能体有素材可“反刍”；既可以直接让智能体服用 SHROOMS.MD 并跟随其产出，也可作为技能安装（git clone 到 ~/.claude/skills/shrooms），再用 /shrooms 调用，轻量版 /shrooms light 适合任务间隙快速来一次，/shrooms heroic 则可用来清空夜晚。项目引用了 1966 年发表于《Psychological Reports》关于迷幻剂与创造性问题解决的研究作为“参考”。

---

## 7. constantterm/gln 中两个互不相交的黎曼假设证明（无需 Challenge.lean）

**原文标题**: Two disjoint Riemann Hypothesis proofs in constantterm/gln, no Challenge.lean

**原文链接**: [https://massr.net/maths/two-synthetic-rh/](https://massr.net/maths/two-synthetic-rh/)

本文从 Lean 4 仓库 constantterm/gln（commit 9924a353b）中提取并整理出两个完全互不相交、人类可读的黎曼假设证明。二者均不使用经典对偶对或自守 θ 对应，而是由无条件的平面线路对角化下界出发，经超极限构造无限维连续秩 Arakelov 宇宙，在不建造 𝔽1 上概形的前提下获得平方根级素数界。证明 A（548 文件、86,548 行）对每个数域 K 证明 NumberField.riemannHypothesis：+1/4 (mod 1) 线路对角化严格破坏 Buneman 四点树条件，CAT(0) 过滤锥配合 Frobenius 数字交换精确抵消 r log Q 项，导出 Castelnuovo–Severi 型不等式与单边界 e_σ(u)≤Cu，再借 Landau 正性推出 Re(s)>1/2 无零。证明 B（649 文件、89,110 行，与 A 零共享文件）证明 Mathlib 的 _root_.RiemannHypothesis、Hecke Grossencharacter 与 Idelic RH 及素数平方根和：核心是瓦片压缩种子、忠实 Lipschitz 编码、合成曲线上的 Riemann–Roch 截面，以及在权重 h=e^{−pos(z)/2} 处优化的双侧 Bézout 不等式，再经 Landau、Artin 互反与极大极点 Galois 和坍缩清除离线零点。两条证明锥均无 sorry、无自定义公理、无内核绕过，仅用 {propext, Classical.choice, Quot.sound}，并直接落在 Mathlib 标准 zeta 定义（dedekindZeta、_root_.RiemannHypothesis）上，从而绕过 Challenge.lean 的 37,779 行自定义定义审计；作者仍呼吁人工核对形式陈述与标准数学对象是否一致。

---

## 8. 《我与拉斯普京的晚餐》（1924）

**原文标题**: My Dinner with Rasputin (1924)

**原文链接**: [https://longreads.com/2016/05/03/my-dinner-with-rasputin-2/](https://longreads.com/2016/05/03/my-dinner-with-rasputin-2/)

摘要：这是俄裔作家特菲（Teffi，原名娜杰日达·洛赫维茨卡娅）回忆录式随笔，选自《托尔斯泰、拉斯普京及其他人和我》，1924年首刊于巴黎。作者称，见过许多名人，他们如照片的模糊底片般难以留下印象，唯拉斯普京虽只两面之缘，却如细针刻入记忆：半识字的农民、沙皇的顾问、罪人与祷者合一的传奇人物。第一次相遇是在火车上：他穿着粉色粗布罩衫，用西伯利亚口音烦躁地催促“安努什卡”找茶滤、添热水。第二次是赴出版商菲利波夫的晚餐会——经通灵术士伊兹马伊洛夫与作家罗扎诺夫辗转邀约，罗扎诺夫坚持她务必到场，还要穿得“华丽些”，以免拉斯普京认出她是作家（他畏惧文人）。席前她读到友人家壁炉上“此家不谈拉斯普京”的字牌，又遇一位宫廷女官狂热倾诉曾被拉斯普京点名相邀，令她感到这场围绕拉斯普京的歇斯底里与流言（间谍、德俄金钱交易、“黑汽车”）令人道德上反胃。

---

## 9. 终端图形工具包（Terminal Graphics Kit）

**原文标题**: Terminal Graphics Kit

**原文链接**: [https://www.tgk.dev/](https://www.tgk.dev/)

摘要：TGK 是由开源开发者团队 Poimandres（pmnd.rs）推出的终端图形方案，可把像素直接送入终端，本地或经 SSH 均可使用。它提供两种入口：命令行工具 tg 可在 shell 中直接打开图片、图表和网页；Claude Code 插件则让 Claude 在对话中绘制图表、示意图与实时网站预览，支持“对比三种解析器性能并出图”“实时读取 metrics.jsonl 绘制训练损失曲线”等自然语言指令。功能涵盖折线、K 线、桑基图、热力图、词云、日历图、旭日图、仪表盘等，支持 SVG 与动画，在 Retina 屏下清晰渲染，网页预览可热重载。开发方面可用 Rust 库构建全屏可视化应用或文图混合界面，提供 Web（Ladybird 无进程外渲染）与 wgpu 两种后端，可叠加、嵌入或置于文字周围；仅在必要时重绘，空闲时不占 CPU。tgk 自动处理能力探测、raw 模式与输入，异常退出也会恢复终端。适用于 Ghostty、kitty、iTerm2、Rex、cmux、Herd 等现代终端，支持 macOS 与 Linux，MIT 许可、免费开源，可商用。

---

## 10. 节假日期间关闭的网站清单

**原文标题**: A list of websites that are closed for the holidays

**原文链接**: [https://www.adriankrebs.ch/blog/holiday-shutdowns/](https://www.adriankrebs.ch/blog/holiday-shutdowns/)

摘要：该清单收录2026年12月至2027年1月期间，18个国家约140家机构在假日期间关闭或受限的在线服务，原因多为防范网络攻击威胁或从安全事件中恢复；清单实时更新，并在GitHub上开放供公众补充。条目可按国家、类别（公司、政府、金融、教育、地方政府、医疗、研究、非营利等）、状态与起止时间排序筛选，并附关闭原因、来源和截图。典型案例包括：法国国民议会网站因“前所未有规模的网络安全攻击”下线；施普林格·自然主动关停多个系统与平台；捷克内务部与警方因网络攻击断网；iCIMS招聘平台遭未授权访问；瑞士、荷兰、比利时、马耳他、南非等多家银行暂停网银与支付服务；澳洲统计局、Data.gov.au及德国多所高校在假日期间限VPN访问或暂停部分服务；多数站点在1月初至11日间陆续恢复。

---

## 11. Show HN：Strict —— 基于 Tailscale 的点对点 Mac 屏幕共享工具

**原文标题**: Show HN: Strict – Peer-to-peer Mac screen sharing powered by Tailscale

**原文链接**: [https://strict.ai/blog/peer-to-peer-mac-screen-sharing](https://strict.ai/blog/peer-to-peer-mac-screen-sharing)

摘要：Strict 是一款面向 Apple Silicon Mac 的屏幕共享工具，专为管理无头 Mac mini（如 CI 机器）设计，用于处理 Xcode 公证弹窗、钥匙串授权、iOS 模拟器等必须图形界面的场景。作者认为 Apple 自带的 VNC/RFB（5900 端口）在家用与办公网络间延迟高、难以批量自动化，而商业远控又依赖厂商账号、云端中继和按席位收费。由于用户已在 Mac 上部署 Tailscale，团队直接复用了其加密的点对点 WireGuard 通道与密码学身份。技术要点：主机端用 ScreenCaptureKit 采集画面（排除自身窗口），送入硬件 VideoToolbox 编码；握手时查看端声明支持 HEVC 硬件解码，主机优先选用硬件 HEVC，否则回退 H.264 High；开启 RealTime、禁用帧重排、优先编码速度、最大帧延迟为 1，实现零 B 帧延迟；参数集与访问单元从 CMBlockBuffer 一次性拷入自定义二进制帧头，经 TCP 52948 端口传输。查看端零拷贝输出 GPU IOSurface 并由硬件解码，鼠标事件用 24 字节二进制包回传归一化坐标、按键、点击次数与修饰键。安全方面，同属一个 Tailscale 用户的 Mac 连接可自动放行，尾链上其他人需主机确认；配合 Keep-Awake 让 Mac 常醒可用。提供签名版 App 与单行命令 CLI，无需账号。

---

## 12. 未完成过去时：讲述完整故事的艺术

**原文标题**: Past Imperfect: The art of telling the full story

**原文链接**: [https://yalereview.org/article/yiyun-li-past-imperfect](https://yalereview.org/article/yiyun-li-past-imperfect)

摘要：美籍华裔作家李翊云在本文中探讨写作为何、以及如何讲述过去。她认为"为什么"式追问预设了事件可解释、行为须合理化，而解释与合理化对写作有害；她曾刻意抹去第一人称的"我"，如今与之和解，因为写作需要如麻醉般的距离，才能冷静审视素材。她回忆小学三年级：一名转学生因偷窃被老师处以"全班不得交谈"的透明人惩罚，她出于孩子的正义感与之交友，老师却以解除惩罚为条件让女孩与她断交，使她独自成为透明人。她逃学、说谎挨打，后患麻疹隔离四十天，读完九百页《赤脚医生手册》。由此她反思：若只按"主旨"与"关键时刻"讲故事，便如导航般可预测；过去无法只用一般过去时讲清，它带着自身的过去，即"过去完成时"。她在穆拉诺岛看见独自落队的女孩而深受触动；文末回忆老师让她做蜡纸油印、课余玩中式跳棋的片段，暗示过去从未真正结束。

---

## 13. 为什么说哥本哈根是最酷的编织之都

**原文标题**: Why Copenhagen is the coolest place to knit

**原文链接**: [https://www.ft.com/content/6ebd4c64-5dfc-4386-baca-1c495d3d1027](https://www.ft.com/content/6ebd4c64-5dfc-4386-baca-1c495d3d1027)

无法访问该文章链接

---

## 14. ARMing Java: digging into an obscure hardware JVM

**原文标题**: ARMing Java: digging into an obscure hardware JVM

**原文链接**: [https://fractalfir.github.io/generated_html/jazelle.html](https://fractalfir.github.io/generated_html/jazelle.html)

文章之前已经处理过

---

## 15. 破除“猫比蛇反应更快”的神话

**原文标题**: Debunking the cats vs. snakes response time myth

**原文链接**: [https://reptilis.net/2026/12/29/debunking-the-cats-vs-snakes-response-time-myth/](https://reptilis.net/2026/12/29/debunking-the-cats-vs-snakes-response-time-myth/)

网上流传的说法称猫的反应时间为20–70毫秒，是蛇的三倍，因而能轻松戏耍蛇类。作者溯源发现，这一数据出自Ghez与Vicario（1978）针对经训练家猫的神经生理实验：50–70毫秒来自视觉刺激，20毫秒左右来自触须刺激；未经训练的猫潜伏期实为100–300毫秒，与人类（约250毫秒）相当。蛇类超过4200种，仅有十余种有击刺速度数据：球蟒43–48毫秒、加州王蛇49–122毫秒、多种蝮蛇55–64毫秒、鼓腹咝蝮87毫秒，而黑曼巴281毫秒、森王蛇378毫秒，防御性击刺往往更慢更“夸张”。蛇击的加速度可达98–279米/秒²（约10–28倍重力），极快。因此猫与蛇速度大体相当，胜负取决于蛇种、体温、年龄、状态与训练等无数变量。相关视频里猫多是在欺负防卫中的中小型游蛇或去牙的眼镜蛇，部分还是AI伪造。人们偏爱猫，故忽视兽医文献中大量猫被蛇咬伤、被蟒蛇捕食的记录——猫只是中型捕食者，并非顶级掠食者。

---

## 16. 激增的电力投资正在改变全球南方的生活

**原文标题**: Surging electricity investment is transforming life in the global south

**原文链接**: [https://economist.com/business/2026/12/29/surging-electricity-investment-is-transforming-life-in-the-global-south](https://economist.com/business/2026/12/29/surging-electricity-investment-is-transforming-life-in-the-global-south)

无法访问该文章链接

（说明：我无法联网打开该链接，也无法核实文章正文内容，因此不能提供可靠的要点概括。若您将文章正文粘贴过来，我可以立即为您整理中文摘要。）

---

## 17. SpaceX 使用 Anthropic 的 AI 训练 Grok

**原文标题**: SpaceX used Anthropic AI to train Grok

**原文链接**: [https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)

无法访问该文章链接

---

## 18. Why you can't have more than 2,322,868 similarly‐named files in a Windows dir

**原文标题**: Why you can't have more than 2,322,868 similarly‐named files in a Windows dir

**原文链接**: [https://dreamstation.systems/personal/win83names.html](https://dreamstation.systems/personal/win83names.html)

文章之前已经处理过

---

## 19. 终端指纹识别：谎言、天大谎言与 TERM=xterm-256color

**原文标题**: Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color [video]

**原文链接**: [https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color)

摘要：本演讲（40C3，安全与黑客议题，41分钟）指出，终端并未消亡，只是演化：现代终端模拟器叠满了半个世纪以来的兼容性层，同时又加入了超链接、通知、图像渲染等新特性。虽然存在 terminfo 用于查询功能支持，但几乎所有程序都自称 xterm，信息几近失效；而被遗忘的 answerback（应答回传）机制反而是丰富却少有人用的探测途径。演讲者原本只想检测终端是否支持 24 位真彩，结果写出自定义 SSH 服务与一堆启发式判断，发现终端可泄露精确版本、屏幕尺寸、字体、用户名、内核模块、已安装软件等信息，其信任模型远比浏览器“不成熟”。他类比浏览器史上 Panopticlick、Evercookie 与历史嗅探等指纹与追踪技术，指出终端未被大规模利用只因缺乏变现动机，但“SSH 应用”正在出现，Tor 也几乎无助于隐私。历史上终端转义序列曾致代码执行（如 90 年代 PK Safe ANSI 阻止键盘重映射攻击、HD Moore 2003 年论文中的窗口标题命令注入），本次则聚焦信息泄露。作者测试大量终端、提交漏洞并推动修复，却见大量为兼容性而生的旧特性“按设计工作”、新功能缺乏一致威胁模型。结尾提供互动环节，让观众查看并提交自己的数据。

---

## 20. Withings 在压力下撤销封禁 GrapheneOS 的决定

**原文标题**: Withings' reverses banning GrapheneOS after pressure

**原文链接**: [https://support.withings.com/hc/en-us/community/posts/54581480694033](https://support.withings.com/hc/en-us/community/posts/54581480694033)

摘要：Withings 客服代表 Markus 代表公司发布声明称，此前 Withings Android 应用的一次更新加入了强化安全性的改动，导致未通过 Google Play 商店安装应用的用户（如使用 GrapheneOS 等替代安卓系统的用户）无法正常使用设备。Withings 表示，阻止客户使用自家健康设备从来不是公司的本意，并已意识到该改动对使用非官方安卓系统用户造成的影响，因此决定撤销此项变更。应用 27.01 版本将于 1 月 4 日（周一）发布，恢复此前的正常使用方式。公司提醒，与任何更新一样，该版本会分批逐步推送，若当天设备上尚未收到，请耐心等待几天。Withings 就此次造成的不便向用户诚恳致歉，并祝大家新年快乐。

---

## 21. “我想和真人通话”——在加州，这很快将成为一项权利

**原文标题**: 'I'd like to speak to a human.' In California, that will soon be a right

**原文链接**: [https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/)

无法访问该文章链接

---

## 22. 泰坦尼克号沉没之夜的新闻编辑室：一幅罕见的历史图景

**原文标题**: A rare portrait of the newsroom on the night the Titanic sank

**原文链接**: [https://www.nytimes.com/interactive/2026/12/09/world/titanic-sinking-news-coverage-1912.html](https://www.nytimes.com/interactive/2026/12/09/world/titanic-sinking-news-coverage-1912.html)

无法访问该文章链接

---

## 23. Spooky False Sharing at a Distance

**原文标题**: Spooky False Sharing at a Distance

**原文链接**: [https://orlp.net/blog/spooky-false-sharing/](https://orlp.net/blog/spooky-false-sharing/)

文章之前已经处理过

---

## 24. 玛乔丽·赖斯的秘密五边形

**原文标题**: Marjorie Rice’s Secret Pentagons (2017)

**原文链接**: [https://www.quantamagazine.org/marjorie-rices-secret-pentagons-20170711/](https://www.quantamagazine.org/marjorie-rices-secret-pentagons-20170711/)

玛乔丽·赖斯（1922—2017）是美国加州圣迭戈的家庭主妇，7月2日去世，享年94岁。1975年她读到马丁·加德纳在《科学美国人》上关于凸多边形密铺（镶嵌）问题的专栏，当时只学过一年高中数学的她自创一套记号系统，常在厨房台面上悄悄演算，数月内便发现一种新的可密铺凸五边形，此后共找出四种新型密铺凸五边形和近六十种不同镶嵌图案。她把成果寄给加德纳，转交密铺专家施茨奈德验证无误。她所用的思路——考察五边形各角在顶点处拼合的可能情形，从而对角度与边长施加约束——与法国数学家拉奥后来的计算机辅助证明相同；拉奥证明可密铺平面的凸五边形恰有十五类，赖斯发现的四种包含其中。她长期对家人保密，因羞怯拒绝讲学，仅与丈夫出席过一次数学会议；1996年接受纪录片《The Nature of Things》采访，美国数学协会大楼地面展示着她的镶嵌图案，她还创作了埃舍尔风格的画作。软件工程师理查德·詹姆斯、澳大利亚人琼·泰勒等业余爱好者也曾作出重要密铺发现。女儿称她只是“为了发现的乐趣”，但她也很乐意获得认可。因患痴呆症，她生前未能得知这一百年难题已被最终解决。

---

## 25. 铁的意志：铸铁梁潜藏的风险（2005）

**原文标题**: An Iron Will: The Hidden Risks of Cast Iron Beams (2005)

**原文链接**: [https://buildingconservation.com/articles/anironwill/anironwill.htm](https://buildingconservation.com/articles/anironwill/anironwill.htm)

摘要：本文作者、结构工程师克莱夫·理查森指出，19世纪铸铁广泛用于建筑，其抗压性能好、成本低，适合做柱子，但抗拉性能差、材质脆，用于梁时相当危险。为弥补抗拉不足，铸铁梁常在跨中加厚材料，做成 Hog-back（驼背）、鱼腹式或不等翼缘、无上线性翼缘等形式。历史上铸铁梁事故频发：1847年迪河大桥girder坍塌致5死18伤，引发皇家调查；斯韦尔斯统计1824—1869年间 mills、监狱、食堂等多起倒塌；1879年泰桥灾难75人死亡，最终促成 wrought iron 与钢材取代铸铁。布鲁内尔曾反对严苛规则，但忽视铸铁抗拉强度波动及铸造厂用铅、博蒙特蛋（蜂蜡、松香、铁屑、灯黑）掩盖缺陷的欺诈。2002年海德公园花园2号（二级登录建筑）屋顶露台坍塌，即因累计屋面荷载增加、梁与拱形砖穹 interface 腐蚀及被铅填充的铸造缺陷。判别方法多为外观检查：铸铁锈蚀轻微、不能铆接焊接、可有整体式装饰节点、翼缘不等。常见缺陷包括柱座处翼缘断裂、“烧焊”修补失效、被掩盖的铸造缺陷、拉杆断裂与界面腐蚀。切勿迷信“百年无事故即安全”，应委托专业结构评估。

---

## 26. SectorC：一个能塞进 512 字节引导扇区的 C 编译器

**原文标题**: SectorC: A C Compiler that fits in the 512 byte boot sector

**原文链接**: [https://github.com/xorvoid/sectorc](https://github.com/xorvoid/sectorc)

摘要：SectorC 是一个用 x86-16 汇编编写、整体仅占 512 字节引导扇区的 C 编译器，很可能是迄今最小的 C 编译器，项目以 Base64 形式给出其二进制。它支持规模可观的 C 子集：全局变量、函数、if/while 语句、多种运算符、指针解引用、内联机器码、注释等，足以编写真实而有趣的程序，作者展示了绘制移动正弦波动画、向 0xB8000 写字符输出问候、通过 PC 喇叭播放《小星星》等示例。文章给出完整语法（var_decl、func_decl、if/while/asm、赋值与解引用、一元运算、各类二元运算符等，并支持 // 与 /* */ 注释），指出该语法文本有 704 字节，比编译器实现本身还大 38%。运行依赖 nasm 汇编器与 qemu-system-i386 模拟器，通过 build.sh 构建、run.sh 运行源文件，仅在 MacBook M1 上测试过。作者认为它最初看似无用，后来发现适合想探索 x86-16 BIOS 功能与机器模型的人；同类作品还有 SectorForth 与 SectorLisp。

---

## 27. IBM终止其咨询部门多数职位的美国签证担保

**原文标题**: IBM ends U.S. visa sponsorship for most positions in its consulting division

**原文链接**: [https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline)

摘要：本页内容涉及美国就业与移民税务政策的最新动向。IBM宣布停止为其咨询部门（consuting division）绝大多数职位提供美国工作签证担保，反映大型企业收紧对国际员工的招聘与留任支持。同时，美国财政部与国税局（IRS）于2026年12月21日（星期一）发布最终法规，收紧针对移民的税收抵免限制：最多约70万名纳税人可能因此每年失去总额高达26亿美元的联邦税收抵免资格，受限对象包括在美国合法居住并工作的部分移民。这些规定意味着相关人群在报税时可享受的抵免范围被压缩，纳税人需关注自身资格变化。页面另附相关文章链接，供读者进一步了解细则与影响。

---

## 28. Grace：一门能自证代码正确性的系统语言

**原文标题**: Grace: a systems language that proves its own code

**原文链接**: [https://grace.egoist.dev/](https://grace.egoist.dev/)

Grace 是一门自托管系统语言，编译器、运行时与标准库均用 Grace 编写，可为 x86-64、ARM64 与 WebAssembly 生成机器码。基准测试采用 ABBA 交错中位数并校验校验和，对 Rust 1.100 -O3 取得 30 胜 3 平（TOML 14.8×、gzip 6.4×），71k 行自举仅需 574 毫秒，SQLite 快 11.5 倍、PostgreSQL 最高 1.49 倍，自举产物为 8 KiB 原生 ELF，另在 Blood、Clang 对比中多数胜出。特性包括：以差分约束（DBM）追踪整数关系，在生成代码前静态证明数组边界与除数非零；作用域竞技场提供三指令指针碰撞与 O(1) 释放；with 子句声明所需能力做效应检查，并可注入确定性种子复现竞态；封闭纯程序可用 --supercompile 编译期执行并输出仅 142 字节前言的 ELF。std.ui 支持 GTK 4、AppKit 与 WebAssembly+DOM。当前 0.3.9 版，可逐字节复现构建。

---

## 29. Grace：一门能证明自身代码正确的系统编程语言

**原文标题**: Grace: a systems language that proves its own code

**原文链接**: [https://grace.egoist.dev/](https://grace.egoist.dev/)

摘要：Grace 是一门自举的系统语言，编译器、运行时与标准库全部用 Grace 编写，可生成 x86-64、ARM64 与 WebAssembly 代码。它在 34 项运行时与标准库基准中对比 Rust 1.100、Blood 与 Clang 23：30 胜 3 平（无败），toml 解析快 14.8 倍，JSON 快 9.8 倍，gzip 快 6.4 倍；未缓存 -O3 自举编译 7.1 万行仅需 574 毫秒；SQLite 比 Rust 快 11.5 倍；自举生成的原生 ELF 仅 8 KiB。核心特性包括：内置 SQLite、PostgreSQL 与线程标准库；用关系型整数（DBM）在代码生成前静态证明数组下标与除数非零；零开销作用域竞技场内存模型（三指令指针递增、O(1) 作用域重置）；以 with 子句声明能力的代数效果系统，支持确定性重放并发竞态；--supercompile 可把封闭程序在编译期执行并输出 142 字节的 ELF；std.ui 支持 GTK 4、AppKit 与 WebAssembly/DOM 跨平台界面；构建可用 --verify 逐字节比对编译器二进制，保证可复现。

---

## 30. 1700盘1988—1995年锐舞录音磁带被上传至互联网档案馆

**原文标题**: 1700 rave tapes from 1988-1995 uploaded to Internet Archive

**原文链接**: [https://www.reddit.com/r/jungle/comments/1ysho3i/1700_rave_tapes_from_19881995_uploaded_to](https://www.reddit.com/r/jungle/comments/1ysho3i/1700_rave_tapes_from_19881995_uploaded_to)

无法访问该文章链接

---

