# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-11-29.md)

*最后自动更新时间: 2026-11-29 04:55:48*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 2 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 3 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 4 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 5 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 6 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 7 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 8 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 9 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 10 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 11 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 12 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 13 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 14 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 15 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 16 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 17 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 18 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 19 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 20 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 21 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 22 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 23 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 24 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 25 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 26 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 27 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 28 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 29 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 30 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 31 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 32 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 33 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 34 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 35 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 36 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 37 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 38 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 39 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 40 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 41 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 42 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 43 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 44 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 45 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 46 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 47 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 48 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 49 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 50 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 51 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 52 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 53 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 54 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 55 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 56 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 57 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 58 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 59 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 60 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 61 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 62 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 63 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 64 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 65 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 66 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 67 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 68 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 69 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 70 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 71 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 72 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 73 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 74 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 75 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 76 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 77 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 78 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 79 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 80 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 81 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 82 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 83 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 84 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 85 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 86 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 87 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 88 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 89 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 90 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 91 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 92 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 93 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 94 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 95 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 96 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 97 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 98 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 99 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 100 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 101 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 102 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 103 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 104 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 105 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 106 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 107 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 108 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 109 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 110 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 111 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 112 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 113 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 114 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 115 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 116 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 117 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 118 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 119 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 120 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 121 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 122 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 123 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 124 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 125 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 126 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 127 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 128 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 129 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 130 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 131 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 132 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 133 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 134 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 135 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 136 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 137 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 138 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 139 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 140 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 141 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 142 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 143 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 144 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 145 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 146 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 147 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 148 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 149 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 150 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 151 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 152 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 153 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 154 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 155 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 156 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 157 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 158 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 159 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 160 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 161 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 162 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 163 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 164 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 165 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 166 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 167 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 168 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 169 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 170 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 171 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 172 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 173 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 174 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 175 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 176 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 177 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 178 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 179 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 180 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 181 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 182 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 183 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 184 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 185 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 186 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 187 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 188 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 189 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 190 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 191 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 192 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 193 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 194 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 195 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 196 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 197 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 198 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 199 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 200 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 201 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 202 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 203 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 204 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 205 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 206 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 207 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 208 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 209 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 210 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 211 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 212 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 213 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 214 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 215 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 216 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 217 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 218 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 219 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 220 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 221 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 222 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 223 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 224 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 225 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 226 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 227 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 228 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 229 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 230 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 231 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 232 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 233 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 234 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 235 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 236 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 237 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 238 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 239 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 240 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 241 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 242 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 243 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 244 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 245 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 246 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 247 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 248 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 249 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 250 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 251 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 252 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 253 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 254 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 255 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 256 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 257 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 258 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 259 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 260 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 261 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 262 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 263 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 264 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 265 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 266 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 267 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 268 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 269 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 270 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 271 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 272 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 273 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 274 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 275 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 276 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 277 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 278 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 279 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 280 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 281 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 282 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 283 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 284 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 285 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 286 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 287 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 288 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 289 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 290 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 291 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 292 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 293 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 294 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 295 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 296 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 297 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 298 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 299 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 300 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 301 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 302 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 303 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 304 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 305 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 306 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 307 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 308 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 309 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 310 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 311 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 312 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 313 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 314 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 315 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 316 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 317 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 318 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 319 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 320 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 321 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 322 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 323 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 324 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 325 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 326 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 327 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 328 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 329 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 330 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 331 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 332 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 333 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 334 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 335 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 336 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 337 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 338 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 339 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 340 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 341 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 342 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 343 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 344 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 345 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 346 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 347 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 348 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 349 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 350 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 351 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 352 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 353 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 354 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 355 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 356 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 357 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 358 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 359 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 360 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 361 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 362 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 363 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 364 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 365 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 366 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 367 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 368 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 369 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 370 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 371 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 372 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 373 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 374 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 375 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 376 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 377 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 378 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 379 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 380 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 381 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 382 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 383 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 384 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 385 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 386 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 387 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 388 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 389 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 390 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 391 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 392 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 393 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 394 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 395 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 396 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 397 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 398 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 399 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 400 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 401 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 402 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 403 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 404 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 405 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 406 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 407 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 408 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 409 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 410 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 411 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 412 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 413 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 414 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 415 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 416 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 417 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 418 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 419 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 420 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 421 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 422 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 423 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 424 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 425 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 426 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 427 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 428 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 429 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 430 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 431 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 432 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 433 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 434 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 435 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 436 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 437 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 438 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 439 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 440 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 441 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 442 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 443 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 444 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 445 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 446 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 447 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 448 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 449 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 450 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 451 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 452 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 453 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 454 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 455 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 456 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 457 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 458 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 459 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 460 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 461 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 462 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 463 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 464 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 465 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 466 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 467 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 468 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 469 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 470 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 471 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 472 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 473 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 474 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 475 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 476 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 477 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 478 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 479 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 480 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 481 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 482 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 483 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 484 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 485 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 486 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 487 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 488 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 489 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 490 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 491 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 492 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 493 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 494 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 495 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 496 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 497 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 498 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 499 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 500 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 501 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 502 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 503 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 504 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 505 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 506 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 507 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 508 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 509 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 510 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 511 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 512 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 513 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 514 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 515 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 516 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 517 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 518 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 519 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 520 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 521 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 522 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 523 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 524 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 525 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 526 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 527 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 528 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 529 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 530 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 531 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 532 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 533 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 534 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 535 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 536 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 537 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 538 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 539 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 540 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 541 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 542 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 543 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 544 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 545 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 546 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 547 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 548 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 549 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 550 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 551 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 552 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 553 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 554 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 555 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 556 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 557 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 558 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 559 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 560 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 561 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 562 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 563 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 564 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 565 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 566 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 567 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 568 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 569 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 570 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 571 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 572 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 573 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 574 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 575 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 576 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 577 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 578 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 579 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 580 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 581 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 582 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 583 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 584 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 585 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 586 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 587 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 588 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 589 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 590 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 591 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 592 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 593 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 594 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 595 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 596 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 597 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 598 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 599 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 600 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 601 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 602 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 603 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 604 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 605 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 606 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 607 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 608 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 609 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 610 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 611 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 612 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 613 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 614 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 615 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
