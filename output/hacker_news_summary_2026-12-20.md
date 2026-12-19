# Hacker News 热门文章摘要 (2026-12-20)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 盲人眼中的代码是什么样子

**原文标题**: What code looks like when you're blind

**原文链接**: [https://quin.fyi/posts/what-code-looks-like.html](https://quin.fyi/posts/what-code-looks-like.html)

失明程序员自述其编码方式与工具。听：Windows上用NVDA搭配Eloquence（约每分钟910词、音调偏低），Mac上用VoiceOver的Alex；标点朗读设为“部分”，但特意让它读出括号，因为大脑会自动补全其余标点；缩进则由与语音同步播放、随层级升降的音高来提示。想：他在脑中是用盲文“看”代码——字母与数字用英语盲文（EBAE/UEB），数字与运算符用Nemeth的“落下数字”（如⠬表示加号），圆括号、方括号、大括号则采用UEB中带方向指示的括号写法，三套盲文混用却无需有意识转换；他并未使用八点制计算机盲文，推测与幼年即学习盲文读写有关。做：Windows上用Notepad2和xplorer²，Mac上用过TextMate、现用CotEditor，不用自动补全、不在乎语法高亮；靠ripgrep搜出文件名与行号，再Ctrl+G跳转定位调用点。最后他借助NVDA朗读括号确认了文档释放的位置，仍照常发布了这段代码。

---

## 2. 女子冬季出现“类冬眠”状态长达30余年

**原文标题**: Woman experienced 'hibernation-like' state in winter for more than 30 years

**原文链接**: [https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter)

无法访问该文章链接

---

## 3. 城市维基或许能让互联网重新变得有趣

**原文标题**: City Wikis could make the internet kinda fun again

**原文链接**: [https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again)

作者cookmeplox（Jonathan Lee，多年运营RuneScape等游戏维基）呼吁建设"城市维基"。他举2004年UC Davis学生创办的DavisWiki为例：巅峰期约70%市民常访问，约2.5万人（近四分之一人口）参与编辑，积累1.5万个页面，涵盖兴趣社团、公共艺术、植物、坑洞、本地怪谈（如"火鸡Downtown Tom"）乃至线下烧烤与音乐会。相比之下维基百科编辑参与率约2%、RuneScape维基约3%，DavisWiki高出整整一个数量级。作者引Aaron Swartz观点：维基最迷人之处在于补充自己在意却尚未有人写下的冷门知识；而维基百科因知名度与引用标准限制、"好写的都写完了"而陷入停滞。城市遍地皆是此类题材：各类主题地图、地铁窍门、本地乐队、本地传说、餐馆菜单等；而城市子版块、OpenStreetMap、维基步行筛选、单点专题站等替代方案都差一点意思。他估算纽约维基或可容纳150万条目，计划2027年在纽约推进，下月开放所有人编辑，并设Discord征集参与者与其他城市效仿者。他承认当下互联网环境与2004年大不相同，但如今人们更渴望本地、温暖、古怪、有人味的网络。

---

## 4. FLAME：改造版 LAME MP3 编码器

**原文标题**: FLAME: Modified LAME MP3 encoder

**原文链接**: [https://github.com/marcoarment/flame](https://github.com/marcoarment/flame)

FLAME 是 Forecast 对 LAME MP3 编码器的改造版，面向播客优化，输出仍为通用 CBR MP3。主要改动：自动应用 CBR 默认调优（频率截止、掩蔽、瞬态检测、联合立体声、噪声整形、位储存器）、率失真优化、48 帧前瞻动态规划比特分配、精确 Huffman 代价搜索、比例因子表示与 scfsi 共享（默认关闭）、基于音调与掩蔽的感知加权、立体声差通道比特回收、高频能量保持与立体声高频调优；可选神经加权默认关闭。44.1/48 kHz 下按每声道 160 kbps 运行，低于 44.1 kHz 回退标准编码器，VBR/ABR 不变。评测含 271 段素材、3958 次编码，用 ViSQOL、CDPAM、LSD、NMR 衡量：64 kbps 约合 LAME 87 kbps，80 kbps 约合 105 kbps，即 96k 可匹配原 128k 音质，明显优于原版但仍逊于 Opus。速度也更快（128 kbps 立体声 174.8 倍实时）。源码基于 LAME 4.1 beta 1 r7153，提供补丁、构建脚本与库接口，采用 LGPL v2 及后续版本许可。

---

## 5. AI峰会散记

**原文标题**: Notes from atop the A.I. summit

**原文链接**: [https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm](https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm)

摘要：作者Maciej Cegłowski受邀参加康奈尔大学"以社区为中心的AI"思想峰会并致开幕辞。他以1990年代互联网类比当下，指出AI已带来两大根本冲击：一是写作不再是"投入的证明"，曾经依赖文本摩擦的法律、招聘、行政、高等教育等制度正被冲垮；二是"现实证明"消失，伪造的图像、视频、文本将难以分辨。他担心人类可能退回依赖人际担保链的中世纪式信任结构，而非让文本与图像自行取信。对峰会的观察包括：会用AI写代码的开发者与人文社科学者之间存在难以沟通的认知鸿沟；主办方禁谈AGI反而强化了怀疑论；不少人以从未用过AI为荣；学界惯用大数据、监控资本主义等旧框架套解AI，忽视其真正新颖之处；难以接受AI既是泡沫又是颠覆性技术；数据中心成为反AI的象征；亦有派系主张泡沫破裂后借政府救助实现国有化；基层官员已被AI生成的请愿与公函淹没。他亦感慨峰会举办地富丽堂皇，与"剧变"论调难以自洽。文末他感谢组织者的善意交流。

---

## 6. 90岁发明家马特奥·弗洛雷斯：用X光片与手术刀作画

**原文标题**: Mateo Flórez, 90-year-old inventor creating paintings with X-ray and a scalpel

**原文链接**: [https://en.ara.cat/sunday/mateo-florez-the-ninety-year-old-inventor-who-has-gone-viral-with-an-x-ray-and-scalpel_130_5935510.html](https://en.ara.cat/sunday/mateo-florez-the-ninety-year-old-inventor-who-has-gone-viral-with-an-x-ray-and-scalpel_130_5935510.html)

摘要：西班牙巴塞罗那的退休医用电子技师马特奥·弗洛雷斯现年90岁，独创了一种名为"grapel"（由engraving与film合成）的艺术技法——用手术刀在X光片上刮刻白卡纸衬托的胶片，从约一毫米厚的感光层中刮出十七种色调，呈现出建筑、空间与动植物的写实蓝色调图像。他曾在马德里12 de octubre医院工作，因胶片总显黑色而偶然发现此法，1973年完成首幅作品（其妻子家乡埃斯特雷马杜拉Granja de Torrehermosa的莫扎拉布式钟楼）。五十年来他创作了600多件作品，每天投入五六小时，一幅30×40厘米需100至150小时，大型作品如由八张X光片组成的圣家堂耗时一年。他在马德里多家医院授艺，但半世纪无人能完整复制。他从未卖画，只赠出少量，并在Granja de Torrehermosa设立博物馆，现梦想在马德里办200幅以上作品的展览，已向文化和体育部及市政府申请但未获回复。几个月前在孙子阿尔韦托鼓励下开设TikTok、YouTube和Instagram账号，首条视频获18万观看，粉丝遍布西班牙及拉美，使其从无名走向走红。

---

## 7. 绚丽的计算机芯片迪内（纳瓦霍）织毯

**原文标题**: Brilliant computer chip Diné weaving

**原文链接**: [http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html)

摘要：纳瓦霍（迪内）族第四代织者玛丽卢·舒尔茨（Marilou Schultz）以传统纳瓦霍立式织机、羊毛与染料，将半导体芯片图案织入地毯，被视为纳瓦霍织毯的先驱。她1994年受英特尔委托织出 Pentium 处理器织毯（现藏于美国国家画廊，并于圣何塞艺术博物馆“Motherboards”展出至2027年1月10日）；该展探讨女性工作对计算机业的奠基贡献。新作《绚丽的计算机芯片迪内织毯》（约41¾×38英寸）描绘1967年的 LM100 芯片，放大1000倍——它是首款单片电压调节器，大幅简化并降低了电路成本。舒尔茨采用单股细羊毛、苯胺染料呈现艳丽色彩，运用楔形织与锁扣织等技法，黑白线交叠处换用灰线以呈现浅灰效果；耗时数月。作者拆解实物芯片，对照介电层薄膜干涉产生的色彩，说明 NPN 晶体管结构与十二个晶体管的布局，并以天平秤比喻其基准电压、差分对与调节晶体管的工作原理。文章还介绍了模拟电路大师罗伯特·维德拉（Robert Widlar）的天才设计与恶作剧，包括牵羊进公司吃草以省草坪修剪费。

---

## 8. Anthropic 正成为科学自由的重大威胁之一

**原文标题**: Anthropic is becoming one of the greatest threats to scientific freedom

**原文链接**: [https://twitter.com/mark_k/status/2134189805395120497](https://twitter.com/mark_k/status/2134189805395120497)

摘要：本页并无文章正文内容，仅为 X（原 Twitter）平台的错误提示页面。页面显示“JavaScript 不可用”，提示用户当前浏览器的 JavaScript 功能已被禁用，需启用 JavaScript 或改用受支持的浏览器才能继续访问 x.com，并指引用户前往帮助中心查看受支持浏览器列表。页面底部附有该平台的常规链接信息，包括帮助中心、服务条款、隐私政策、Cookie 政策、 imprint（法律信息/备案声明）与广告信息，版权标注为 © 2026 X Corp.。因此，关于“Anthropic 威胁科学自由”这一标题所对应的原始推文或文章内容无法从此页获取，需重新加载可用页面方能了解具体论述与关键信息。

---

## 9. MIT + 禁止 Claude 许可证（MITNC-1.0）

**原文标题**: MIT + NO CLAUDE License (MITNC-1.0)

**原文链接**: [https://github.com/the-shop/mitnc](https://github.com/the-shop/mitnc)

摘要：MITNC-1.0 是一份“对所有人开放、仅排除 Anthropic”的许可：它以 MIT 式条款授权任何人复制、修改、合并、发布、分发、再许可与销售代码、研究、文档、评测基准与数据集等，但明确排除 Anthropic 公司及其关联公司、代其行事的人员、爬虫、训练与评测管线、产品及内部研究模型，保留包括欧盟 DSM 指令第 4(3) 条在内的文本与数据挖掘权利。其背景是 Anthropic 于 2026 年 12 月 18 日宣布，自下一代 Opus 起禁止公众用户开展 LLM 预训练研究（预训练数据、分词器、架构、优化器、扩展规律等），并限制已发布模型的 AI 研发能力，而其内部研究模型不受限。应用步骤：①在仓库根目录放置 LICENSE 并替换版权行（用临时文件避免截断）；②更新元数据，SPDX 标识为 LicenseRef-MITNC-1.0，npm 用“SEE LICENSE IN LICENSE”，Cargo 用 license-file，pyproject 用 license 与 license-files；③可选添加徽章；④可选在自有站点 robots.txt 中屏蔽 ClaudeBot 等爬虫（对 GitHub 托管仓库无效）。注意：因其针对特定主体设限，不符合开放源代码定义第 5 条，故仅为“源码可见”许可，GitHub 会显示为 Other；仅可用于自己拥有版权的作品，不得移除第三方许可声明；本文非法律建议。

---

## 10. 1Password 宣布将停用 Linux 设备：此前的虚假求职面试导致数据泄露

**原文标题**: 1Password to stop using Linux devices after fake job interview led to breach

**原文链接**: [https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662)

摘要：报道的核心信息是，密码管理服务商 1Password 决定今后不再使用 Linux 设备，作出这一决定的直接诱因是一起通过“虚假求职面试”实施的社会工程攻击。攻击者伪装成应聘者，在面试环节中与目标接触，借机获取信任并渗透，最终导致入侵与数据泄露事件发生，暴露出即便技术防护较强，人为环节仍可能被利用。这也提醒企业，招聘流程中的视频面试、简历文件、屏幕共享等都可能成为攻击入口，需加强身份核验、访问控制与设备管理。需要注意的是，所提供的正文内容极为有限，仅出现“Are we human?”一句（疑似网页人机验证提示），并未包含事件经过、涉及范围、补救措施等细节，因此上述要点主要依据标题信息归纳，具体经过有待完整报道补充。

---

## 11. 漏水的抽象：泄漏的抽象定律（2002）

**原文标题**: The law of leaky abstractions (2002)

**原文链接**: [https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/)

Joel 以 TCP 为例说明“泄漏的抽象定律”：底层 IP 不可靠、会丢包乱序损坏，TCP 却能在其上提供可靠传输，就像“好莱坞快车”明知汽车会出事故、迟到、乱序，却保证演员按时、有序、完好抵达。作者由此提出定律：所有非平凡的抽象，或多或少都会漏水。例如二维数组横向与纵向遍历因缺页而性能相差巨大；虚拟内存假装是平坦地址空间，一缺页就暴露；SQL 本该只声明要什么，某些逻辑等价的写法却慢上千倍，还得动用查询计划分析器；NFS/SMB 假装远程文件即本地文件，服务器宕机时 .forward 失效导致邮件被丢弃；C++ 字符串类再完善也无法让 "foo"+"bar" 合法，因为字面量永远是 char*；下雨虽有雨刷、车灯、车顶，仍须防侧滑减速。漏水意味着抽象并未真正简化一切：学 C++ 仍绕不开 char*、指针、Unicode、wchar_t；学 COM 仍要懂 IUnknown、CLSIDs；ASP.NET 隐藏了 HTML 超链接不能提交表单的事实，靠生成 JavaScript，用户禁用脚本即失效。因此代码生成工具能省时却不省学习时间，必须先学手工实现才能应对泄漏。结论：抽象层次越高、能力越强，成为精通的程序员反而越难，这条定律正拖慢我们。

---

## 12. ADHD Simulator

**原文标题**: ADHD Simulator

**原文链接**: [https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html](https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html)

文章之前已经处理过

---

## 13. Precision Clock XL

**原文标题**: Precision Clock XL

**原文链接**: [https://mitxela.com/projects/precision_clock_xl](https://mitxela.com/projects/precision_clock_xl)

文章之前已经处理过

---

## 14. 数字水彩明信片

**原文标题**: Digital Watercolors Postcards

**原文链接**: [https://postcards.olup.me/windward-point](https://postcards.olup.me/windward-point)

摘要：本页内容极为简洁，主体是一幅名为《Windward Point》（向风角）的数字水彩作品，被归入"明信片"系列。除作品名称与"明信片"字样外，页面仅提供"保存""复制图片""分享"三项操作按钮，未附作者介绍、创作说明、尺寸材质等文字信息。由此可知，该页面的核心功能是数字水彩明信片的在线浏览与传播：用户可将图片保存至本地、复制图片或转发至社交平台。"数字水彩"提示作品由电脑绘制或模拟水彩晕染效果，而非传统手绘；"Windward Point"则暗示画面主题可能与海风、岬角、海岸等自然景观相关。整体以视觉展示为主，文字信息有限。

---

## 15. Manifold 开源 Chicane，帮助防御 AI 驱动的攻击

**原文标题**: Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks

**原文链接**: [https://www.manifold.security/blog/chicane-open-source-web-decoy](https://www.manifold.security/blog/chicane-open-source-web-decoy)

Manifold 发布免费开源工具 Chicane（Apache 2.0 许可，可从 GitHub 获取），部署在网站或 API 前端，用于抵御 AI 驱动的自动化攻击。它以独立反向代理方式运行，也可配合 Envoy 或 NGINX、Traefik 的前向认证使用，按 YAML 规则检查每个请求；命中诱饵规则时，由 Chicane 直接返回含虚构记录的假页面或唯一假密钥，请求不会进入真实应用，但团队能看到智能体读过什么、想修改什么。假密钥若被再次使用，可追溯到最初获取它的会话。上线顺序为观察、影子、验证：先确认规则不会误伤合法客户端（包括自家监控工具），再核对模拟改动确实未写入应用日志。

背景是 AI 智能体能并行探测站点，把服务器的拒绝响应或“保存成功”当作下一步线索；去年 12 月马里兰州失业金门户因 AI 攻击被迫下线，州长宣布进入紧急状态。实验环节，用开源渗透测试工具 Strix 测试两种模型：仅记录日志时两者均攻破站点，开启诱饵后均失败；到达站点的请求数从 4707 降至 27（Claude Mythos 5.2），从 288 降至 120（GLM 5.3）。七天真实流量中共检查 177,019 个请求，记录 701 次诱饵命中，多为常规扫描。另有可选 AI 评审仅在后台记录判断，不影响放行。官方征集使用虚构数据的可复现案例。

---

## 16. 低科技网页环目录

**原文标题**: Low Tech Webring Directory

**原文链接**: [https://emreed.net/LowTech_Directory](https://emreed.net/LowTech_Directory)

摘要：本页是“LOW TECH WEBRING（低科技网页环）”的站点目录，由 Em 创建，收录上百个个人主页，聚焦低科技理念、小型游戏工具与 Web 1.0 式的朴素创造精神。作者自述其灵感来自 Olia Lialina 对 GeoCities 社区的记录、Kris De Decker 的《LOW←TECH 杂志》，以及自身的互联网童年记忆。文中引用 Kris De Decker 的观点：当代网页耗能高、弹窗与追踪打扰用户，令人失去阅读兴趣，我们应多做加载快、清爽、只呈现内容本身的网站。目录以表格列出序号、网址、站长与简介，包括 neocities 个人站、bitsy 小游戏、demoscene、像素素材存档、自由软件与复古计算博客等。内容规则要求：首页不得出现未标注的 18 禁内容，禁止仇恨言论。加入方式为发邮件附上网址与希望展示的名字，作者回传横幅代码。网页环自 2020 年 10 月起由 Onionring 驱动，简化维护；2021 年 4 月因规模扩大暂停新增；2025 年宣布正式退役、不再更新，但欢迎继续浏览链接并保留横幅作为历史记录。

---

## 17. 车牌识别摄像头涉嫌违反宾夕法尼亚州反监控法规

**原文标题**: License plate cameras appear to violate Pennsylvania law against surveillance

**原文链接**: [https://www.mcall.com/2026/12/17/get-the-flock-out-license-plate-cameras-appear-to-violate-pa-law-against-surveillance/](https://www.mcall.com/2026/12/17/get-the-flock-out-license-plate-cameras-appear-to-violate-pa-law-against-surveillance/)

摘要：宾州已安装逾4000台自动车牌识别摄像头（如Flock Safety），但州议会至今未立法规范。法律专家认为，这些设备可能违反1990年修订的《犯罪历史记录信息法》（CHRIA）——该修正案要求警方在将“情报信息”存入数据库前须有犯罪（轻罪以上）的合理怀疑。州法对“情报信息”定义宽泛，涵盖个人习惯、行踪等。Lower Paxton Township每月新增约300万条记录、库存逾2700万条，并保留91天；该镇政府曾以“情报信息”为由拒绝公开记者车辆数据，警方近一年间进行约2万次“情报”查询。电子前哨基金会律师Femia、法学教授Ormerod及 Cumberland郡地方检察官候选人Toomey（承诺不起诉以该类数据为证据的案件）均质疑其合法性；警方则以破案、寻人为由支持。数据滥用案例已逾百起，多涉跟踪前伴侣。总检察长办公室拒绝置评。

---

## 18. Lisperati 1000 掌上电脑 DIY 制作指南（2021）

**原文标题**: Lisperati 1000 DIY handheld computer (2021)

**原文链接**: [https://github.com/drcode/lisperati-1000-diy](https://github.com/drcode/lisperati-1000-diy)

摘要：本文由 Lisperati 公司 CEO Conrad Barski 免费发布，教授如何自制 Lisperati 1000 掌上电脑（另有成品铝壳版可加入邮件列表购买）。机箱为 3D 打印件，机身最长 247mm，可斜打或在 Ender V2 上竖打，需加支撑；建议用 PETG 或 ABS，PLA 易变形甚至高温熔化。键盘采用 Vortex Core 的键帽、轴体与 PCB，拆下键帽后用 M2x8 螺丝固定（机箱无螺纹）。电池为两节 18650 并联，必须严格均衡以防起火，作者声明不提供任何担保。屏幕用超宽 LCD 及其原装控制板，直接楔入机箱。其余元件包括 Adafruit Powerboost 1000 充电板、树莓派 Zero W（含系统卡）、锁定电源开关、短 micro USB 线，以及两条 10cm 定制排线（HDMI mini、micro USB 右弯）。为节省空间，开关与树莓派需直接焊接到 Powerboost 上。装配须用热缩管与鱼骨网防短路，LCD 背面导电，不可接触电路板；盖板用热熔 M3x8 铜螺母与螺丝固定。软件推荐无桌面版 Raspbian，需在 /boot/config.txt 中添加 hdmi_timings 等参数驱动 1920×480 超宽屏并旋转显示，再以 console-setup 设置 TerminusBold 16x32 放大字体。教程以 LGPL 3.0 许可发布。

---

## 19. HTC, the Haskell Typechecker

**原文标题**: HTC, the Haskell Typechecker

**原文链接**: [https://artingh.com/posts/introducing-htc/index.html](https://artingh.com/posts/introducing-htc/index.html)

文章之前已经处理过

---

## 20. 破解Wii：Contentbomb（内容炸弹）

**原文标题**: Pwning the Wii: Contentbomb

**原文链接**: [https://layle.me/posts/contentbomb/](https://layle.me/posts/contentbomb/)

摘要：作者Layle在开发GameCube/Wii模拟器Gecko期间发现了Wii系统菜单的漏洞。只需进入Wii选项的"数据管理—SD卡"页面再逐级退回Wii菜单即可触发，无需游戏或存档导入，适用于所有地区2.0至4.3版菜单以及Wii U的vWii 1.0.0/4.0.0/5.2.0。核心缺陷在Yaz0解压：解压前仅校验声明长度不超过0x19000，但解码器在处理回溯引用token时最多写273字节，且只在整段复制结束后才检查剩余量，因而可越界写出272字节。作者借此精心构造堆布局：用15个SD标题填满第一页图标槽，由A013溢出覆盖下一块的堆头，借助free的unlink两次写入把共享堆重定向到伪造布局；再由A014溢出破坏后续对象，改写其vtable并植入分支表、stager、IOS加载器和伪造空闲块。退出时分配器的unlink将分支表地址写入保存的LR，返回即跳入stager：关闭外部中断、把libpwn的直接IOS加载器复制到可执行MEM1并刷新缓存，最终从SD卡加载boot.elf。由于各版本返回槽与后继地址不同，需按区域文件分别构建。

---

## 21. 扩大我们对AI研究的安全限制

**原文标题**: Expanding our safeguards on AI research

**原文链接**: [https://www.anthropic.com/news/expanding-safeguards-ai-research](https://www.anthropic.com/news/expanding-safeguards-ai-research)

Anthropic宣布扩大对Claude在AI研发上的限制。自下一代Opus模型起，将屏蔽大语言模型预训练相关研究（数据、分词器、架构、优化器、扩展规律等）；自Fable 5.2起也对模型训练做定向调整，减缓其在AI研发上的进步，使新模型不显著超越Opus 5.5。非LLM的编码与机器学习工作不受影响；拦截对用户可见，并自动回退到较早模型，API开发者可选择启用。拦截默认面向所有用户，因难以辨识请求来源、且算法扩散极快，可能误伤部分正当研究。理由是"算力倍增器"（CM）属于想法，可经论文、代码或人员流动传播且无法收回，可能带来危险模型扩散、进展超越人类掌控、中国缩小差距三类风险。训练限制不针对具体请求，只限制模型"知道什么"，评估显示诚实度、幻觉、编码与传统ML表现无明显受损。内部研究模型不受限，因公司可对其发现加以管控、测试与暂缓。公司已推迟大型预训练至少六周，测试14天等待期，支持60—90天等待期立法，并呼吁同行公开披露、共同应对。

---

## 22. YouTube 认为自建媒体库“有害”（2025）

**原文标题**: Self-hosting your own media considered harmful according to YouTube (2025)

**原文链接**: [https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/)

摘要：作者因一段演示在树莓派 5 上运行 LibreELEC 播放 4K 视频的内容，收到第二次社区准则违规通知，理由是“危险或有害内容”——即描述如何未经授权免费获取视听内容、软件或订阅服务。他澄清自己从未介绍任何盗版或抓取工具，家中多年只使用合法购入的 CD、DVD、蓝光并自建 NAS 媒体库。今年 10 月他也曾因演示安装 Jellyfin 被 strike，当时一小时内申诉成功；这次视频已上线一年多、播放超百万次，申诉却被驳回。一天后在社交媒体发声引起人工复核，视频才获恢复。作者随后将视频上传到 Internet Archive 和 Floatplane。关于替代平台，他指出 PeerTube 受众规模小约百倍，难以支撑创作——每期视频耗时 10 至 300 小时，还需养家与支付美国医保。YouTube 的收益与流量如同“黄金手铐”，但随着 Google 在视频中加入 AI 摘要，这副手铐已开始褪色。

---

## 23. 检方称：南加州警官利用Flock摄像头追踪前妻长达两年

**原文标题**: SoCal cop tracked wife with Flock cameras for 2 years, prosecutors say

**原文链接**: [https://www.latimes.com/california/story/2026-12-18/newport-beach-police-officer-tracked-ex-wife-daughter-flock-cameras-prosecutors-allege](https://www.latimes.com/california/story/2026-12-18/newport-beach-police-officer-tracked-ex-wife-daughter-flock-cameras-prosecutors-allege)

无法访问该文章链接

---

## 24. 《Linux 在大语言模型时代》［视频］

**原文标题**: Linux in the Land of LLMs [video]

**原文链接**: [https://www.youtube.com/watch?v=YGoV73qx12c](https://www.youtube.com/watch?v=YGoV73qx12c)

摘要：该条目原为一个以“Linux in the Land of LLMs”为题的视频（推测主题是大语言模型浪潮下 Linux 生态的地位、应用与发展机遇），但所抓取到的正文并无视频的实际内容或字幕，仅为 YouTube 网页的页脚与合规声明信息。具体包括：新闻、版权、“联系我们”、创作者、广告、开发者、服务条款、隐私权政策与政策与安全、YouTube 的运作方式、测试新功能等常规链接；版权信息显示 © 2026 Google LLC，署名 Sundar Pichai，地址为美国加利福尼亚州山景城 Amphitheatre 大道 1600 号，并附有免费电话与客服邮箱；同时说明内容由 Google LLC 托管及其商业信息、违规拍摄内容举报入口。最后声明：创作者在 YouTube 上展示、标注或推荐的产品由商家销售，受商家条款约束，YouTube 不出售这些产品亦不对其负责。因此，无法据此提炼视频本身的技术观点或论述要点。

---

## 25. 用 Datalog 实现线性扫描寄存器分配

**原文标题**: Linear scan register allocation in Datalog

**原文链接**: [https://bernsteinbear.com/blog/lsra-datalog/](https://bernsteinbear.com/blog/lsra-datalog/)

摘要：作者 Max Bernstein 与 Yannis Smaragdakis 在 PLDI 期间受“nerd sniping”启发，用 Datalog 完整实现了线性扫描（linear scan）寄存器分配器。程序被编码为指令级关系：var_use、var_def、jump、jumpi、ret；每条定义输出的指令获得独立编号 N+1，以保证活跃区间在该定义前结束，块参数也各自占用不同编号。借助跳转关系可在 Datalog 中推导出基本块边界与 CFG。活跃性分析只需四行互递归规则求每条指令的 live_in/live_out，再用 min/max 聚合出每个变量的活跃区间，是 Datalog 擅长的部分。难点在于线性扫描本身高度顺序化、命令式：作者用 reg_assignment 谓词逐步扫描指令模拟“区间到期则释放寄存器”“新定义到来则选择被牺牲变量”等步骤；空闲寄存器用伪变量 none_N 填充，使所有决策统一为变量比较，better_victim_var 预先计算所有比较结果，优先牺牲 none 变量，其次牺牲活跃区间结束最晚者。核心技巧是 forall 模拟（best_victim_up_to_reg、all_reg_best_victim），即遍历寄存器集合并保留当前最优牺牲者；由于涉及互递归，无法用“不存在”表达全称量词，而该模式是 Datalog 编码全部 PTIME 算法所必需的。最后一步为能覆盖整个生命周期的变量分配寄存器。可优化方向：只跳到定义与区间到期等“关键”指令，以及以请求—响应方式按需比较变量对，而非预先计算全部变量对。

---

## 26. 3dfx 的兴衰与失败原因

**原文标题**: What Happened to 3dfx

**原文链接**: [https://dfarq.homeip.net/why-3dfx-failed-in-the-year-2000/](https://dfarq.homeip.net/why-3dfx-failed-in-the-year-2000/)

摘要：3dfx 于 2002 年 10 月 15 日正式停业，但实际早在两年前已失去生存能力：公司 1994 年成立，1996 年推出首批商业成功的 3D 加速卡 Voodoo，其 Glide API 获约 150 款游戏支持（含《雷神之锤 2》），但早期产品无 2D 功能，须搭配普通显卡使用。转折点是 1998 年 12 月 15 日以 1.41 亿美元收购 STB Systems，转向垂直整合、自行生产显卡，迫使其他显卡厂商只能采购英伟达或 ATI 的芯片；英伟达的 GeForce 256 表现不俗。合并后双方磨合不佳，STB 在墨西哥华雷斯工厂的品控问题又使部分整机厂转投英伟达。Voodoo 3 与 Voodoo 5 销量尚可但不足以盈利，2000 年 11 月 16 日 3dfx 停产显卡，12 月 15 日债权人启动破产程序，资产售予英伟达。作者认为若未并购 STB，3dfx 至少可再存活两代产品，甚至延续至今；而 ATI 后来也退出自有显卡业务，英伟达则因 AI 崛起为全球市值领先企业。

---

## 27. 拆解一台来自日本的ThinkPad 220

**原文标题**: Disassembling a ThinkPad 220 from Japan

**原文链接**: [https://justanotherelectronicsblog.com/?p=1331](https://justanotherelectronicsblog.com/?p=1331)

作者从荷兰二手平台淘到一台1993年日本限定的超便携ThinkPad 220，到手时机器未测试且相当脏旧。该机由IBM与理光合作推出，与更小的PC 110一样只在日本销售，配置为英特尔386处理器、2至6MB内存、80MB硬盘，整机重约1公斤，屏幕为640乘480单色带背光，供电只需5号碱性电池，但不支持充电电池。它最初是IBM 5550十周年纪念机型，IBM造了5550台，最终售出约两万台，当年售价约20万日元。因CMOS电池耗尽报错，作者决定整机拆解清洁：取下电池包和底盖后，可见内存扩展模块（主板自带2MB，可扩至6MB）和电源模块；硬盘要在拆掉顶部塑料壳和键盘后才能取出。底部小PCB集成轨迹球、扬声器和指示灯，其中一颗用于挂起功能的锂电已失效，作者为防漏液将其拆除；软驱接口处有两颗螺丝，漏拆会导致主板取不出来。清洁主要用除油剂、温水和耐心，老ThinkPad塑料易发黏但此机尚可。装回后机器焕然一新。作者撰写此文，是想为这类稀有机型补充网上几乎缺失的资料。

---

## 28. Signal 桌面版删除聊天后仍保留联系人信息

**原文标题**: Signal Desktop Retains Contact Info After You Delete a Chat

**原文链接**: [https://resident.ngo/lab/writeups/signals-of-contact-what-signal-desktop-keeps-after-you-delete-a-chat/](https://resident.ngo/lab/writeups/signals-of-contact-what-signal-desktop-keeps-after-you-delete-a-chat/)

RESIDENT.NGO（2026年10月23日）报告：Signal 桌面版删除单聊后，本地数据库仍保留联系人信息。作者从旧备份中发现数十个“已删除”的敏感联系人，并用全新账号与从未装过 Signal 的设备复现：10月5日与两名测试联系人互发消息，删除会话后聊天从界面消失、无有效消息记录，但库中仍留有对方资料名、本地昵称、账号标识（ACI）及身份密钥、会话等密码学记录，还有身份密钥时间戳与最后资料抓取时间（删除前一分钟），可帮助审查者构建时间线。测试使用 Desktop 8.32.0/macOS。报告强调加密并未被破解，但设备遭搜查或过边境时，仅“疑似关联”即可能引发讯问、监控或拘押。建议：仅删聊天不可靠，应通过“设置→通用→删除数据”或退出程序后删除整个应用数据文件夹（Windows、macOS、Linux 各有标准路径）；重新关联设备或恢复备份会让记录回传，搜查前勿重新关联；此法也无法消除历史备份副本。

---

## 29. Linux 版《赛博朋克2077》在 M5 Max MacBook 上可达 70 FPS

**原文标题**: Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook

**原文链接**: [https://weirdware.io/aurora/cyberpunk-performance.html](https://weirdware.io/aurora/cyberpunk-performance.html)

摘要：文章记录了在 M5 Max MacBook 的 Linux 环境下，以 4K 高画质＋FSR2 平衡档运行《赛博朋克2077》的多轮测试与优化历程。11月18日 01:24，在 ewb233 上用原生 ARM64EC 与 arm-baseline Mesa 驱动首次通过 4K 平衡档验证，后续三次仅平均 14.67 FPS；01:31–01:50 优化 GPU 完成依赖、把依赖等待移出主机（每内核跑两次），15.95→22.57 FPS；15:31–15:41 将早期栈与集成版各跑三次重测，先补丁版后旧 ARM64EC 版，确立 4K 基线，14.67→25.61 FPS；18:16–18:21 复查 Mesa 边界与描述符改动，两版各两次完整运行，合并驱动每帧节省 1.11 和 1.55 毫秒，升至 25.84→26.76 FPS。11月19日 19:29，在最快的原生 T2 栈 ewb252 上加入 64 字节统一缓冲区改动，沿用原 4K 预设与私有 4K 显示完成一轮：最低 28.83 FPS、p99 帧时 35.88 毫秒，均值较此前跨会话的 26.76 提升 6.42 FPS，最终 4K 运行 33.18 FPS。

---

## 30. 加拿大土壤中发现可抗结核病的新型抗生素

**原文标题**: New antibiotic found in Canadian soil targets bacteria that causes tuberculosis

**原文链接**: [https://www.reuters.com/business/healthcare-pharmaceuticals/new-antibiotic-found-canadian-soil-targets-bacteria-that-causes-tuberculosis-2026-12-16/](https://www.reuters.com/business/healthcare-pharmaceuticals/new-antibiotic-found-canadian-soil-targets-bacteria-that-causes-tuberculosis-2026-12-16/)

无法访问该文章链接

---

