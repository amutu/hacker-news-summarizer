# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-29.md)

*最后自动更新时间: 2026-12-29 06:42:02*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 2 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 3 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 4 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 5 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 6 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 7 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 8 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 9 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 10 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 11 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 12 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 13 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 14 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 15 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 16 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 17 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 18 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 19 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 20 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 21 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 22 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 23 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 24 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 25 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 26 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 27 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 28 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 29 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 30 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 31 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 32 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 33 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 34 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 35 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 36 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 37 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 38 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 39 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 40 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 41 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 42 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 43 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 44 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 45 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 46 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 47 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 48 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 49 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 50 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 51 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 52 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 53 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 54 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 55 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 56 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 57 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 58 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 59 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 60 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 61 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 62 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 63 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 64 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 65 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 66 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 67 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 68 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 69 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 70 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 71 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 72 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 73 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 74 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 75 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 76 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 77 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 78 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 79 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 80 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 81 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 82 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 83 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 84 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 85 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 86 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 87 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 88 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 89 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 90 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 91 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 92 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 93 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 94 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 95 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 96 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 97 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 98 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 99 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 100 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 101 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 102 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 103 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 104 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 105 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 106 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 107 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 108 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 109 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 110 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 111 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 112 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 113 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 114 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 115 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 116 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 117 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 118 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 119 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 120 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 121 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 122 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 123 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 124 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 125 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 126 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 127 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 128 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 129 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 130 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 131 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 132 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 133 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 134 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 135 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 136 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 137 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 138 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 139 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 140 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 141 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 142 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 143 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 144 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 145 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 146 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 147 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 148 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 149 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 150 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 151 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 152 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 153 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 154 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 155 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 156 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 157 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 158 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 159 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 160 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 161 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 162 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 163 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 164 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 165 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 166 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 167 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 168 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 169 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 170 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 171 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 172 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 173 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 174 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 175 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 176 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 177 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 178 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 179 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 180 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 181 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 182 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 183 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 184 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 185 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 186 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 187 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 188 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 189 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 190 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 191 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 192 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 193 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 194 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 195 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 196 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 197 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 198 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 199 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 200 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 201 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 202 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 203 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 204 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 205 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 206 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 207 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 208 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 209 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 210 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 211 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 212 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 213 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 214 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 215 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 216 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 217 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 218 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 219 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 220 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 221 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 222 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 223 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 224 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 225 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 226 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 227 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 228 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 229 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 230 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 231 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 232 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 233 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 234 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 235 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 236 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 237 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 238 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 239 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 240 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 241 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 242 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 243 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 244 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 245 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 246 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 247 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 248 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 249 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 250 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 251 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 252 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 253 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 254 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 255 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 256 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 257 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 258 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 259 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 260 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 261 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 262 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 263 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 264 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 265 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 266 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 267 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 268 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 269 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 270 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 271 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 272 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 273 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 274 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 275 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 276 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 277 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 278 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 279 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 280 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 281 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 282 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 283 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 284 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 285 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 286 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 287 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 288 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 289 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 290 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 291 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 292 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 293 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 294 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 295 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 296 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 297 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 298 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 299 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 300 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 301 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 302 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 303 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 304 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 305 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 306 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 307 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 308 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 309 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 310 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 311 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 312 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 313 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 314 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 315 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 316 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 317 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 318 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 319 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 320 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 321 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 322 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 323 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 324 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 325 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 326 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 327 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 328 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 329 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 330 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 331 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 332 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 333 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 334 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 335 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 336 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 337 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 338 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 339 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 340 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 341 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 342 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 343 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 344 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 345 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 346 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 347 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 348 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 349 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 350 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 351 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 352 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 353 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 354 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 355 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 356 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 357 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 358 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 359 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 360 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 361 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 362 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 363 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 364 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 365 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 366 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 367 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 368 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 369 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 370 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 371 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 372 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 373 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 374 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 375 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 376 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 377 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 378 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 379 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 380 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 381 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 382 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 383 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 384 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 385 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 386 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 387 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 388 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 389 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 390 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 391 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 392 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 393 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 394 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 395 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 396 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 397 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 398 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 399 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 400 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 401 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 402 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 403 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 404 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 405 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 406 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 407 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 408 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 409 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 410 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 411 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 412 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 413 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 414 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 415 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 416 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 417 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 418 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 419 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 420 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 421 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 422 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 423 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 424 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 425 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 426 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 427 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 428 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 429 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 430 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 431 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 432 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 433 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 434 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 435 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 436 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 437 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 438 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 439 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 440 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 441 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 442 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 443 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 444 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 445 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 446 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 447 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 448 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 449 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 450 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 451 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 452 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 453 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 454 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 455 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 456 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 457 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 458 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 459 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 460 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 461 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 462 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 463 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 464 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 465 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 466 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 467 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 468 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 469 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 470 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 471 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 472 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 473 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 474 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 475 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 476 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 477 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 478 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 479 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 480 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 481 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 482 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 483 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 484 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 485 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 486 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 487 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 488 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 489 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 490 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 491 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 492 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 493 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 494 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 495 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 496 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 497 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 498 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 499 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 500 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 501 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 502 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 503 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 504 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 505 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 506 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 507 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 508 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 509 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 510 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 511 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 512 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 513 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 514 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 515 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 516 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 517 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 518 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 519 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 520 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 521 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 522 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 523 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 524 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 525 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 526 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 527 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 528 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 529 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 530 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 531 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 532 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 533 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 534 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 535 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 536 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 537 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 538 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 539 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 540 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 541 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 542 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 543 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 544 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 545 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 546 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 547 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 548 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 549 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 550 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 551 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 552 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 553 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 554 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 555 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 556 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 557 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 558 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 559 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 560 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 561 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 562 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 563 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 564 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 565 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 566 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 567 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 568 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 569 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 570 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 571 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 572 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 573 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 574 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 575 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 576 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 577 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 578 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 579 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 580 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 581 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 582 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 583 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 584 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 585 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 586 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 587 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 588 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 589 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 590 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 591 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 592 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 593 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 594 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 595 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 596 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 597 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 598 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 599 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 600 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 601 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 602 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 603 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 604 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 605 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 606 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 607 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 608 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 609 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 610 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 611 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 612 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 613 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 614 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 615 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 616 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 617 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 618 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 619 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 620 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 621 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 622 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 623 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 624 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 625 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 626 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 627 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 628 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 629 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 630 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 631 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 632 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 633 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 634 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 635 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 636 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 637 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 638 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 639 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 640 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 641 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 642 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 643 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 644 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 645 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
