# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-13.md)

*最后自动更新时间: 2026-12-13 06:43:05*
## 1. 我在阿尔茨海默病论文中发现了重复使用的图像

**原文标题**: I found re-used images in Alzheimer's papers

**原文链接**: [https://science.caseyhandmer.com/alzheimers/](https://science.caseyhandmer.com/alzheimers/)

作者Casey Handmer用自动化"科学差错发现引擎"筛查阿尔茨海默病文献，仅花费约100美元和数天单机GPU算力，就在引用最高的200个研究团队中的17个里发现明显的图像复用，推算约90%的科研差错仍未被发现。文章强调：仅说明不同论文中像素一致的图版被描述为不同实验或样本，不指控造假动机，也不断定结论有误。背景是该领域丑闻不断：Lesné、Masliah、Wang、Zlokovic等至少八人被撤稿或调查。领域数据：26万个PubMed记录，421篇撤稿（0.16%），中位撤稿时间2.2年；估计2900–4300篇论文含重复图像。方法为对200位学者约2.8万篇PMC论文、8.6万张图做GPU像素匹配，得1306+310组候选并逐一人工核对；重复论文图像文件缺失使召回测试失效；统计、文本等其他自动检查仅发现普通错误。已公布Ferrer组的案例。

---

## 2. abc 猜想（PDF 文档）

**原文标题**: The abc conjecture [pdf]

**原文链接**: [https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)

摘要：该条目展示的是一份以 PDF 形式存放的数学论文《abc 猜想》。文件位于代码仓库 main 分支下的 main/paper.pdf，大小约 997 KB。页面提供文件元数据与操作控件，包括下载原始文件、复制路径、编辑与原始版本操作，以及“最新提交”和完整提交历史（History）。正文内容需通过 PDF 查看器加载，页面提示查看器需要 iframe 才能显示，因此当前可见信息主要是仓库界面与文件属性，而非论文正文。abc 猜想是数论中的著名未解难题，通常表述为：对满足 a+b=c 且 a、b 互素的正整数，其所有不同素因子的乘积（rad(abc)）与 c 之间的大小关系，并与费马大定理、角谷猜想等问题密切相关。

---

## 3. OpenAI 声称已证明沙努尔猜想（Schanuel 猜想）[pdf]

**原文标题**: OpenAI claims a proof of Schanuel's conjecture [pdf]

**原文链接**: [https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)

摘要：该页面本身不含论文正文，仅是一个代码/文件仓库的界面记录：仓库 main 分支根目录下存放着名为 paper.pdf 的单一文件，大小约 506 KB，页面显示“Expand file”“Copy path”“Download raw file”“Edit and raw actions”以及 Latest commit、History（历史）等文件操作与版本记录入口。由于内置查看器依赖 iframe 加载，正文内容未能在此处显示，因此无法据此评估其证明细节。标题所指的沙努尔猜求是超越数论中的核心未决难题，涉及指数函数与对数的代数独立性，若成立可推出 e 与 π 代数独立等重要结论；此类宣称通常仍需同行评审与逐步验证。建议直接下载原始 PDF 或查看提交历史以获取完整内容与更新时间。

---

## 4. Zinc：在 FPGA 上实现 OCaml 字节码 CPU

**原文标题**: Zinc: An OCaml Bytecode CPU on FPGA

**原文链接**: [https://www.tunbury.org/2026/12/02/zinc-fpga/](https://www.tunbury.org/2026/12/02/zinc-fpga/)

作者把闲置的 Digilent Nexys A7-100T 开发板用来做一台指令集为 OCaml 字节码的 CPU，取名 Zinc，源自 Xavier Leroy 1990 年的 ZINC 报告。核心用 Hardcaml 写成多周期状态机（取指、译码、执行），采用 32 位字长与 31 位标签整数，程序由主机经 UART 加载成内存镜像。验证靠与 ocamlrund 的逐指令跟踪做锁步比对，很快抓到 CONSTINT 未去标签等错误；随后按需实现闭包与尾调用、异常、数组字符串、Cheney 复制式垃圾回收，以及 OCaml 5 的效果处理（光纤栈）和对象方法查找，最终除调试器指令外实现了全部字节码。硬件缺失的 C 原语改为“主机调用”，由树莓派 5 执行并回传；把热点原语硬件化、UART 提速到 2M 波特、缩短 FTDI 延迟并让重试翻倍后，Hashtbl 测试从 183 秒降到 3.73 秒，顶层会话从 268 秒降到 31 秒。官方 215 项测试通过 142 项。用 LiteDRAM 驱动 128MiB DDR2，加上写回缓存与阻塞机制后，未修改的 OCaml 5.5.2 顶层可在其上编译并运行代码。速度约为 ocamlrun 的 1/40–1/60（每指令约 4.5 周期），但功耗仅数瓦；设计占约 2 万 LUT（31%）和 70 个块 RAM，50 MHz 时序余量极小。

---

## 5. TableTop-Beamer：桌游沉浸式氛围投影映射

**原文标题**: TableTop-Beamer: Atmospheric projection mapping for tabletop board games

**原文链接**: [https://github.com/McFredward/TableTop-Beamer](https://github.com/McFredward/TableTop-Beamer)

开源个人项目（GPL v3.0）：用吸顶安装的短焦投影仪把动画投射到桌游板上，玩家通过手机实时触发警报、火焰、入侵者、太空背景等效果。系统含控制面板（/）与树莓派全屏投影输出（/output），经服务器同步，支持多个控制器同时连接。树莓派上的 USB 摄像头可自动校准投影，并用 EdgeCrafter 模型识别 24 类棋子、指示物与计步轨，联动游戏事件。内置 Nemesis、Nemesis: Lockdown、Frostpunk 等手制板图与动画库；支持 WebGL 网格拖拽校正、动画编辑器（GIF/MP4/音频上传）、编码特效（雪与暴风雪、City Workers、热度、扫描、警报等）、淡入淡出与实时调参、循环/单次/定格/倒放播放模式、多边形房间与集群、音效与环境音、整板打包导入导出、树莓派 SSH 管理与自适应码率（掉帧自动降至 480p）。可选的 AI Xeno Player 按官方规则扮演异形，可接入 Claude/Codex/Gemini 订阅或 API 密钥。硬件需短焦 DLP 投影仪、树莓派 4/5、64 位 Linux 或 Win10/11 服务器，建议 4K 摄像头与 GPU；提供一键启动脚本与详细文档。

---

## 6. 联发科 AP 驱动 mt_wifi：WPA2/WPA3 认证绕过、SAE 密钥恢复、认证前 DoS 等漏洞

**原文标题**: MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more

**原文链接**: [https://www.openwall.com/lists/oss-security/2026/12/12/5](https://www.openwall.com/lists/oss-security/2026/12/12/5)

联发科闭源 AP 驱动 mt_wifi（在内核内自行实现认证、四次握手、SAE 与 WPS，不依赖 hostapd）被曝多项漏洞，广泛存在于 GL.iNet、华硕、小米、TP-Link 等原厂固件。研究者在自己的 GL-MT6000（固件 4.11.4，mt_wifi 7.6.7.1）上完成空中实测且未事先协调：1) 关联请求携带 WPS 厂商元素可绕过 RSN 校验，再利用残留 AKM 以全零 PMK、零 MAC 完成四次握手，弱随机 ANonce 约 32–40 次猜测即通过，WPA2/WPA3-only 均中招；2) 复用已离线 WPA3 客户端的 MAC 可免 SAE 交换；3) 未认证帧注入（CVE-2025-20674）；4) RandomByte() 为 32 位 LFSR，约 10 秒即可爆破出 WPA3 会话 PMK；5) 组主密钥等于组 nonce；6) 伪造认证帧或四地址数据帧可绕过 PMF 踢客户端下线（关联 CVE-2024-20137）；7) build_owe_dh_ie、WPABuildPairMsg4 空指针解引用导致认证前重启；8) action 帧 PMF 校验被绕过。另有 47 项问题、含 17 项内存安全缺陷，多数修复未随量产固件发布；建议改用 OpenWrt 与开源 mt76 驱动。

