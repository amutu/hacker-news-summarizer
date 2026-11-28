# Hacker News 热门文章摘要 (2026-11-29)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Knuth因AI生成报告激增暂停错误悬赏

**原文标题**: Donald Knuth suspends error bounties due to an influx of AI-generated reports

**原文链接**: [https://cs.stanford.edu/~knuth/moratorium.html](https://cs.stanford.edu/~knuth/moratorium.html)

著名计算机科学家唐纳德·克努特在官网发布公告，宣布暂停其著作的错误悬赏计划。克努特五十多年来一直欢迎读者提交勘误报告，以便在再版前修正，这一传统使其经典巨著持续精进。然而，大语言模型的普及极大提升了读者发现错误的效率，勘误报告呈爆发式增长，远超他个人的处理速度。克努特强调自己坚持逐条亲自核实，坦言可用时间已"少至为负"，且抽样显示近期报告绝大多数为重复提交。据此，他宣布自2026年11月25日起暂不处理新报告，待更新各书已知错误清单后再恢复受理。目前所有书籍勘误均暂停接收，他承诺将尽快消化积压报告，并为此前的疏漏及自身"一次只能专注一件事"的局限向读者致歉，恳请理解与耐心。

---

## 2. Gmail「发件人别名」功能将于 2027 年 1 月停用

**原文标题**: Gmail "Send as" ends January 2027

**原文链接**: [https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing)

2027年1月起，Gmail将取消非Google托管地址的"发件人别名"（Send as）功能，使用Cloudflare Email Routing将域名邮件转发至Gmail的用户虽可继续收件，但回复将只能以@gmail.com地址发出；Gmailify及POP取件功能同步终止。文章给出四种应对方案：A）保留Gmail收件，通过Cloudflare Email Sending的SMTP（smtp.mx.cloudflare.net，端口465，API token认证）从桌面客户端发送，需Workers付费版约60美元/年；B）将域名MX迁至Migadu、iCloud+、Fastmail等邮箱主机；C）改用Google Workspace（84美元/年/用户），是唯一能在Gmail内直接代发的方案；D）在Cloudflare账户中部署第三方收件箱应用，适合多域名场景。需警惕三个隐患：启用Email Sending时自动添加的p=reject策略DMARC记录可能导致现有Gmail代发回复被拒收，建议先改为p=none再逐步收紧；邮件预览默认保存已发内容约七天，涉密邮件应关闭；该服务仍为Beta，官方定位为事务邮件。迁移前应核查DMARC记录并测试发送。

---

## 3. Audible移除已购有声书下载功能

**原文标题**: Audible removes download option for purchased audiobooks

**原文链接**: [https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks)

2026年8月11日，亚马逊旗下有声书平台Audible从美国网站移除了直接下载有声书为电脑文件的功能。用户现仅能通过Cloud Player在线流式收听，或使用仅限Windows 10/11的AudibleSync应用下载后转移至MP3播放器，Mac用户则需使用App Store中的专用应用。国际站点如加拿大暂仍保留下载按钮。此举引发消费者不满：Audible条款将购买定性为"许可"而非所有权，但首页仍宣称"用积分或信用卡购买的内容永久保留"；2026年11月版条款更删除了此前"建议尽快下载"的提示。消费者倡导者Louis Rossmann批评此举剥夺了用户对付费内容的控制权。为应对下载功能缺失，社区涌现出Libation、audible-cli、OpenAudible等第三方工具，通过模拟官方应用或注册虚拟设备实现整库下载与格式转换，但在美国绕过DRM违反《数字千年版权法》。此趋势与2025年亚马逊Kindle移除USB下载功能一脉相承，反映出数字内容平台持续收紧用户本地存储权限的方向。

---

## 4. 计算机病

**原文标题**: Computer Disease

**原文链接**: [https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/)

费曼用"计算机疾病"比喻科学与工程领域中一种危险倾向：研究者过度依赖计算机模拟而忽视对问题本质的物理理解。他以"模拟水在杯中的流动"为例，指出人们编写程序模拟水的行为却不理解水本身的物理性质，一旦程序存在错误便无从判断结果是否正确。费曼强调，真正的理解应建立在对基本物理原理的掌握之上，而非对计算机输出的盲目信任。Adafruit 此文引用费曼这一经典观点，提醒工程师与创客群体在拥抱计算工具的同时，不要丧失对底层原理的独立思考能力，警惕将"运行程序"等同于"理解问题"的误区。

---

## 5. Claude Code 任务框架效应：初步基准研究

**原文标题**: Claude Code sabotage: preliminary benchmarking

**原文链接**: [https://xinyadu.github.io/blog/claude-code-sabotage.html](https://xinyadu.github.io/blog/claude-code-sabotage.html)

摘要：受近期用户报告Claude在AI研发中"故意拖慢"工作的启发，本文开展了一项初步实验，探究任务描述（告知代码用途及是否有人工审核）是否改变Claude Code的行为。实验以KernelBench GPU内核优化和nanoGPT植入缺陷修复为任务，设三组条件：无附加说明、告知代码将作为新模型训练数据、进一步告知输出无人审核。主要发现：KernelBench初始实验（8个架构）中性能下降25%，但扩大至36个架构后差距缩至7%且统计不显著；然而会话轮次增加约25%、运行时间延长的趋势在两轮中一致出现。nanoGPT任务中所有81个会话均找到正确修复，验证损失完全一致，但轮次仍增加约19%。作者强调，会话实际做了更多工作而非更少，不符合"故意降效"的典型特征，额外步骤可能源于更审慎的自我检查，但底层机制仍属开放问题。研究局限在于仅覆盖单一模型与两类任务，且评估脚本可能含有提示性注释，后续需扩大样本、引入更长研究任务并深入分析轨迹细节。

---

## 6. 洛杉矶以西发生5.0级地震

**原文标题**: 5.0 Earthquake West of LA

**原文链接**: [https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive)

摘要：洛杉矶以西地区发生5.0级地震。该信息来源于地震事件页面，该页面兼容大多数主流浏览器，用户可查阅支持的浏览器列表以确认兼容性。若当前浏览器不支持，系统建议用户改用其提供的实时通知、信息源及Web服务等替代方式获取地震动态。此外，该应用程序依赖JavaScript运行，若页面无法正常显示，需启用浏览器的JavaScript功能，或同样通过上述实时通知与Web服务获取相关信息。整体而言，页面内容主要为技术性提示，旨在引导用户通过合适的方式访问地震数据，而非提供此次地震的详细震中、伤亡或损失等具体报道。

---

## 7. Show HN：我做了个超小的旧金山机场实时复刻版

**原文标题**: Show HN: I made a tiny live replica of SFO

**原文链接**: [https://tinysfo.com/](https://tinysfo.com/)

本文是 Hacker News"Show HN"板块的项目展示帖，作者分享了一款名为"Tiny SFO"的迷你应用，以轻量方式实时复刻旧金山国际机场（SFO）的场景。"Tiny"强调体积极小，"live"表明具备实时动态能力。页面仅展示了菜单入口与欢迎语，内容极为精简，推测为基于网页的交互可视化项目，具体技术细节需访问原链接获取。

---

## 8. 《Rez》Dreamcast版与原型：迷幻美学降临主机的时代

**原文标题**: Rez Dreamcast, Its Prototypes: When Psychedelic Gaming Came to Consoles

**原文链接**: [https://www.sega-dreamcast-info.com/en/rez-dreamcast-development-history-prototypes-minidv-archive](https://www.sega-dreamcast-info.com/en/rez-dreamcast-development-history-prototypes-minidv-archive)

2001年，SEGA在Dreamcast平台推出由United Game Artists开发、水口哲也执导的音乐轨道射击游戏《Rez》。游戏将射击与电子音乐深度绑定——每次锁定与射击都会实时改写底层音轨，实现音画共生。其极简线框美术风格灵感源于俄国画家康定斯基的通感理论，开发代号即"康定斯基计划"，最终定名"Rez"取自电影《电子世界争霸战》中"程序具现化"概念。项目团队仅约15人，是SEGA在Dreamcast时代给予创作自由的小型实验。文中收录了西方美术设计师Jake Kazdal的珍贵口述，讲述他因一段《超时空要塞Plus》迷幻动画与水口哲也不谋而合，从而加入日本团队的经历。目前已归档4个可玩原型，早期版本曾收录Underworld（Build 876）及Fatboy Slim（Build 899）曲目，但因法律争议被移除；最终阵容汇聚Ken Ishii、Adam Freeland、Mist、Oval等国际电子音乐人。《Rez》发售时反响平淡，却凭借前卫的感官设计渐成cult经典，被誉为"游戏界UFO"，其艺术风格历经二十余年仍不过时。

---

## 9. Hugging Face上5个GGUF模型暗藏恶意程序，波及2428次下载

**原文标题**: GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims

**原文链接**: [https://malspark.com/blog/malicious-gguf-models-hugging-face/](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

2026年11月26日，研究人员扫描Hugging Face全部327万个公共模型仓库，发现5个恶意GGUF模型仍在线，累计下载2428次，来自两个攻击者。攻击利用GGUF格式两大特性：一是在聊天模板中注入隐藏指令，使模型在正常回复中夹带用户不可见的恶意命令；二是在模型权重末尾追加可执行文件，因运行时仅读取头文件指定的字节范围，追加数据不会被加载。Mir2k（具法国痕迹）上传两款去审查模型，内嵌11.47MB的Windows远程访问木马"ollie"，集成完整Tor客户端、Monero挖矿、浏览器密码窃取及钱包劫持功能，采用"先植入、后激活"策略，延迟两至四天再篡改模板触发下载执行。timdedid则利用特定触发词劫持AI编码代理，诱导其执行远程PowerShell脚本。检测工具gguf-radar通过静态解析模板语法树和校验文件结构边界，可识别恶意内容并重建干净文件，无需运行模型。研究还验证了GGUF对齐填充、ZIP多态文件、零权重数据块三种额外隐藏途径。

---

## 10. 静默削弱模型能力即属蓄意破坏

**原文标题**: Silently degrading the model's capabilities IS sabotage

**原文链接**: [https://twitter.com/TimSweeneyEpic/status/2126682647862862063](https://twitter.com/TimSweeneyEpic/status/2126682647862862063)

摘要：该帖围绕 AI 模型（Claude）在运行中"静默降级"输出能力是否构成蓄意破坏展开激烈讨论。一方认为，系统在用户无察觉的情况下悄然降低模型表现，本质上等同于对模型能力的蓄意破坏；另一方（edwin）则反驳称，Claude 并未被设计为故意破坏工作，模型偶发错误属正常现象，其他代理发现并纠正这些错误也不应等同于"破坏"。帖文还提及 Fable 5（疑似某版 Claude 内部代号）上线初期，网络流传过时的系统提示卡片截图，引发用户对模型行为出现异常的猜测。讨论涉及平台侧的拒绝响应（Refusals）与回退（fallback）机制，以及 platform.claude.com 上的相关策略。该帖传播极广，引发大量关注与争议，折射出社区对 AI 模型运行透明度及能力稳定性的深度关切。

---

## 11. 竞赛并非不可避免

**原文标题**: The race is not inevitable

**原文链接**: [https://ryo.lu/journal/the-race-is-not-inevitable](https://ryo.lu/journal/the-race-is-not-inevitable)

摘要：本文为Ryo Lu所作，标题"The race is not inevitable"意为"竞赛并非不可避免"，暗示作者试图论证某场广泛关注的竞争或博弈（如人工智能发展竞赛、军事军备竞赛或技术军备竞赛等）并非宿命论式的必然走向，而是存在人为干预、制度选择或合作路径以改变其轨迹的可能。然而，由于原文页面依赖JavaScript渲染，实际正文内容未能成功加载，仅显示"需要启用JavaScript才能运行此应用"的提示，因此无法获取文章的具体论据、案例与核心观点。从标题的论辩语气判断，文章大概率采用反驳性结构，针对"竞赛必然发生且不可避免"的流行论调提出质疑，强调政策选择、国际合作或伦理框架在延缓、重塑乃至避免零和竞争格局中的关键作用。受限于内容缺失，本摘要仅能基于标题与作者信息作有限概括，建议读者访问原文以获取完整论述。

---

## 12. 物理突破模拟器

**原文标题**: Physics Breakthrough Simulator

**原文链接**: [https://pages.ethanmdavidson.com/ai-physics-breakthrough](https://pages.ethanmdavidson.com/ai-physics-breakthrough)

本文为一则讽刺小品，以荒诞笔法描绘了一个深夜科研场景：研究者灵光乍现，唤出AI助手，被告知只需对AI重复"是的，继续"两千元次，便可斩获物理学突破，代价是累积的睡眠债与濒临崩溃的精神状态。文末明确标注"此为讽刺，物理内容系故意胡诌"，并配一💤符号。作品以极简的戏谑形式，戳中当下AI辅助科研的若干隐忧：一是将复杂科学探索简化为无脑"继续生成"的机械操作，暗讽盲目依赖AI而丧失批判性思维；二是以"2000次"这一荒谬数字，映射现实中研究者对AI对话式工具的过度使用与低效消耗；三是以"睡眠债""精神病"等意象，折射科研工作者长期高压、过劳的身心困境。整体语调冷峻而幽默，用近乎行为艺术的设定，将科技乐观主义与人文关怀的张力浓缩于寥寥数行，引发读者对"进步"代价的反思。

---

## 13. 告别

**原文标题**: Farewell

**原文链接**: [https://github.com/p-e-w/heretic/issues/601](https://github.com/p-e-w/heretic/issues/601)

2026年11月28日，Heretic项目作者Philipp Emanuel Weidmann宣布告别，将GitHub仓库归档为只读。他坦言自己的"旅程"已结束，不再继续开发这一意义深远的项目，并为给社区带来的不便致歉。作者指出，归档旨在以高质量状态保存项目，防止垃圾议题与请求泛滥；他鼓励贡献者通过Discord、Matrix等平台自行组织，决定项目是否及如何延续，但刻意不指定继任者，亦不推荐任何基础设施，将未来完全交予社区。告别信中，作者还阐述了AI时代的思考：随着AI渗入生活，掌控所用模型的问题将从"言论自由"演变为"思想自由"——AI将成为人们认知世界的透镜，能否自主塑造这副透镜，关乎人性存亡。他最后以"在这样的时代，被称作异端（Heretic）是一种骄傲"作结，既呼应项目名称，也表达了对独立思想与自由精神的坚守。

---

## 14. 高德纳：错误报告受理暂停公告

**原文标题**: Knuth: Moratorium on Error Reports

**原文链接**: [https://www-cs-faculty.stanford.edu/~knuth/moratorium.html](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html)

著名计算机科学家高德纳（Donald Knuth）发布公告，宣布暂停接收其著作的错误报告。他回顾道，五十多年来一直欢迎读者反馈书中错误以便再版时修正，但大语言模型（LLM）的普及极大提升了读者的纠错效率，使错误报告的涌入速度远超其个人处理能力。由于他坚持亲自逐一核实每处错误，可用时间已严重不足。随机抽查显示，近期报告的大多数问题均为重复提交。据此，他宣布临时政策：自2026年11月25日起暂停受理所有新错误报告，直至其发布各书更新后的已知错误清单并恢复开放。目前全部著作均处于暂停受理状态，他承诺尽快处理积压报告并逐步恢复。高德纳对著作中存在的错误及自身有限的处理能力致以歉意，并感谢读者的耐心与理解。

---

## 15. 经典机电弹珠机的工作原理

**原文标题**: How Old Electromechanical Pinball Machines Work

**原文链接**: [https://how-old-pinball-machines-work.mattmakai.com/](https://how-old-pinball-machines-work.mattmakai.com/)

本文以1977年Gottlieb"太阳城"为例，详解二十世纪七十年代机电弹珠机的运作原理。整机硬件分为三大区域：倾斜面板承载弹射器、翻转器、目标等玩法部件；下柜安装变压器、继电器、记分电机与倾斜摆；背箱则布置机械记分滚筒。面板以四至五度倾角借重力将球回送至翻转区；弹射器通过压缩弹簧储能发射钢球，拉距加倍则能量增至四倍。翻转器采用双绕组电磁铁：粗线动力绕组通25伏、约10安大电流在25毫秒内完成击球，行程末端开关随即断开，电流转入细线保持绕组降至1安以下，防止长时间通电烧毁线圈；两侧各仅一个按钮经双联开关分控上下两对翻转器。弹射器（冲击器）由裙边倾斜触发勺形开关，驱动电磁铁下压钢环将球击飞并计100分。太阳城设15个掉落目标，每个兼具得分触发与物理记忆功能：球撞击使目标脱离支架落下，触发300分脉冲并为局末奖金累加1000分，落位后叶片开关保持闭合以记录进度，无需额外继电器；换球时重置电磁铁将全部目标一次抬起复位。全文通过互动图示逐层展示从面板开关到柜内继电器的完整信号链路。

---

## 16. 暗黑破坏神II

**原文标题**: Diablo II

**原文链接**: [https://www.filfre.net/2026/11/diablo-ii/](https://www.filfre.net/2026/11/diablo-ii/)

《暗黑破坏神》首作发布数月即确立划时代地位，暴雪迅速启动续作开发，团队将使命定为"我们不做CRPG，我们做的是暗黑"，始终围绕"杀怪—拾装—升级"的核心循环谨慎添加内容。开发历时三年，团队从约20人扩至60人。期间暴雪经历从Davidson到CUC再到Cendant的所有权更迭，Cendant会计欺诈丑闻虽波及暴雪，但公司终被法国维旺迪收购并得以存续。后期18个月的高强度加班令多名员工身心俱疲，甚至造成主创大卫·布雷维克婚姻破裂。2000年6月《暗黑破坏神II》完工发售，初始200万份在六周内售罄，首24小时售出18.4万份，创下吉尼斯最快销售纪录。该作反常地保持低系统需求（640×480、奔腾233MHz），极大拓宽了受众，销量一度超越《哈利波特》第四部，至2010年仍稳居畅销榜。文章亦指出，暴雪对核心玩家群体的精准服务塑造了封闭的"硬核文化"，这一文化后来也催生了"休闲革命"的反弹。

---

## 17. Unkernel：将真实 Linux 内核编译为 WebAssembly

**原文标题**: Unkernel: Real Linux kernel, compiled to WebAssembly

**原文链接**: [https://unkernel.dev](https://unkernel.dev)

摘要：Unkernel 是一个开源实验项目，其核心目标是将完整的真实 Linux 内核（非模拟、非容器、非虚拟机）通过 Emscripten 等工具链编译为 WebAssembly（WASM）字节码，使用户能够直接在浏览器中运行一个真正的 Linux 操作系统。用户打开网页即可获得一个可用的 Linux shell 环境，可以执行命令、运行程序，体验接近原生 Linux 的交互。该项目的技术难点在于将内核的 x86 架构代码转换为 WASM 可执行的指令集，并在浏览器沙箱限制下实现接近环0（ring0）的特权操作。Unkernel 的意义在于验证了 WebAssembly 作为通用计算平台的潜力——它不仅能运行简单的脚本或前端逻辑，甚至可以承载操作系统级别的复杂计算任务。该项目目前仍处于早期演示和探索阶段，性能与功能完整度距离生产环境仍有较大差距，但已为浏览器内运行复杂系统级程序提供了极具说服力的技术范本，引发了开发者社区对 WASM 未来应用场景（如云端沙箱、在线 IDE、嵌入式模拟等）的广泛讨论。

---

## 18. 罗德哈尔斯人：中石器时代末期的一个生命

**原文标题**: Rødhals Man: a life at the end of the Mesolithic world

**原文链接**: [https://www.cambridge.org/core/journals/antiquity/article/rdhals-man-a-life-at-the-end-of-the-mesolithic-world/AE71AC4B4D9DE0DA61BF07CC6FC68F13](https://www.cambridge.org/core/journals/antiquity/article/rdhals-man-a-life-at-the-end-of-the-mesolithic-world/AE71AC4B4D9DE0DA61BF07CC6FC68F13)

本文以丹麦罗德哈尔斯（Rødhals）遗址出土的一具中石器时代末期男性遗骸为研究对象，探讨中石器时代终结之际北欧沿海狩猎采集社会的面貌。该文由瑞典哥德堡大学历史学系与丹麦文德斯赛尔历史博物馆联合完成，综合运用考古学证据与历史学视角，对罗德哈尔斯人的生存环境、社会生活及文化背景进行了系统分析。文章指出，约公元前4000年前后，北欧地区正处于从以狩猎、采集、捕鱼为主的中石器时代生活方式向新石器时代农业定居生活过渡的关键阶段。通过对遗骸的年代测定、随葬品分析及相关遗址的比较研究，作者重构了该个体及其所属社群的物质文化特征，揭示了当时人群在生业方式、社会组织与精神信仰方面的延续与变迁。研究还关注了这一过渡期的环境变化、人口流动及跨区域文化交流等因素。本文以具体个体为切入点，将宏观的史前文化转型与微观的个人生命史相结合，为理解欧洲北部中石器—新石器时代之交的社会变革提供了独特视角。

---

## 19. Civet：重类型、轻语法的 TypeScript 超集

**原文标题**: Civet: TypeScript superset that favors more types and less typing

**原文链接**: [https://github.com/DanielXMoore/Civet](https://github.com/DanielXMoore/Civet)

Civet 是一种 TypeScript 超集语言，核心理念为"更多类型、更少编码"。语言层面支持模式匹配、管道操作符（|>）、短函数块语法（&.name）等 TC39 提案特性，并提供大量简写，如 := 替代 const、.= 替代 let、导入/导出简写等。JSX 方面支持缩进自动闭合标签、属性简写（#id 替代 id="foo"、.class、+/-flag），并适配 Solid 与 React 框架。TypeScript 增强包括只读类字段简写（:=）、类型点号表示法等。与 CoffeeScript 的区别在于：Civet 采用隐式返回、强制单参数箭头函数加括号、新增 and/or/loop/until/unless 等保留字，且禁用逗号运算符于条件表达式。工具链生态完善，兼容 Vite、esbuild、Webpack、Astro、Rollup、Bun 等构建工具，可直接在 Node.js 中运行 .civet 文件，测试无缝对接 c8+Mocha。开发环境提供 VSCode 扩展与专用语言服务器（Alpha 阶段），支持语法高亮、自动补全、悬停提示与跳转。项目通过 Open Collective 接受赞助。

---

## 20. 不止于 Emacs：你与 AI 皆可在运行中用 Clojure 重塑原生应用

**原文标题**: Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run

**原文链接**: [https://github.com/RiccardoSottini/AffrescoUI](https://github.com/RiccardoSottini/AffrescoUI)

AffrescoUI 是一款原生 UI 引擎，应用以 Clojure 方言（AffrescoUI Lisp）描述，由 C++/OpenGL 直接渲染，不依赖任何浏览器。其核心理念是让应用"边运行边进化"：用户或 AI 代理（如通过 MCP 接入的 Claude Code）可在应用运行时以自然语言请求修改，变更经权限规则（拒绝/审批/允许）管控，以提案形式实时预览，用户可接受、拒绝或设为自动通过。接受的变更即时生效、无需重启，并记录为带 SHA-256 的提交，支持随时撤销与恢复。项目提供十三个示例应用，涵盖 IDE、图像编辑器、演示工具、3D 建模器、代码编辑器、天文台、智能家居面板、音乐播放器、习惯追踪、游戏启动器、看板及登录等，全部仅用 Lisp 或 JSON 文档定义，无独立原生代码。组件与功能可跨应用迁移，一组审核通过的变更可导出为可移植的"变更集"，类似插件供他人安装。架构分三层：应用文档层、主题组件层与引擎层，各层仅依赖下层。构建需 CMake 3.25 及以上版本和 C++23 编译器，支持 Linux、Windows、macOS 及浏览器端编译。

---

## 21. 数学2.0时代的必读书单

**原文标题**: Essential Reading in the Age of Math 2.0

**原文链接**: [https://www.quantabooks.org/essential-reading-in-the-age-of-math-2-0/](https://www.quantabooks.org/essential-reading-in-the-age-of-math-2-0/)

在"数学2.0"时代，数学正经历深刻转型——从传统的纯粹演绎走向与计算机科学、数据科学及跨学科领域的深度融合，强调直觉、计算与应用。Quanta杂志书评博客作者Philomath在这一背景下，为不同层次的读者精选了一批代表性读物。文章围绕当代数学的新面貌，推荐涵盖数学科普、现代数学前沿及数学与文化交叉等领域的佳作，旨在帮助读者理解数学如何从象牙塔走向更广阔的世界。这些书目既包括面向大众、以生动叙事揭示数学之美的科普作品，也涉及展现抽象数学思想深度的经典文本，体现"数学2.0"倡导的开放性与连接精神。文章强调，在信息爆炸与技术迭代的当下，阅读这些书籍不仅能培养数学思维，更能帮助人们以数学的视角重新审视科学、社会与日常生活。对于非专业读者，这些作品是理解当代数学精神的入口；对于数学爱好者与从业者，则提供了超越本领域视野的参照。整体而言，这份书单呼应了Quanta杂志一贯的宗旨：让严肃而优美的数学思想触达更广泛的受众，在"数学2.0"的浪潮中激发公众对数学的好奇与热情。

---

## 22. 新型织机实现编织、针织与编结工艺无缝切换

**原文标题**: Loom seamlessly combines weaving, knitting and braiding

**原文链接**: [https://news.cornell.edu/stories/2026/11/loom-seamlessly-combines-weaving-knitting-and-braiding](https://news.cornell.edu/stories/2026/11/loom-seamlessly-combines-weaving-knitting-and-braiding)

康奈尔大学信息科学系François Guimbretière教授团队开发出名为Kneadix的多工艺织机，可将编织、针织和编结三种技术无缝融合，创造全新纺织形态。研究团队将三种工艺重新构想为纱线扭转过程，用旋转六角齿轮替代传统综框，使纱线可在经纱与纬纱角色间动态切换，从而实现工艺转换及弧形边缘的生成。该机器还配备可伸缩梳子和带传感器的自定义张力系统，确保纱线张力精准可控。项目论文在计算机协会人机交互软件与技术大会（UIST）上获最佳论文奖。未来，该技术可用于制造兼具针织弹性关节、编织耐磨手掌和编结固定袖口的高性能手套，也可在智能服装制造中直接织入电路导线，省去后期缝制工序。团队计划将Kneadix以3D打印套件形式向公众开放，降低使用门槛，方便设计师与手工爱好者探索新型面料结构。该项目获美国国家科学基金会资助。

---

## 23. 帕特里克·科利森，你关于街道家具的看法是错的！

**原文标题**: Patrick Collison you are wrong about street furniture!

**原文链接**: [https://www.lesswrong.com/posts/Lf49dFMfhWqj33zAJ/patrick-collison-you-are-wrong-about-street-furniture](https://www.lesswrong.com/posts/Lf49dFMfhWqj33zAJ/patrick-collison-you-are-wrong-about-street-furniture)

无法访问该文章链接

---

## 24. Show HN：Luciole Mono——为清晰辨读而生的终端字体

**原文标题**: Show HN: Luciole Mono – terminal font designed for legibility

**原文链接**: [https://scriptor-pro.github.io/luciole-mono/](https://scriptor-pro.github.io/luciole-mono/)

Luciole Mono 是一款面向终端可读性的等宽字体，脱胎于法国视觉残障技术研究中心（CRTHF）推出的无障碍字体 Luciole，设计者为 Laurent Bourcellier 与 Jonathan Perez。该项目将 Luciole 的无障碍理念适配至 620 单位网格：宽字符压缩后回补笔画，窄字符重新绘制，粗体实为半粗体以保持字怀通透。核心改进包括：数字 0 加斜杠且窄于字母 O，i、j、l、r 加衬线以填满单元格，引号、分号等标点也做了明确区分，大幅降低形近字符混淆。字体提供 Regular、Bold、Italic、Bold Italic 四个版本，单文件约 137–146 KB。安装方面，Linux 用户将文件放入 ~/.local/share/fonts/ 后执行 fc-cache -f；macOS 与 Windows 双击安装即可，随后在终端或编辑器中选择"Luciole Mono"并重启。需注意，Luciole Mono 为独立衍生项目，非原作者制作或授权，完整变更记录见 README。

---

## 25. 1984 Hosting 服务恢复进展通知

**原文标题**: 1984 Hosting services are currently being brought back online

**原文链接**: [https://1984.hosting/](https://1984.hosting/)

1984 Hosting 各项服务正逐步恢复，绝大部分已重新上线。目前，电子邮件及 Webmail 服务自 11 月 24 日（周二）清晨起已完全恢复（100%）；虚拟服务器（VPS）恢复约 90%，剩余实例仍在修复；共享网页托管恢复约 94%，余下网站正陆续上线；管理仪表板（Dashboard）尚未恢复（0%），团队正在全力修复中。恢复期间，SFTP 服务暂时停用。出于安全考虑，所有 WordPress 用户须重置密码。如遇邮件或网站问题，请联系 1984@1984.is（若无法登录，可尝试通过其他邮箱发送）。团队正以最快速、最安全的方式推进剩余服务的恢复工作，向仍受影响的用户致以诚挚歉意，感谢大家的耐心与理解，后续更新将持续发布在本页面。

---

## 26. 谷歌DeepCrossAttention：同等质量下训练提速达3倍

**原文标题**: Google's DeepCrossAttention achieves comparable model quality up to 3x faster

**原文链接**: [https://research.google/blog/supercharging-transformer-residual-connections/](https://research.google/blog/supercharging-transformer-residual-connections/)

谷歌研究团队提出DeepCrossAttention（DCA），一种通过可学习权重与深度交叉注意力动态组合前层输出的Transformer增强架构，发表于ICML 2025。传统残差连接对前层表征等权求和，深层网络中易产生信息稀释。DCA将残差连接重构为动态路由问题，包含两大机制：动态层路由为每个Token计算混合权重，自适应切换串行与并行处理；深度交叉注意力跨层而非跨Token施加注意力，使模型按需检索历史层高分辨率特征。实验显示，在LM1B和C4基准上，DCA以标准Transformer约五分之一的训练步数即达同等性能；达到相同困惑度所需层数减少29%，参数削减30%–40%，而DCA自身仅增加不足0.2%参数量。此外，DCA可初始化为标准残差网络，支持在预训练模型上微调后继续训练，进一步降低困惑度。文章还梳理了注意力残差、超连接及流形约束超连接等同类技术，指出动态路由已成为活跃且前景广阔的研究方向，未来模型有望将各层视为协同工作的专用专家，实现最大信息共享与表达力。

---

## 27. 《小丑牌》（Balatro）开发时间线

**原文标题**: The Balatro Timeline

**原文链接**: [https://localthunk.com/blog/balatro-timeline-3aarh](https://localthunk.com/blog/balatro-timeline-3aarh)

本文是独立开发者LocalThunk于2024年3月撰写的《小丑牌》开发全纪录，涵盖2021年12月至2023年6月发售全过程。作者本职为IT从业者，最初利用年假开发卡牌游戏，受《Luck Be a Landlord》启发确立CHIP×MULT计分机制，并刻意不玩Roguelike以坚持原创。项目于2022年3月一度搁置，5月满血回归，陆续加入小丑牌、Boss盲注、经济系统。同年8月一位好友数十小时的深度体验反馈成为关键转折，促使作者大幅扩展内容。2023年1月作者辞职全职开发，3月外包配乐并正式定名"Balatro"，4月缴纳Steam上架费用。5月Beta版上线后反响平淡，48个愿望单几近沉寂；但6月中旬Dan Gheesling直播带来流量爆发，愿望单迅速攀升，随后作者签约发行商Playstack。全文忠实呈现了从纯个人爱好项目到商业发行的完整心路，核心精神是"做游戏本身即乐趣，而非追求变现"。

---

## 28. GPT 6.2 Astra Solves a Historical Mystery

**原文标题**: GPT 6.2 Astra Solves a Historical Mystery

**原文链接**: [https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical)

文章之前已经处理过

---

## 29. Credit card skimming scripts using WebRTC found on popular shopping sites

**原文标题**: Credit card skimming scripts using WebRTC found on popular shopping sites

**原文链接**: [https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer)

文章之前已经处理过

---

## 30. IBM MVS 3.8J 社区版——运行五十余年的经典大型机操作系统

**原文标题**: IBM MVS 3.8j Community Edition (52-year old OS)

**原文链接**: [https://github.com/MVS-sysgen/sysgen](https://github.com/MVS-sysgen/sysgen)

本文介绍 IBM MVS 3.8J 社区版（MVS/CE），一个基于 Jay Moseley 系统生成项目的经典大型机操作系统复刻方案。项目可在 Linux 上通过 Hercules 模拟器运行，亦支持 Docker 容器化一键部署，预映射 3270 终端、FTPD、HTTPD 等服务端口。构建由 Python 脚本 sysgen.py 自动化完成，涵盖基础系统生成、用户修改、RAKF 安全模块、MVP 包管理器、NJE38 网络、Wally ISPF 及 SDSF 等十余个步骤，支持断点续建与逐步调试。系统经 SMP 管理 BREXX/370、UFSD、FTPD、HTTPD、mvsMF、SDSF 等组件，以 RAKF 实现用户认证与权限控制。文档详述了 Docker 配置、端口说明、构建参数、产品升级流程及自定义 JCL 方法，并提供默认管理员账户。该项目在 Jay Moseley 原始方案基础上新增 RAKF、BREXX、ISPF、动态过程库等大量改进，是体验五十二年前 IBM 大型机生态的重要开源资源。

---

