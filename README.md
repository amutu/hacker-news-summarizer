# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-20.md)

*最后自动更新时间: 2026-12-20 06:42:23*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 2 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 3 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 4 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 5 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 6 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 7 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 8 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 9 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 10 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 11 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 12 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 13 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 14 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 15 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 16 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 17 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 18 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 19 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 20 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 21 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 22 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 23 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 24 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 25 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 26 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 27 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 28 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 29 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 30 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 31 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 32 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 33 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 34 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 35 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 36 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 37 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 38 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 39 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 40 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 41 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 42 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 43 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 44 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 45 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 46 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 47 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 48 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 49 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 50 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 51 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 52 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 53 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 54 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 55 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 56 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 57 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 58 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 59 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 60 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 61 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 62 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 63 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 64 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 65 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 66 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 67 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 68 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 69 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 70 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 71 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 72 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 73 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 74 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 75 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 76 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 77 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 78 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 79 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 80 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 81 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 82 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 83 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 84 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 85 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 86 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 87 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 88 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 89 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 90 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 91 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 92 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 93 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 94 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 95 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 96 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 97 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 98 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 99 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 100 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 101 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 102 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 103 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 104 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 105 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 106 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 107 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 108 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 109 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 110 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 111 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 112 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 113 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 114 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 115 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 116 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 117 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 118 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 119 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 120 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 121 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 122 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 123 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 124 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 125 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 126 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 127 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 128 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 129 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 130 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 131 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 132 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 133 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 134 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 135 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 136 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 137 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 138 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 139 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 140 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 141 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 142 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 143 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 144 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 145 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 146 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 147 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 148 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 149 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 150 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 151 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 152 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 153 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 154 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 155 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 156 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 157 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 158 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 159 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 160 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 161 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 162 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 163 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 164 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 165 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 166 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 167 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 168 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 169 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 170 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 171 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 172 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 173 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 174 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 175 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 176 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 177 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 178 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 179 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 180 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 181 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 182 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 183 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 184 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 185 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 186 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 187 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 188 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 189 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 190 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 191 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 192 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 193 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 194 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 195 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 196 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 197 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 198 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 199 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 200 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 201 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 202 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 203 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 204 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 205 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 206 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 207 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 208 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 209 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 210 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 211 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 212 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 213 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 214 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 215 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 216 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 217 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 218 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 219 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 220 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 221 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 222 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 223 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 224 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 225 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 226 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 227 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 228 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 229 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 230 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 231 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 232 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 233 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 234 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 235 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 236 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 237 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 238 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 239 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 240 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 241 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 242 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 243 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 244 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 245 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 246 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 247 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 248 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 249 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 250 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 251 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 252 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 253 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 254 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 255 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 256 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 257 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 258 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 259 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 260 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 261 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 262 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 263 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 264 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 265 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 266 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 267 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 268 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 269 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 270 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 271 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 272 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 273 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 274 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 275 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 276 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 277 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 278 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 279 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 280 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 281 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 282 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 283 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 284 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 285 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 286 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 287 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 288 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 289 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 290 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 291 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 292 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 293 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 294 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 295 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 296 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 297 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 298 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 299 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 300 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 301 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 302 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 303 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 304 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 305 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 306 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 307 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 308 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 309 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 310 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 311 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 312 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 313 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 314 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 315 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 316 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 317 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 318 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 319 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 320 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 321 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 322 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 323 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 324 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 325 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 326 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 327 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 328 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 329 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 330 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 331 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 332 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 333 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 334 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 335 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 336 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 337 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 338 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 339 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 340 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 341 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 342 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 343 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 344 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 345 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 346 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 347 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 348 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 349 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 350 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 351 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 352 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 353 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 354 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 355 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 356 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 357 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 358 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 359 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 360 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 361 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 362 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 363 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 364 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 365 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 366 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 367 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 368 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 369 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 370 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 371 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 372 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 373 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 374 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 375 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 376 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 377 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 378 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 379 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 380 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 381 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 382 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 383 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 384 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 385 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 386 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 387 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 388 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 389 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 390 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 391 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 392 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 393 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 394 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 395 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 396 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 397 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 398 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 399 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 400 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 401 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 402 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 403 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 404 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 405 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 406 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 407 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 408 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 409 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 410 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 411 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 412 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 413 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 414 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 415 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 416 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 417 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 418 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 419 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 420 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 421 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 422 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 423 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 424 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 425 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 426 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 427 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 428 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 429 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 430 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 431 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 432 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 433 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 434 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 435 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 436 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 437 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 438 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 439 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 440 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 441 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 442 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 443 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 444 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 445 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 446 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 447 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 448 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 449 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 450 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 451 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 452 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 453 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 454 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 455 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 456 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 457 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 458 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 459 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 460 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 461 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 462 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 463 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 464 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 465 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 466 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 467 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 468 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 469 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 470 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 471 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 472 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 473 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 474 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 475 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 476 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 477 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 478 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 479 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 480 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 481 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 482 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 483 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 484 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 485 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 486 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 487 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 488 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 489 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 490 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 491 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 492 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 493 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 494 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 495 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 496 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 497 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 498 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 499 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 500 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 501 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 502 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 503 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 504 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 505 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 506 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 507 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 508 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 509 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 510 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 511 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 512 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 513 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 514 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 515 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 516 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 517 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 518 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 519 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 520 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 521 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 522 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 523 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 524 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 525 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 526 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 527 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 528 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 529 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 530 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 531 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 532 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 533 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 534 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 535 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 536 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 537 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 538 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 539 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 540 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 541 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 542 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 543 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 544 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 545 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 546 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 547 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 548 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 549 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 550 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 551 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 552 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 553 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 554 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 555 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 556 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 557 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 558 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 559 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 560 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 561 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 562 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 563 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 564 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 565 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 566 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 567 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 568 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 569 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 570 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 571 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 572 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 573 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 574 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 575 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 576 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 577 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 578 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 579 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 580 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 581 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 582 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 583 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 584 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 585 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 586 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 587 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 588 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 589 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 590 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 591 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 592 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 593 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 594 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 595 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 596 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 597 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 598 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 599 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 600 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 601 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 602 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 603 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 604 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 605 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 606 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 607 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 608 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 609 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 610 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 611 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 612 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 613 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 614 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 615 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 616 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 617 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 618 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 619 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 620 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 621 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 622 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 623 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 624 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 625 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 626 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 627 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 628 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 629 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 630 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 631 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 632 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 633 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 634 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 635 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 636 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