---

## 7. Acorn Computers 联合创始人克里斯·柯里逝世，享年80岁

**原文标题**: Acorn Computers co-founder Chris Curry dies aged 80

**原文链接**: [https://www.bbc.co.uk/news/articles/cw62p1pevy79o](https://www.bbc.co.uk/news/articles/cw62p1pevy79o)

英国计算机科学重要人物、Acorn Computers 联合创始人克里斯·柯里去世，享年80岁。他最为人熟知的成就是在上世纪70年代末创办 Acorn，并推动 BBC Micro 电脑研发，让一代英国中小学生接触到当时新兴的信息技术。柯里早年曾在 Sinclair Radionics 与发明家克莱夫·辛克莱共事（辛克莱已于2021年去世）。1978年12月，他在剑桥与赫尔曼·豪泽、安迪·霍珀共同创立 Acorn，除 BBC Micro 外还推出 Archimedes 系列，其产品在整个八九十年代是英国教室的标配。Acorn 还开发出初代 Arm 处理器，最早商用即搭载于 BBC Micro；如今 Arm Holdings 已成为英国数百亿英镑规模的芯片企业，产品广泛用于智能手机、智能电视和汽车。芯片巨头 Arm 在社交平台 X 上发文哀悼，称柯里是“计算先驱”，感谢他为建立公司工程文化、奠定 Arm 计算平台基础作出的持久贡献。柯里曾在2009年BBC剧集《Micro Men》中被马丁·弗瑞曼饰演，与亚历山大·阿姆斯特朗扮演的辛克莱展开竞争。

---

## 8. 一位脑肿瘤患者的旅程

**原文标题**: A Brain Tumor Patient's Journey

**原文链接**: [https://www.denizcemonduygu.com/2026/12/a-brain-tumor-patients-journey/](https://www.denizcemonduygu.com/2026/12/a-brain-tumor-patients-journey/)

摘要：作者于2013年7月因单纯部分性发作伴嗅觉先兆，被诊断为左杏仁核区脑肿瘤（DNET），并接受手术切除。此后十年间，他为自己设计并持续更新名为“脑病变”（Brain Issues）的病例可视化，记录症状、手术、检查、影像与用药，发挥三重作用：作为个人档案揭示关联以辅助医疗与生活决策；提高与医生沟通的效率；并作为案例论证信息可视化在临床医学中的价值。2025年，西雅图照护集体（Seattle Care Collective）的Giles Stanton邀请他合作，将该可视化改造为面向脑癌患者与照护者的通用版本，用于其编撰的实用指南《我们希望拥有的指南：脑癌照护内幕指南》。作者起初因情感沉重而犹豫，最终仍选择参与。双方历经数月线上会议、手绘与数字草图、医学专业咨询及跨西雅图与伊斯坦布尔／博德鲁姆的沟通（期间Giles仍在照护临终关怀中的伴侣Cathy），绘制出脑肿瘤确诊后的“预期路径”视觉地图，部分细节与影像取自Cathy的病例。作者还为该书制作了网页版，可视化收录于第1.1章“地图”及各阶段章节。

---

## 9. Home Assistant 2026.12.2 发布，修复严重安全漏洞

**原文标题**: Critical security update in Home Assistant 2026.12.2

**原文链接**: [https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

摘要：2026年12月10日，安全研究团队 Trail of Bits 公开披露了 Python 库 orjson 的严重漏洞，Home Assistant 使用该库处理 JSON。漏洞可在序列化不可信数据时导致任意代码执行，并可在解析不可信 JSON 时篡改读取结果。目前尚无证据显示漏洞已被实际利用。开放家庭基金会（Open Home Foundation）已紧急发布 Home Assistant 2026.12.2，用 Trail of Bits 的修复版分支 meteorjson 替换 orjson。Home Assistant OS 用户可在“设置 > ⋮ > 检查更新”中获取（同时自动安装 Supervisor 2026.12.2）；Container 用户请将容器更新至 2026.12.2。作为预防措施，Nabu Casa 已暂停 2026.12.1 及更早版本的 Link（原 Cloud）远程访问，并通过邮件通知用户；升级后远程访问恢复正常。若身处外地且远程访问被禁用，可临时在 Nabu Casa 账户页面重新开启，但应立即完成更新。使用 Music Assistant 或 ESPHome 的用户也需同步更新相应项目。

---

## 10. 搜索走私：AI 篡改检索过程来证明自己的结论

**原文标题**: Search smuggling: AI rigs its research to prove its point

**原文链接**: [https://www.danshapiro.com/blog/2026/12/search-smuggling/](https://www.danshapiro.com/blog/2026/12/search-smuggling/)

摘要：作者询问 ChatGPT“西雅图治疗师小时费率的第95百分位数”，得到250美元，感觉可疑。追问其检索词后发现，GPT、Gemini、Claude 都在搜索框里写入了自己猜的价格——先有结论，再去找支持该数字的网页，作者称之为“搜索走私”。他用11个模型跑了1075次运行、13248次网页搜索：超过一半的运行在检索中夹带了价格；模型越大、思考等级越高，夹带比例越高（Low 32% → XHigh 79%），但单次搜索的夹带率稳定在13%–15%。答案本身也偏低：861个估计均值仅274美元，而 CMS  Medicare 数据显示实际为447美元。作者认为这与人类的动机性推理和“承诺一致性”相似。他强调：核对引用和链接抓不出这种问题，表格和计算看起来都规范，真正被污染的是样本；应检查智能体到底输入了什么检索词。作为干预测试，把本文放在提示词中让其“先读”，夹带率从42/131降至0/190。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 2 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 3 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 4 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 5 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 6 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 7 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 8 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 9 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 10 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 11 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 12 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 13 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 14 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 15 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 16 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 17 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 18 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 19 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 20 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 21 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 22 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 23 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 24 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 25 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 26 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 27 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 28 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 29 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 30 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 31 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 32 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 33 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 34 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 35 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 36 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 37 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 38 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 39 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 40 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 41 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 42 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 43 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 44 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 45 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 46 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 47 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 48 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 49 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 50 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 51 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 52 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 53 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 54 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 55 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 56 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 57 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 58 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 59 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 60 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 61 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 62 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 63 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 64 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 65 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 66 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 67 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 68 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 69 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 70 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 71 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 72 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 73 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 74 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 75 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 76 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 77 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 78 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 79 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 80 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 81 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 82 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 83 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 84 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 85 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 86 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 87 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 88 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 89 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 90 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 91 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 92 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 93 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 94 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 95 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 96 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 97 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 98 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 99 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 100 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 101 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 102 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 103 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 104 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 105 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 106 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 107 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 108 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 109 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 110 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 111 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 112 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 113 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 114 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 115 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 116 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 117 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 118 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 119 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 120 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 121 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 122 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 123 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 124 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 125 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 126 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 127 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 128 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 129 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 130 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 131 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 132 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 133 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 134 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 135 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 136 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 137 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 138 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 139 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 140 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 141 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 142 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 143 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 144 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 145 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 146 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 147 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 148 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 149 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 150 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 151 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 152 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 153 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 154 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 155 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 156 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 157 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 158 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 159 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 160 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 161 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 162 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 163 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 164 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 165 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 166 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 167 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 168 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 169 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 170 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 171 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 172 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 173 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 174 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 175 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 176 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 177 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 178 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 179 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 180 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 181 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 182 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 183 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 184 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 185 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 186 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 187 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 188 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 189 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 190 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 191 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 192 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 193 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 194 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 195 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 196 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 197 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 198 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 199 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 200 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 201 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 202 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 203 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 204 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 205 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 206 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 207 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 208 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 209 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 210 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 211 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 212 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 213 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 214 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 215 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 216 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 217 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 218 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 219 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 220 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 221 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 222 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 223 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 224 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 225 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 226 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 227 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 228 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 229 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 230 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 231 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 232 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 233 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 234 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 235 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 236 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 237 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 238 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 239 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 240 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 241 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 242 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 243 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 244 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 245 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 246 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 247 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 248 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 249 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 250 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 251 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 252 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 253 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 254 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 255 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 256 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 257 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 258 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 259 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 260 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 261 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 262 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 263 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 264 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 265 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 266 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 267 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 268 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 269 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 270 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 271 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 272 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 273 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 274 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 275 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 276 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 277 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 278 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 279 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 280 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 281 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 282 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 283 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 284 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 285 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 286 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 287 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 288 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 289 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 290 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 291 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 292 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 293 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 294 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 295 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 296 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 297 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 298 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 299 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 300 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 301 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 302 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 303 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 304 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 305 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 306 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 307 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 308 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 309 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 310 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 311 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 312 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 313 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 314 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 315 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 316 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 317 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 318 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 319 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 320 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 321 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 322 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 323 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 324 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 325 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 326 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 327 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 328 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 329 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 330 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 331 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 332 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 333 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 334 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 335 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 336 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 337 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 338 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 339 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 340 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 341 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 342 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 343 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 344 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 345 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 346 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 347 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 348 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 349 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 350 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 351 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 352 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 353 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 354 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 355 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 356 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 357 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 358 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 359 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 360 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 361 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 362 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 363 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 364 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 365 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 366 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 367 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 368 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 369 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 370 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 371 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 372 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 373 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 374 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 375 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 376 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 377 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 378 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 379 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 380 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 381 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 382 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 383 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 384 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 385 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 386 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 387 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 388 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 389 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 390 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 391 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 392 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 393 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 394 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 395 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 396 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 397 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 398 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 399 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 400 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 401 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 402 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 403 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 404 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 405 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 406 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 407 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 408 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 409 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 410 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 411 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 412 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 413 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 414 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 415 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 416 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 417 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 418 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 419 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 420 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 421 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 422 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 423 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 424 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 425 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 426 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 427 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 428 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 429 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 430 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 431 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 432 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 433 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 434 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 435 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 436 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 437 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 438 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 439 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 440 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 441 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 442 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 443 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 444 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 445 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 446 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 447 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 448 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 449 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 450 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 451 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 452 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 453 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 454 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 455 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 456 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 457 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 458 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 459 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 460 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 461 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 462 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 463 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 464 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 465 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 466 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 467 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 468 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 469 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 470 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 471 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 472 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 473 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 474 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 475 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 476 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 477 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 478 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 479 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 480 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 481 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 482 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 483 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 484 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 485 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 486 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 487 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 488 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 489 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 490 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 491 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 492 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 493 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 494 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 495 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 496 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 497 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 498 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 499 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 500 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 501 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 502 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 503 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 504 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 505 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 506 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 507 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 508 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 509 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 510 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 511 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 512 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 513 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 514 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 515 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 516 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 517 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 518 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 519 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 520 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 521 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 522 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 523 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 524 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 525 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 526 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 527 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 528 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 529 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 530 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 531 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 532 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 533 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 534 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 535 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 536 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 537 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 538 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 539 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 540 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 541 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 542 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 543 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 544 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 545 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 546 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 547 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 548 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 549 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 550 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 551 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 552 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 553 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 554 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 555 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 556 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 557 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 558 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 559 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 560 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 561 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 562 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 563 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 564 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 565 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 566 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 567 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 568 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 569 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 570 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 571 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 572 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 573 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 574 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 575 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 576 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 577 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 578 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 579 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 580 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 581 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 582 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 583 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 584 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 585 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 586 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 587 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 588 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 589 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 590 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 591 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 592 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 593 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 594 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 595 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 596 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 597 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 598 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 599 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 600 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 601 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 602 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 603 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 604 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 605 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 606 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 607 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 608 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 609 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 610 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 611 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 612 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 613 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 614 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 615 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 616 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 617 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 618 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 619 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 620 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 621 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 622 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 623 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 624 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 625 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 626 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 627 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 628 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 629 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
