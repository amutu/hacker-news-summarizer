# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-31.md)

*最后自动更新时间: 2026-12-31 06:41:55*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 2 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 3 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 4 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 5 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 6 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 7 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 8 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 9 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 10 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 11 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 12 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 13 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 14 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 15 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 16 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 17 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 18 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 19 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 20 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 21 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 22 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 23 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 24 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 25 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 26 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 27 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 28 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 29 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 30 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 31 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 32 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 33 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 34 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 35 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 36 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 37 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 38 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 39 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 40 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 41 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 42 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 43 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 44 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 45 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 46 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 47 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 48 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 49 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 50 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 51 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 52 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 53 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 54 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 55 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 56 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 57 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 58 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 59 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 60 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 61 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 62 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 63 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 64 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 65 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 66 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 67 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 68 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 69 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 70 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 71 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 72 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 73 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 74 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 75 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 76 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 77 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 78 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 79 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 80 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 81 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 82 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 83 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 84 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 85 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 86 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 87 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 88 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 89 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 90 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 91 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 92 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 93 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 94 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 95 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 96 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 97 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 98 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 99 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 100 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 101 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 102 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 103 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 104 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 105 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 106 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 107 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 108 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 109 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 110 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 111 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 112 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 113 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 114 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 115 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 116 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 117 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 118 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 119 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 120 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 121 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 122 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 123 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 124 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 125 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 126 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 127 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 128 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 129 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 130 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 131 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 132 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 133 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 134 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 135 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 136 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 137 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 138 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 139 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 140 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 141 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 142 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 143 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 144 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 145 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 146 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 147 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 148 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 149 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 150 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 151 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 152 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 153 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 154 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 155 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 156 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 157 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 158 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 159 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 160 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 161 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 162 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 163 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 164 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 165 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 166 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 167 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 168 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 169 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 170 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 171 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 172 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 173 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 174 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 175 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 176 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 177 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 178 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 179 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 180 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 181 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 182 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 183 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 184 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 185 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 186 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 187 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 188 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 189 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 190 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 191 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 192 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 193 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 194 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 195 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 196 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 197 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 198 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 199 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 200 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 201 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 202 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 203 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 204 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 205 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 206 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 207 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 208 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 209 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 210 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 211 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 212 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 213 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 214 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 215 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 216 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 217 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 218 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 219 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 220 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 221 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 222 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 223 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 224 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 225 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 226 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 227 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 228 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 229 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 230 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 231 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 232 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 233 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 234 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 235 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 236 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 237 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 238 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 239 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 240 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 241 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 242 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 243 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 244 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 245 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 246 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 247 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 248 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 249 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 250 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 251 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 252 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 253 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 254 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 255 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 256 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 257 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 258 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 259 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 260 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 261 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 262 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 263 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 264 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 265 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 266 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 267 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 268 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 269 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 270 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 271 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 272 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 273 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 274 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 275 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 276 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 277 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 278 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 279 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 280 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 281 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 282 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 283 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 284 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 285 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 286 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 287 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 288 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 289 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 290 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 291 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 292 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 293 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 294 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 295 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 296 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 297 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 298 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 299 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 300 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 301 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 302 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 303 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 304 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 305 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 306 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 307 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 308 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 309 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 310 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 311 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 312 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 313 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 314 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 315 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 316 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 317 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 318 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 319 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 320 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 321 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 322 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 323 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 324 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 325 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 326 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 327 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 328 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 329 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 330 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 331 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 332 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 333 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 334 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 335 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 336 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 337 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 338 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 339 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 340 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 341 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 342 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 343 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 344 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 345 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 346 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 347 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 348 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 349 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 350 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 351 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 352 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 353 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 354 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 355 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 356 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 357 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 358 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 359 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 360 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 361 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 362 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 363 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 364 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 365 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 366 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 367 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 368 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 369 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 370 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 371 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 372 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 373 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 374 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 375 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 376 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 377 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 378 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 379 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 380 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 381 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 382 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 383 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 384 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 385 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 386 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 387 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 388 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 389 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 390 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 391 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 392 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 393 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 394 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 395 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 396 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 397 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 398 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 399 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 400 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 401 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 402 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 403 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 404 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 405 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 406 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 407 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 408 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 409 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 410 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 411 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 412 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 413 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 414 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 415 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 416 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 417 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 418 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 419 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 420 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 421 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 422 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 423 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 424 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 425 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 426 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 427 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 428 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 429 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 430 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 431 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 432 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 433 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 434 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 435 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 436 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 437 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 438 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 439 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 440 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 441 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 442 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 443 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 444 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 445 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 446 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 447 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 448 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 449 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 450 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 451 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 452 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 453 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 454 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 455 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 456 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 457 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 458 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 459 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 460 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 461 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 462 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 463 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 464 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 465 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 466 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 467 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 468 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 469 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 470 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 471 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 472 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 473 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 474 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 475 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 476 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 477 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 478 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 479 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 480 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 481 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 482 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 483 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 484 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 485 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 486 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 487 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 488 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 489 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 490 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 491 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 492 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 493 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 494 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 495 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 496 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 497 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 498 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 499 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 500 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 501 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 502 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 503 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 504 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 505 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 506 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 507 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 508 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 509 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 510 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 511 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 512 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 513 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 514 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 515 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 516 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 517 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 518 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 519 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 520 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 521 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 522 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 523 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 524 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 525 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 526 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 527 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 528 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 529 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 530 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 531 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 532 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 533 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 534 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 535 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 536 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 537 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 538 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 539 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 540 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 541 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 542 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 543 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 544 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 545 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 546 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 547 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 548 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 549 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 550 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 551 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 552 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 553 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 554 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 555 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 556 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 557 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 558 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 559 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 560 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 561 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 562 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 563 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 564 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 565 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 566 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 567 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 568 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 569 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 570 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 571 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 572 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 573 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 574 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 575 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 576 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 577 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 578 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 579 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 580 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 581 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 582 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 583 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 584 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 585 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 586 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 587 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 588 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 589 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 590 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 591 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 592 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 593 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 594 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 595 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 596 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 597 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 598 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 599 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 600 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 601 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 602 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 603 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 604 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 605 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 606 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 607 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 608 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 609 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 610 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 611 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 612 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 613 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 614 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 615 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 616 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 617 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 618 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 619 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 620 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 621 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 622 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 623 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 624 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 625 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 626 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 627 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 628 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 629 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 630 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 631 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 632 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 633 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 634 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 635 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 636 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 637 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 638 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 639 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 640 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 641 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 642 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 643 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 644 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 645 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 646 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 647 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
