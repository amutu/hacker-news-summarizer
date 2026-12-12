# Hacker News 热门文章摘要 (2026-12-13)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. Sony's Camera BootROM Backdoor

**原文标题**: Sony's Camera BootROM Backdoor

**原文链接**: [https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html](https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html)

文章之前已经处理过

---

## 12. Show HN：把旧 iPad 变成全天候常亮的墙面仪表盘

**原文标题**: Show HN: Turning an old iPad into an always-on wall dashboard

**原文链接**: [https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html)

摘要：作者有一台卡在 iOS 12.5.7 的 iPad mini 2（A7 芯片、1GB 内存），因系统太旧无法安装现代 App，于是开发了开源网页版仪表盘 Glance，专为老旧 iPad 长期挂机设计：Preact 编译成 ES5 包（约 127KB 压缩）、避开 module 脚本陷阱、兼容 Safari 12 的 CSS、提供静态模式降温、离线缓存与凌晨 3:30 静默刷新。仪表盘共六页可自动轮播（也可滑动切换）：天气与世界时钟（Open-Meteo 免密钥，背景天空随昼夜与月相变化）、股票行情（Yahoo Finance，盘中加快轮询、图表可拖动）、日历（私密 .ics/webcal 链接、美国节假日与农历）、实时世界地图（昼夜、极光、ISS 轨道、地震与台风、汇率）、RSS 新闻（可加二维码与可选 Gemini AI 摘要）、Google Photos 相册（共享链接需保密，含节日主题）。夜间进入 11 点至 7 点的环境模式，显示模拟时钟并减少动画与轮询。部署可选 Vercel 免费托管（设置 GLANCE_PASSCODE 与 GLANCE_SESSION_SECRET 加 4 位 PIN）或本地 Node 18+ 与 Go 1.23 运行。iPad 端通过“添加到主屏幕”全屏使用，关闭自动锁定并插电。另有原生 iPadOS 版 Solari 可选。

---

## 13. Show HN：通过写入传感器的 I²C 总线，修复被锁死的宜家空气监测仪

**原文标题**: Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus

**原文链接**: [https://github.com/tuct/alpstuga-esphome](https://github.com/tuct/alpstuga-esphome)

项目为宜家 ALPSTUGA 空气质量监测仪加装 Seeed XIAO ESP32-C3，在不破坏原厂固件的前提下修正温度读数并通过 Wi-Fi 上报数据。ALPSTUGA 温度偏高约 1.7 °C 且无法校正，而内置 Sensirion SEN63C 支持温度偏移。EFR32MG24 主控以 I²C 地址 0x6B 访问传感器；SEN6x 提供 5 个偏移槽（命令 0x60B2，效果叠加）。XIAO 作为第二主控接入总线：用中断监听 START，被动解码主控的测量读取（0x0471）、偏移写入与传感器复位（0xD304），待总线静默 300 ms 后带仲裁写入第 2 槽，并在传感器复位后、启动 30 秒及每 60 分钟重写。硬件仅需 4 根线：从传感器排线取 SDA、SCL、GND，从 USB-C 焊点取 5 V；不得外加上下拉电阻，必须共地，且不能同时用 USB 与 5 V 供电。偏移在 Home Assistant 中调节，示例为 −5 °C（含 XIAO 自身发热），时间常数默认 1500 s。宜家固件、显示屏、按键与 Matter over Thread 均照常工作，但无法控制显示屏开关；改装void保修，项目为 MIT 许可。

---

## 14. 《解构创造力》

**原文标题**: Deconstructing Creativity [pdf]

**原文链接**: [https://repository.essex.ac.uk/1280/1/Deconstructing_Creativity.pdf](https://repository.essex.ac.uk/1280/1/Deconstructing_Creativity.pdf)

摘要：所提供的文件仅为 PDF 原始字节流内容（含 %PDF-1.3 头部及多个 Flate 压缩的对象流，如 5、14、18、22、26 等 obj 对象），其中的正文均被压缩编码，未包含可直接识别的文字、段落或图表信息。因此无法据此提取文章的实际论点、结构与结论，也无法判断"创造力"在该文献中的具体定义、理论框架或实证依据。若需生成有意义的中文摘要，请提供已解压或可读的文本内容（例如复制正文文字、OCR 结果或纯文本版本），以便准确概括其核心观点与关键信息。

---

## 15. QEMU 在浪费你的时间

**原文标题**: QEMU is wasting your time

**原文链接**: [https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time](https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time)

摘要：NixOS 测试是 nixpkgs 中极具价值却少被利用的功能：用声明式配置定义系统，再通过 Python 与 QEMU 后端交互，类似更好用的 Docker Compose。但测试中大量时间花在等待上：nixos/tests 下 1662 个文件中 1424 个存在等待调用（wait_for_unit、sleep、wait_for_open_port 等）。以 atd 测试为例，因 at 精度为 1 分钟，只能 sleep 1.5 分钟，而 QEMU 必须真实等待（QEMU 虽可用 -icount sleep=off 快进空闲，但需纯软件模拟指令，反而更慢）。Rewind 是一个确定性虚拟机，其时钟由客户机行为驱动：空闲时直接跳到下一个定时器，时间变为虚拟时间。客户机仍经历完整时间流逝，但你不需真实等待——91 虚拟秒只需约 2 秒墙钟时间，加上打包镜像共约 5 秒。大量测试因此在 Rewind 中显著更快（如 atd、openssh、docker、samba 等）。Rewind 的初衷是复现与理解失败：运行确定、可重放调试，flaky 测试必现；rewind time 还能分析报告时间去向，如 92.2 秒中 98% 在 clock_nanosleep 睡眠，说明更快 CPU 无济于事。作者感谢 Kiara 将 Rewind 驱动上游到 nixpkgs，使多数测试无需额外配置即可获得速度与可复现性。结论：测试不需要更快的电脑，而需要更快的时钟。

---

## 16. 外交官如何看世界

**原文标题**: How Diplomats See the World

**原文链接**: [https://asteriskmag.com/issues/15/how-diplomats-see-the-world](https://asteriskmag.com/issues/15/how-diplomats-see-the-world)

作者曾在美外交系统任职，回忆一位同事为打入华盛顿党派圈而向媒体泄露不实消息，因“说权力者想听的话更易得机会”。她认为，国家安全体系运转良好时，是一台“分布式事实核查机器”。与追求戏剧性与负面、或旨在推动变革的新闻媒体和倡导组织不同，外交官追求小规模、审慎、准确的更新，目标是持续构建正确而乏味的世界模型。她任经济官员时以电水壶、足球等商品进口量作贫困代理指标，广泛依靠无意愿公开表态的从业者；外交电报需多方会签，迫使写作兼顾各方视角。以Sama公司为例，媒体报道常套用“科技恶行”框架，忽略当地劳动力市场脉络。该体系靠严格考试招募背景多元者、两三年轮岗与全球调动维持中立与专业；政务类任命者少且任期短，业务照常运转。缺陷在于量化数据运用不足、信息孤岛，如2002年伊拉克大规模杀伤性武器误判。

---

## 17. Show HN：构建点对点“互联网”

**原文标题**: Show HN: Building a peer to peer "internet"

**原文链接**: [https://github.com/plainprince/pwb](https://github.com/plainprince/pwb)

摘要：pwb（PlainWeb）是一个用 Rust 编写的无服务器、点对点网络，目标是取代传统 URL 和中心化搜索引擎。索引、排序、验证与域名分配全部由网络自身分片完成，没有中心服务器。系统域名 .plain 内置 search.plain、register.plain、chat.plain、nodes.plain 等协议页面；非官方命名空间（.pwb、.org、.com 等）由参与者用稀疏积分申领。项目分三层：pwb-web 编译站点为 .pwb 包，pwb-browser 负责解析渲染并默认走洋葱线路由，pwb-node 承担托管、索引、共识验证与中继。网络无内置引导列表，改为发布已签名的 deploy/join.json 描述符，列出 1 个种子节点，`pwb-node` 无需参数即可自动加入；扩容种子需维护者用发布密钥重签，贡献者提交链接并开 PR 即可。搜索、内容获取、聊天（E2EE、房间广播、送达确认）均可运行其上。作者强调隐私边界有限，详见安全模型文档，并声明仓库拒绝“AI 垃圾代码”。

---

## 18. Show HN：No Slop UI——让 AI 生成界面摆脱“AI 味”

**原文标题**: Show HN: No Slop UI

**原文链接**: [https://no-slop-ui.dev/](https://no-slop-ui.dev/)

摘要：No Slop UI 是一个免费的前端设计技能，可安装到 Claude Code、Codex 等编码智能体中，用来改善 AI 生成界面的通用化、模板化问题。页面以“同一发布队列页面”的改版前后对比（支持拖拽、桌面与手机切换）演示效果：改版前在 1280×800 下只显示三张发布卡片，仅告知“有一个发布被阻塞”，需滚动或筛选才能看到负责人；改版后 8 条发布全部可见，选中行显示 Maya Chen 负责审计日志导出，详情面板说明安全团队还需完成哪些事项才能上线。用户可复制示例提示词套用到自己的界面，如“保留数据与筛选，让被阻塞的发布、负责人和原因在桌面端同时可见，移动端保留状态与负责人并点击查看详情，并输出 1280×800 与 390×820 截图”。安装方式：`npx skills@1.10.1 add https://github.com/LeoStehlik/no-slop-ui --skill no-slop-ui`（需 Node.js 22.20+，在项目目录运行），或使用 `openclaw skills install @leostehlik/no-slop-ui`；也可只阅读技能规则或审查清单。站点还展示了应用同一规则的实际项目 WrenLore（Wiki）与 DoubleMint（矿池看板）及其设计决策。

---

## 19. 阻止《STOP CSAM 法案》

**原文标题**: Stop the STOP CSAM Act

**原文链接**: [https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/)

摘要： cryptography 学者马修·格林警告，美国国会已将“STOP CSAM 法案”悄然塞入《2027财年国防授权法》（NDAA）——该法案跨党派支持、极有可能通过。该条款并未直接授权政府无证搜查用户数据，而是取消苹果、谷歌等云服务商的责任豁免：若服务商不主动扫描用户内容，第三方可对其提起巨额诉讼。这实质构成对第四修正案保护的绕行，使“自愿扫描”变为强制，连端到端加密数据和个人备份也仅有极少例外。合规企业多半会部署不公开的、可日后更新的 AI 审查系统，逐一扫描相册照片，命中后需人工复核并强制上报 NCMEC，进而转交警方。格林指出，2021 年苹果曾拟扫描 iCloud 照片，遭公众强烈反对后放弃，此次是国会借诉讼压力“代为交付”。该法案目前因与 FISA 第 702 条续期法案纠缠而在众议院暂缓，且几乎未受主流关注。他呼吁选民致电网议员，尤其是参议院起草方（霍利、德宾、克洛布查尔、凯利、格拉斯利）及众议院关键人物迈克·罗杰斯与亚当·史密斯，强调美国人虽痛恨儿童性虐待，但更抗拒被当作嫌疑人对待。

---

## 20. 我们住在哪里，又不住在哪里

**原文标题**: Where we live, and where we don't

**原文链接**: [https://wherewelive.bogachev.fr/](https://wherewelive.bogachev.fr/)

交互式地图显示：约1公里网格内密度≥1人/平方公里才算“有人居住”，这类土地仅占全球陆地16%，容纳81.8亿人中的绝大多数（仅180万人住在更稀疏处）；若不计南极洲则为17.4%。其余土地几近无人，原因归为六类：过干、过冷、水域与湿地、太陡或太高，以及森林、农田牧场——后两类其实宜居却少人。一地可兼具多种原因，故各柱之和可超100%，而“原因环”按比例缩为100%。地图支持点选国家、切换投影、勾选原因筛选，并用197面等比例旗帜图比较各国宜居土地份额。密度分五档着色，柱高与密度成正比。另有“与首都比较”功能：以某点为心扩张圆环至圈内人口等于首都人口，衡量还需多少土地；城市按GHSL城市中心界定。数据源为GHS-POP 2025、ESA CCI 2015土地覆盖与世界银行边界（争议地区归实际管辖方）。

---

## 21. AI破解俄罗斯“末日电台”——最著名的数字电台之谜

**原文标题**: AI has cracked Russia's doomsday radio, the most famous numbers station

**原文链接**: [https://100toolkit.com/blog/uvb-76/](https://100toolkit.com/blog/uvb-76/)

摘要：文章围绕俄罗斯著名的“末日电台”（数字电台、俗称“广播塔”“警报器”）展开，介绍借助人工智能技术对其发布的密码信号进行解析与破解的成果。页面特别提供了一段可互动的实例音频：一位收听者在2023年11月20日莫斯科时间19时40分录制了这条加密播发内容。读者点击播放后，录音的每一部分会随朗读进度依次高亮显示；也可直接点按某一部分，查看该段在整套报文中所起的作用，从而直观了解这类神秘数字电台信号的构成方式与可能的含义。

---

## 22. Ptolemy——面向 Apple Silicon 的 3D 加速 Mac OS 9 与 Mac OS X 模拟器

**原文标题**: Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon

**原文链接**: [https://github.com/dadanobel/ptolemy](https://github.com/dadanobel/ptolemy)

Ptolemy 1.0 beta 6 是面向 Apple Silicon 的 PowerPC Mac 模拟器，可未经修改地运行 Mac OS 9.2.2 与 Mac OS X 10.0–10.5（Leopard），需用户自备系统光盘镜像，自身不含任何 Apple 软件。自研编译器 Epicycle 把 PowerPC 代码逐块翻译为 ARM64，在 Hypervisor.framework 虚拟 CPU 上执行；UniNorth、MacIO 等板卡与 Radeon 9700、Radeon 9000、Voodoo 5 5500 显卡均为软件建模，3D 与 2D 绘制经 Metal 交由 Mac GPU 渲染，支持 Quartz Extreme、OpenGL、RAVE 和 Glide。Mac OS 9 可独立启动（非经典环境），并实现与 macOS 的双向剪贴板、文件拖放、网络、声音、摄像头等集成；可选 G3/G4 各型号乃至双 G4，磁盘为稀疏映像。Geekbench 2 单 G4 约 5100 分、双 G4 约 6100 分，远超最快的 1.42GHz 双 G4 实机（约 1220 分）；Halo、Doom 3、虚幻锦标赛 2004、 Unreal、 Tomb Raider 等游戏运行良好。相比通用模拟器 QEMU/UTM，它专为 G4 与 Apple Silicon 打造，速度与 3D 表现明显更优；除 OpenBIOS 固件与 3dfx 驱动 ROM 外，代码均为自写。

---

## 23. 可互操作的上下文

**原文标题**: Interoperable Context

**原文链接**: [https://interoperable-context.org/en/letter](https://interoperable-context.org/en/letter)

AI演进迅速，未来许多工具尚未问世，因此AI系统必须具备“可互操作的上下文”。对智能体而言，上下文（用户的习惯与偏好、可信来源、工作方式、好邮件的样貌等）是智能得以发挥作用的关键；缺乏它，再强的智能体也难有最佳表现。历史上各时代有不同存储与共享上下文的方式（账本、档案柜、文档、数据库），智能体只是最新的利用方式。互操作上下文意味着用户可通过通用格式与协议，在所选AI工具间自由共享信息，如跨智能体共用的知识库、可复用的插件/技能/指令、一个智能体生成而另一个可使用的文档。并非所有数据都需互通：对话历史、记忆、个性化设置及专有模型信息可保持私密。其价值在于企业、工程、市场、客服与个人都能带着已有上下文切换或试用新工具，扩大选择自由。MCP、AGENTS.md、Agent Skills、Agent Plugins等标准已奠定基础，但仅是开端。作者承诺将采用、扩展既有标准并与业界共同制定新标准，欢迎伙伴加入工作组。

---

## 24. 猫咪抚摸模拟器

**原文标题**: Cat Petting Simulator

**原文链接**: [https://pet-the-cat.pages.dev/](https://pet-the-cat.pages.dev/)

摘要：本作是一款以“撸猫”为主题的互动模拟作品。玩家用鼠标在猫咪身上描画即可完成抚摸操作：从头或背部划过即为普通抚摸；若从猫的尾巴向外划过，猫会把尾巴伸出来，而当手指移动回到尾巴根部左侧时，则会被判定为在抚摸猫的背部。除鼠标操作外，游戏同时提供键盘操作：按空格键抚摸背部，按 T 键抚摸尾巴。整体规则简洁，核心在于通过不同的划过路径与部位区分，触发猫咪相应的反应，体验与猫互动的乐趣。

---

## 25. Show HN：OiaPeda，家庭 Wi‑Fi 上的迷你点唱机

**原文标题**: Show HN: OiaPeda, a tiny jukebox on your home WiFi

**原文链接**: [https://github.com/victorcarrico/oiapeda](https://github.com/victorcarrico/oiapeda)

OiaPeda 是一个极简局域网点唱机：一台接音箱的电脑运行播放页，其他人用手机扫码打开网页，搜索 YouTube、加歌、投票排队。整个项目仅一个 Python 文件加普通网页，无需安装包、构建步骤、数据库、云账号或 API 密钥，Python 3.8+ 即可运行（git clone 后执行 python3 oiapeda.py）。

规则设计：加歌即视为投票，重复加歌等于投票；队列按票数与先后排序，可撤票，票数归零则移出队列。跳过需要“票数+1”次请求，发起人可独自跳过；跳过所需票数不会超过在场人数（页面打开中及关闭后 10 分钟内仍计为在场），避免离席者留下的票使歌曲无法跳过。队列空时 Auto‑DJ 从历史中随机播放且不重复，一次请求即可跳过。可选昵称，宿主机独占播放/暂停/跳过等控制。

搜索默认无需密钥，借用 YouTube 网页的内部接口（非官方，可能失效），备选方案为粘贴链接（官方 oEmbed）或设置 YOUTUBE_API_KEY（每日约 100 次配额）。不可嵌入的视频会被拒绝。队列与历史存于 data.json。

选项包括端口、时长与单人上限、关闭 Auto‑DJ、--url 指定二维码地址、--bind 等。故障排查涵盖防火墙 ufw 放行、访客网络隔离、浏览器自动播放策略、广告与休眠问题。前端通过 SSE 同步状态，测试用固定应答离线运行。MIT 许可，灵感来自 hub.rocks。

---

## 26. Show HN：Hacker News 增强工具（Hacker News Power Tools）

**原文标题**: Show HN: Hacker News Power Tools

**原文链接**: [https://veeragoni.github.io/hackernews-powertools/](https://veeragoni.github.io/hackernews-powertools/)

摘要：这款浏览器工具把 Hacker News 的讨论区变成了可与 AI 对话的界面。用户可通过 ChatPanel 就当前讨论帖提问，例如某位参与者在此讨论中说过什么；工具会自动检索该用户的相关评论，并把原文证据提交给所选的 ChatPanel 模型或智能体，回答附带引用，可点击回溯到 HN 原帖核对来源。配置方式为：进入 HN 设置中的「Hacker News tools」，将 AI 提供方选为 ChatPanel，填入本地或远程网关（Gateway）地址，加载模型并保存选择；也可将浏览器配对，从而调用 Codex 之类的编码智能体。文中附有 ChatPanel 与配对指南链接，并给出示例：汇总用户在「GPT-6.3 Astra」讨论中的四条评论，并以分屏布局查看完整内容。

---

## 27. Solid PODS——以开放标准文件系统解决重大数据泄露

**原文标题**: Solid PODS – Open standard file system to solve Major Data Breaches

**原文链接**: [https://solidcommunity.au/](https://solidcommunity.au/)

摘要：Solid（Social linked data）是一项开放的网页文件系统标准，用户可将加密数据存放在名为 Pod（个人在线数据存储）的个人数据空间中，自主决定与谁、何时共享数据，从而摆脱大型科技公司对数据的独占。文章援引教宗通谕与 Ilia Delio 的观点，指出数字时代的新型殖民主义在于对数据的征用，强调个人应重获隐私与数据主权，让共享知识成为公共善。澳大利亚国立大学软件创新研究院（SII）与 Togaware、Solid AU 合作，自2020年起开展多项试验，包括健康门诊支持、多发性硬化症患者支持与心理健康临床试验，并开源了面向 Flutter/Dart 的 solidpod 与 solidui 基础库，发布近20款隐私优先的应用，可在任意 Solid 服务器或免费套餐上使用并随时迁移。其"信任无人"架构支持端到端加密与选择性共享。页面还列出相关新闻与研究、可在浏览器试用的应用展示、常见问题、团队成员（负责人 Prof Graham Williams）及联系方式。

---

## 28. 在疯狂的山脉之上（At the Mountains of Madness）

**原文标题**: At the Mountains of Madness

**原文链接**: [https://antithesis.com/blog/madness/](https://antithesis.com/blog/madness/)

摘要：作者所在公司全面使用NixOS，但常需构建能在NixOS与普通Linux（如Ubuntu）上同时运行的原生二进制程序，由此陷入ELF加载机制的"疯狂"深渊。NixOS上的glibc极新，直接部署会因glibc版本符号报错，即便改用旧版glibc构建仍不行。原因藏在ldd输出里：ldd给出的ld-linux.so（ELF程序加载器）解析结果是个"谎言"，真正生效的是二进制中硬编码的interpreter路径（指向/nix/store），在Ubuntu上不存在，于是出现"No such file or directory"。可用patchelf --set-interpreter改写该路径，但若指向FHS标准位置，NixOS上又需额外配置；而NixOS可并存多个glibc与ld.so版本，任选一个作为符号链接目标会引入"杂质"（impurity），且glibc与ld.so版本不匹配并不保证可用。作者还提到nix-ld项目让用户通过环境变量指定加载器。他们的思路是编写"元加载器"——把另一加载器作为第一个参数调用——并利用NixOS二进制RPATH/RUNPATH中记录的glibc存储路径，在运行时动态推断出正确的ld-linux.so，从而让同一份二进制在两种系统上都能运行。文章标题与结语致敬洛夫克拉夫特，调侃这段经历令人"发疯"。

---

## 29. Railway Websites：免费托管静态网站

**原文标题**: Railway Websites: host static sites for free

**原文链接**: [https://blog.railway.com/p/railway-websites](https://blog.railway.com/p/railway-websites)

Railway 推出 Railway Websites，可直接在平台上托管前端。静态网站由自建的全球 CDN 免费提供，不计带宽和请求数，仅限制单文件 25 MiB、单次发布未压缩 1 GiB、最多 2048 条路由规则。部署方式包括连接 GitHub 仓库、交给编程智能体或运行 railway up --website；Railpack 支持 Vite、Astro、Next.js、SvelteKit 等零配置构建，并自带 PR 预览环境、一键回滚与免缓存清除。动态站点（SSR、API）由 Railway 运行服务器并自动缓存静态资源，动态服务可用免费计划每月 5 美元额度。之所以能免费，是因为 Railway 用 Rust 与 WebAssembly 自建 CDN，在 28 个边缘节点、4 个计算区域运行裸金属服务器，并以 AS400940 直接向运营商采购带宽，避开云厂商的高额出口费。技术上采用按内容哈希存储资源、将发布 ID 写入缓存键实现零清除部署与秒级回滚、缓存未命中请求合并、内置 DDoS 防护与边缘规则、抗量子 TLS，以及贯通边缘到后端的一体化链路追踪。

---

## 30. 《做市商是怎样炼成的》

**原文标题**: The Making of a Market Maker (2025)

**原文链接**: [https://colossus.com/article/thomas-peterffy-market-maker/](https://colossus.com/article/thomas-peterffy-market-maker/)

摘要：本文是《Fortune》2025年9月刊对托马斯·彼得菲（Thomas Peterffy）的人物特写。现年八十余岁的他位列全球富豪榜第23位，早先创建Timber Hill，曾是全球最大的期权做市商；其后创办的盈透证券（Interactive Brokers）市值逾1000亿美元，利润率高达71%，超过维萨。他率先将电子自动化交易引入市场，终结了人工交易大厅时代。

文章记述了作者赴科罗拉多州 Aspen 一座价值1.08亿美元的豪宅（彼得菲与赌场大亨史蒂夫·温恩合买，为科州最贵住宅）采访的经过。彼得菲回忆1944年9月30日出生于苏联轰炸下的布达佩斯，父亲在其两岁时出走；战后家庭被划为“资产阶级”，母亲不断失业哭泣。他少年时卖分切的口香糖、组织儿童捡废金属换钱，学过测量，1965年经西德转道移民纽约，在皇后区一家公路工程设计所工作，自学当时无人愿用的Olivetti Programma 101计算机，编写测量程序大幅提高效率。因甲状腺问题免于征召后，他靠奖学金勉强进入纽约大学，一度几近无家可归，曾替一位不会读写的女占卜师代译签名。此后他进入Janos Aranyi的顾问公司学习用计算机服务华尔街，并结识了精神科医生出身的贵金属交易商Henry Jarecki，由此踏入金融领域，开始为模拟白银价格波动编写程序。

---

