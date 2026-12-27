# Hacker News 热门文章摘要 (2026-12-28)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 撤走梯子，锁死未来

**原文标题**: Pulling Up the Ladder, Locking Down the Future

**原文链接**: [https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/)

作者曾相信技术是“平等器”：个人与巨头使用相似的算力与工具，只要肯花时间就能复制大公司的成果。但如今他担忧，前沿AI实验室正以“安全”为名“抽走身后的梯子”：禁止用模型训练竞争者、限制逆向工程与调试、毫无解释地封禁代理访问，而实验室内部却保留着不受限制的版本。他认为这类限制既反竞争，又缺乏可信的公共授权，政府更可能沦为“监管俘获”的共谋。后果是“有者与无者”的更大鸿沟：只有大厂、富有伙伴或军方才能获得最强模型；若此风确立，开源权重模型也可能被封禁，政府将握有随时可拉动的控制杆，用以审查异见、掩盖真相、识别“潜在异见者”。作者以Flock摄像头、Fritz芯片与应用商店类比：从控制复制、控制运行，到控制你能学习与创造什么，这对个人计算自由构成根本威胁。他还指出，“零犯罪”的社会并不健康，“后门只留给好人”从来无法实现。结论：开源模型是唯一出路，“进步源于不服从与反叛”。

---

## 2. JSON Huang：一种在 GPU 上解析 JSON 的算法

**原文标题**: JSON Huang: an algorithm for parsing JSON on GPUs

**原文链接**: [http://chunkofcoal.com/posts/gpu-json/](http://chunkofcoal.com/posts/gpu-json/)

摘要：作者介绍其正在开发的 GPU JSON 解析器（基于 Rust 库 pleasant），目标是吞吐量与能效超越 simdjson，后续将逐篇发布各阶段实现、优化与基准测试。本文先讲整体思路：把字节序列转成扁平的 JSON token 数组（tape），分六步——判断字节是否处于字符串内、借助相邻字节确定 token 边界、计算嵌套深度、定位所属括号、拼装 tape、按 RFC 8259 校验合法性。背景部分解释 GPU 的 SIMT 模型、工作线程组与共享内存，以及 map 与前缀扫描两个并行原语，并以 Brent–Kung 算法说明 O(n) 工作量、O(log n) 深度的并行扫描；进而推广到含结合律与单位元的幺半群。传统“引号计 1 再前缀求和”的方法在转义引号和转义反斜杠处失效。解决办法是用外部/内部/转义三状态有限状态机，每个线程对三种输入状态分别推测转移函数；这些 S→S 的函数在复合运算下构成幺半群，可用前缀扫描并行合成。实现即 map(transition) + exclusive_prefix_scan(ComposeTransitions)，pleasant 会把操作链融合成计算着色器。

---

## 3. 关于算术张量几何，我所知道的一切

**原文标题**: Everything I know about arithmetic tensor geometry

**原文链接**: [http://blog.sigfpe.com/2026/12/everything-i-know-about-arithmetic.html](http://blog.sigfpe.com/2026/12/everything-i-know-about-arithmetic.html)

摘要：作者自称对算术张量几何（ATG）懂得很少，这篇博客记录了它是如何与自己的项目 dice-nine 联系起来的。dice-nine 用于计算随机程序的输出概率，依赖“前沿动态规划”与活跃性分析：它像虚拟分叉出线程，但及时丢弃不再需要的变量，从而避免枚举 24^100 条路径。作者举例说明代码写法（如先算 p = a^b 再抽取 c）能显著减少峰值内存，并提出“位·秒”作为内存租金的度量。随后他把变量赋值映射到平面上，用一条以速度 1 扫过的直线代表执行顺序，发现扫掠投影的平均长度等于周长/π，本例为 3/π≈0.9549，与蒙特卡洛结果吻合。这正是 ATG 第 92 页定理 A.1 所说的“被积函数中的秩等于割处状态空间的大小”，也与第 7 页“割界积分”中的半周长概念相关。至于“算术”：dice-nine 用模 p 运算与CRT提取大整数，而模 p 下相关量为零可使变量显得独立；数论的关注点在于模 p 下寻找低秩分解。

---

## 4. 英伟达AI芯片占全球EUV产能6–9%，较2023年的1%大幅上升

**原文标题**: Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023

**原文链接**: [https://epoch.ai/data-insights/nvidia-euv-capacity-share](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

摘要：EUV光刻机仅由荷兰ASML生产，是先进芯片细线图案化的关键设备。Epoch AI估算，英伟达AI芯片在2026年消耗的EUV曝光量约占全球产能6–9%（区间约5.8–8.9%），而2023年仅约1%；2027上半年预计6.3–11.0%。曝光量从2023年约73万次增至2025年740万次、2026年约1260万次，增速逐年放缓（2024年4.6倍、2025年2.2倍、2026年约72%），但仍明显快于全球EUV产能增速（约24–25%，光刻机数量增20%）。增长主因是高带宽内存：HBM改用EUV且单芯片容量由80GB升至288GB，存储占比由约2%升至2026年58%；若改用不采用EUV的美光HBM，曝光量可大幅下降。单芯片曝光量约：H100为0.31、H200为0.67、B200为1.20、B300为1.51、Rubin为2.64。最大不确定性来自良率、EUV层数、重复曝光率及HBM供应商结构。统计仅含英伟达旗舰AI芯片，不含主机CPU、NVLink交换与网络芯片及中国特供型号。

---

## 5. 针对 SHA-512 的新型碰撞攻击

**原文标题**: New Collision Attacks on SHA-512

**原文链接**: [https://eprint.iacr.org/2026/3595](https://eprint.iacr.org/2026/3595)

无法访问该文章链接

---

## 6. Model_Citizens：第40届混沌通信大会（40C3）

**原文标题**: Model_Citizens: 40th Chaos Communication Congress

**原文链接**: [https://events.ccc.de/congress/2026/infos/startpage.html](https://events.ccc.de/congress/2026/infos/startpage.html)

摘要：本页为第40届混沌通信大会（40C3）的信息导航，按四大主题组织内容。一是获取信息：官方Info页面发布大会公告，活动博客更新大会及其他动态，c3nav提供持续更新的场馆数字地图。二是参与演讲与活动：“Fahrplan”列出大会期间各舞台的精选节目，完整日程汇总官方与社群自制的活动与派对，“自我组织环节”可查找并提交社群自创聚会，“闪电演讲”提供五分钟展示机会，报告视频可在媒体库media.ccc.de观看。三是参与其中：通过Heaven注册成为志愿者，用Chat联系组织团队与其他参会者，在Hub中参与聚会、活动、项目与Wiki交流，并可用DECT话机、SIP客户端或SIM卡通过大会电话系统（Eventphone）通话。四是善待他人：页面提供40C3无障碍设施详情与联系人、倡导包容友善的“卓越原则”，以及“寻求帮助”入口，供需要医疗援助、社会支持或遭遇歧视者获得协助。

---

## 7. Tinyapps.org：Windows 与 Mac 平台上体积小于 1.44MB 的软件目录

**原文标题**: Tinyapps.org: catalog of <1.44MB software for Windows and Mac

**原文链接**: [https://tinyapps.org/](https://tinyapps.org/)

摘要：Tinyapps.org 是一个收录体积小巧软件的老旧目录网站，主打大小不足 1.44MB（即早期软盘容量）的精品小程序，主要面向 Windows 平台。站点按用途划分多个分类板块，包括网络、文本、图形、系统、文件、杂项等，同时另设 Palm OS 与 macOS 专区，收录相应平台上的轻量工具。网站目前更新不再频繁，更多是作为一份不定期更新的技术博客与资料存档库，各类资源仍可通过站内搜索功能查找。官方建议首次访问的用户先阅读常见问题（FAQ）页面，以了解站点定位与使用方式。对于怀旧软件爱好者、希望寻找极简轻量工具的用户，或研究早期小体积软件设计思路的人群而言，该站点仍具有一定的参考价值。

---

## 8. 新型粪便检测可查出九成结直肠癌病例

**原文标题**: New stool test detects 90% of colorectal cancer cases

**原文链接**: [https://www.sciencedaily.com/releases/2026/12/261220230524.htm](https://www.sciencedaily.com/releases/2026/12/261220230524.htm)

瑞士日内瓦大学研究团队在《细胞·宿主与微生物》发表论文，开发出基于肠道细菌"亚种"的机器学习工具，只需粪便样本即可检测结直肠癌，检出率达90%，接近结肠镜的94%，优于现有非侵入性方法。研究指出，同一菌种的细菌行为差异大、而物种层面的分析又会忽略关键区别，因此团队构建了首个完整的人类肠道菌群亚种图谱，并与临床数据结合训练模型，模型仅需患者粪便中的细菌信息。研究认为该方法未必取代肠镜，可先作为常规筛查，结果异常者再做肠镜确诊，使筛查更便宜、便捷、低侵入。团队正与日内瓦大学医院合作开展临床试验，以确定可可靠识别的癌症分期与病变类型。该图谱也有助于揭示菌群影响健康与疾病的机制，并为一次取样诊断多种疾病的新型工具铺路。

---

## 9. Asahi Linux 进展报告：Linux 7.4

**原文标题**: Asahi Linux Progress Linux 7.4

**原文链接**: [https://asahilinux.org/2026/12/progress-report-7-4/](https://asahilinux.org/2026/12/progress-report-7-4/)

摘要：Linux 7.4 发布，Asahi Linux 公布最新进展。上游方面，Yureka 提交了 M5 系列设备树（已可在帧缓冲中启动），Michael Reeves 提交 M3 系列 CPU 工作频点信息，AVD、macaudio 与 M3 USB 支持的讨论仍在进行。音频上，扬声器现支持最高 96 kHz、耳机口 192 kHz 播放，减少重采样；但 M1 Air 与 13" M1 Pro 所用 TAS2770 芯片在 BCLK 反转时收发时钟沿配置错误，导致 96 kHz 下 speakersafetyd 崩溃，修复已进入主线及 7.37 分支。视频方面，Sofus 基于逆向成果编写 MSR（缩放/旋转/色彩转换）驱动的 V4L2 支持，并接入 VAAPI 处理管线，避免回退 GPU 带来的功耗损失。触控板方面，Yicong Hui 改进了 palm rejection（过滤非刻意点击），并为 Taptic Engine 编写 HID 驱动，未来有望在 Linux 上实现 Force Touch。Michael 提交补丁，使 M3 系列 SoC 可通过内核 errata 变通启用 KVM 硬件加速虚拟机。此外，Lukas Radermacher 将在 CCC 上演讲 SPTM 绕过方案，并举办线下 Assembly。

---

## 10. AI债务保险成本飙升至创纪录水平

**原文标题**: AI debt insurance cost surges to record level

**原文链接**: [https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de)

无法访问该文章链接

---

## 11. 多媒体专利：MPEG-1、MPEG-2 与 MPEG-4 Visual

**原文标题**: Multimedia patents: MPEG-1, MPEG-2 and MPEG-4 Visual

**原文链接**: [https://jbkempf.com/blog/2026/multimedia-patents-mpeg-1-2-4/](https://jbkempf.com/blog/2026/multimedia-patents-mpeg-1-2-4/)

摘要：VideoLAN 作者梳理多媒体专利到期状况。美国实用新型专利一般自申请日起 20 年届满，1995 年 6 月 8 日前的专利为授权起 17 年与申请起 20 年中较长者，且可能有专利期调整（PTA），故不能简单以标准发布年加 20 年推算。MPEG-1 视频（11172-2，1993）与 MPEG-2 视频（13818-2/H.262，1995）：MPEG LA（现 Via LA）1997 年经美国司法部审查，从约 8000 份摘要中筛出 27 项核心专利，池中最后一件美国专利于 2018 年 2 月 13 日到期。主 Profile 之外的 4:2:2 与可伸缩 Profile（SNR、空间、时间可伸缩）亦无有效美国专利，可视为无专利。MPEG 系统层（13818-1 的 TS/PS/PES 及 PCR、PTS、DTS）两池最后一件专利同为美国 7,334,248 号（Thomson，涉及按 PID 过滤与连续性计数），2018 年到期，故复用与解复用可自由实现。例外：马来西亚仍有两件 General Video 的 RCA/Thomson 同步专利有效，或延至 2032、2035 年，这也是 MPEG-2 专利池仍存在的原因，但不影响美欧。音频方面，Sisvel 计划已终止，Fraunhofer 的 MP3 计划于 2017 年 4 月 23 日终止，MP1、MP2、MP3 及 MPEG-2 音频扩展均无专利（AAC 另论）。MPEG-4 Visual（14496-2，SP 与 ASP，DivX、Xvid）池内最后专利为巴西件 BR PI0109962-0，2026 年 7 月到期，全球范围已无专利；但这不涵盖 DivX 商标与认证，也不含 H.264。结论：上述技术在美欧已对编解码器软硬件全面开放。

---

## 12. 主体软件（Jucheware）：朝鲜IT工作者的日常软件[视频]

**原文标题**: Jucheware: The Everyday Software of North Korean IT Workers [video]

**原文链接**: [https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers](https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers)

摘要：本文介绍2026年40c3大会一场约39分钟的演讲，作者Peter Kálnai与Ettore Bordoni。相比常被研究的Red Star OS、Naenara浏览器和SiliVaccine，朝鲜IT工作者每天使用的内部工具长期是“黑箱”。随着朝鲜“IT工作者”欺诈计划（一种规避制裁、为政权创收的手段）不断扩张，这些日常软件意外进入VirusTotal等恶意样本库和境外安全遥测数据。演讲将其统称为“主体软件”（取自“主体”思想），展示其时间追踪与用户行为监控（CallRT/TaskView）、音视频通信（Hopmon/NetProvider）、VPN与网络工具（OConnect/NetKey/Hangro）的界面与用户体验，并通过分析二进制中的异常痕迹——缺少EULA、安装不可自定义、未经提示即建立持久化等不规范做法——揭示朝鲜软件工程的真实环境。观看无需深度逆向工程或朝鲜研究专业知识。视频含英、德、西多语种音轨，以CC BY 4.0许可发布。

---

## 13. Predictive store forwarding on Zen 3

**原文标题**: Predictive store forwarding on Zen 3

**原文链接**: [https://hexrat.cc/pages/blog/2026_12_23](https://hexrat.cc/pages/blog/2026_12_23)

文章之前已经处理过

---

## 14. 我花了4天，只为伪造一个“人类鼠标”

**原文标题**: I spent 4 days trying to fake a human mouse

**原文链接**: [https://sylvestre.dev/blog/human-mouse-movement](https://sylvestre.dev/blog/human-mouse-movement)

摘要：作者用 Playwright 自动化操作网页时被网站拦截：手动点击正常，代码点击就被封。为找出原因，他花4天研究如何伪造真实的人类鼠标轨迹。首先，页面其实只能收到 mousemove 事件的时间戳与坐标（60Hz 下每秒约60个点），网站可自行推算速度。page.mouse.move 默认是瞬移，加 steps 也只是等距直线，速度与像素间距完全一致，极易识别。改用随机弯曲的贝塞尔曲线可解决形状问题，但速度仍均匀；于是引入 Flash & Hogan 的“最小抖动”模型实现加速与减速，并用 Fitts's law（MacKenzie 修正版）依据距离和目标大小估算时长（拟合出 309+112×log2 的公式，并加对数正态随机扰动）。作者还实现了双段运动（快速主移动＋提前开始的修正小段）、侧向弧线、随速度增长且靠近目标衰减的噪声、像素取整与重复点丢弃，用2350条真实轨迹对比显示：直线度、峰值速度出现时间等指标接近真人，但方差偏小，百次以上仍会露馅。随后他对比 Python 库 cursory：它几乎不用公式，而是复用2356条真人录制轨迹并旋转缩放弯曲，效果明显更好；作者验证其 README 所称“难以检测”并不成立，10秒内61%能还原原始轨迹。回放轨迹时不能固定等待16ms（每次调用约14ms会累积延迟），应按起始时间对齐。但最终仍被封：他发现 Playwright 点击的 pointerdown 与 pointerup 同时发生、坐标精确落在按钮中心，且 iframe 会单独接收事件——问题不在轨迹，而在浏览器行为层面。

---

## 15. TailRemote——体积小到能装进软盘的 WebRTC 远程桌面

**原文标题**: Tailremote, a WebRTC desktop streaming that fits on a floppy

**原文链接**: [https://github.com/LewisOrton/tailremote](https://github.com/LewisOrton/tailremote)

TailRemote 是一款开源（AGPL-3.0）远程桌面工具，原生主机端仅约 0.5 MB，支持 macOS、Windows 与 Linux（Wayland），观看端可用 iPad、安卓、桌面及 Steam Deck，直接用浏览器打开链接或扫码即可连接，无需安装客户端。它利用浏览器内置的硬件 HEVC 解码与 WebRTC，借助 Tailscale（WireGuard）或局域网、Headscale、NetBird、ZeroTier 等网络实现点对点传输，无需账号与云中继。核心是自研的纯 C11 引擎 TailRTC，取代庞大的 libwebrtc，支持硬件 HEVC/H.264 编码与 Opus 音频，并以 TailHTTP 替代第三方 HTTP 库；基准测试显示其延迟、丢包、内存占用与体积均远优于对手。功能涵盖最高 120fps、HDR10、虚拟显示器、远程解锁锁屏与 UAC、剪贴板与拖放传文件、触控与手柄支持（计划中），并提供 CLI 与 SKILL.md 便于 AI 代理安装。作者采用净室开发，不接受外部 PR，仅欢迎 Issue 反馈。

---

## 16. Filling arbitrary shapes with non-overlapping procedural floral patterns

**原文标题**: Filling arbitrary shapes with non-overlapping procedural floral patterns

**原文链接**: [https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/)

文章之前已经处理过

---

## 17. 到2028年美国AI算力或增至五倍以上

**原文标题**: US AI Compute to More Than Quintuple by 2028

**原文链接**: [https://www.apollo.com/wealth/insights-news/insights/daily-spark/us-ai-compute-to-more-than-quintuple-by-2028](https://www.apollo.com/wealth/insights-news/insights/daily-spark/us-ai-compute-to-more-than-quintuple-by-2028)

摘要：本文的核心信息来自标题——预计到2028年，美国的人工智能（AI）算力规模将在当前基础上增长至五倍以上，凸显AI基础设施（数据中心、芯片与云计算资源）在美国进入高速扩张阶段，也反映出科技巨头与市场对模型训练、推理需求的强劲拉动。

不过，所提供的正文内容并未包含具体数据、增长路径、投资金额或支撑该预测的机构来源，主体部分实为栏目的推广与订阅信息："EXPLORE MORE（探索更多）"、"Want More Daily Spark?（想要更多每日洞见？）"，并说明该栏目每天提供关于经济、通胀与资本市场的、以数据驱动的分析内容。因此，可获取的关键信息有限，主要提示了美国AI算力将在未来几年出现数量级跃升这一趋势判断，以及对算力、电力、半导体等上下游产业链的潜在利好；若需了解具体预测依据与数字细节，需查阅原文完整报告。

---

## 18. 他是全球头号通缉犯之一，于是他买下了一个西非国家

**原文标题**: He was one of the world’s most wanted men, so he bought a west African country

**原文链接**: [https://pulitzercenter.org/stories/he-was-one-worlds-most-wanted-men-so-he-bought-west-african-country](https://pulitzercenter.org/stories/he-was-one-worlds-most-wanted-men-so-he-bought-west-african-country)

荷兰毒枭Jos Leijdekkers（绰号“Chubby Jos”“Holly”）曾是安特卫普的杀手，如今建立起横跨拉美、欧洲与中东、年入逾20亿美元的贩毒网络。约2021年，他以“土耳其投资人Omar Sheriff”的假身份进入塞拉利昂首都弗里敦，向渔民散钱、枪击富家子弟、包养政要，四年内把这条以“血钻”闻名的小国变成哥伦比亚可卡因输往欧洲的中转枢纽——毒品藏在大米、大蕉片等货物中，年交易额相当于该国GDP的四分之一。他据信持有塞拉利昂外交护照，出资翻修军营、资助警察与军队、扶持新建矿业公司，出行由总统卫队车队护送并有无人机伴随，还与总统之女Agnes Bio育有一子。同期，鹿特丹港查获量由2021年的70吨骤降至2025年的12吨，而经西非入欧的可卡因已占总量三分之一。荷兰悬赏20万欧元缉捕他，却花两年才确认其身在塞拉利昂，确切位置至今成谜；当地官员对此讳莫如深，记者的调查则遭监视、盘问甚至暗示报复。

---

## 19. dav1d 1.6.0“协和”版发布：重构线程调度，多线程解码大幅提速

**原文标题**: Dav1d 1.6.0 Concorde

**原文链接**: [https://jbkempf.com/blog/2026/dav1d-1.6.0/](https://jbkempf.com/blog/2026/dav1d-1.6.0/)

VideoLAN 发布 AV1 解码器 dav1d 1.6.0（Concorde 系列首版），共 137 次提交、8 位贡献者，多数出自 Henrik Gramner。核心是重写线程调度：改为无锁调度器，仅在有任务时唤醒线程，待处理任务放入无锁栈，取消每帧互斥锁并显式内存序；64 线程时上下文切换减少 20 倍，1080p 下 32 线程提速约 12%，64 线程约 40%，4–8 线程也有 2%–3%。环路滤波掩码从熵解码遍移到重建遍，使下一帧更早启动，并修复了可能停顿或死锁的调度缺陷。4x4 块信息压缩为 8/16/24 字节，缓冲缩小 4 倍，1080p 峰值内存减少 6%–17%，再带来 2%–3% 提速。汇编方面：x86 的 AVX2 film grain 去掉 gather 后快 2–3 倍；ARM64 优化 film grain 与 10 位运动补偿预取（利好 Cortex-A53/A55），并跳过无用的 CDEF 与环路滤波。另修复空间层输出、错误上报、32 位 x86 崩溃、越界访问等问题，命令行终于支持 --help。团队后续重心转向 dav2d。

---

## 20. 频率调制（FM）合成

**原文标题**: Frequency Modulation Synthesis

**原文链接**: [https://blog.spencersalazar.com/archive/frequency-modulation-synthesis/](https://blog.spencersalazar.com/archive/frequency-modulation-synthesis/)

摘要：本文系统介绍频率调制合成。FM 即随时间改变信号频率，通常用另一正弦波（调制器）去改变载波频率，公式为 y=A·sin(2πft+I·sin(2πf_m t))，调制指数 I 决定摆幅；严格来说这是相位调制，DX7 实际计算的正是相位调制。该技术的诞生源于意外：20 世纪 60 年代末，斯坦福的 John Chowning 在借用 AI 实验室算力合成颤音时不断加大颤音量，越过某一速率后听到和声丰富的全新音色。当时模拟合成器多用指数 FM 且易失准，数字 FM 只需少量振荡器。Chowning 与雅马哈合作：1981 年 GS1（四个调制—载波对、磁卡预设、用于《Toto's Africa》）商业失败；1983 年 DX7 大获成功，六个运算符、32 种算法、支持反馈 FM，加上音色新颖、价格约 2000 美元、便携可靠，销量空前。斯坦福作为专利授权方累计获益约 2200 万美元，CCRMA 亦随之兴盛。作者并建议用双运算符实例试听：调制频率决定频谱边带间距，调制深度只改变各分量强度；当载波与调制器频率成整数比（或简单整数比）时才被听为单一音高。

---

## 21. 中国鬼工球（同心球）

**原文标题**: Chinese Puzzle Ball

**原文链接**: [https://en.wikipedia.org/wiki/Chinese_puzzle_ball](https://en.wikipedia.org/wiki/Chinese_puzzle_ball)

鬼工球（同心球）是以整块材料雕成的多层可自由转动的空心同心球，常为十四层，是中国传统牙雕工艺品，其发源于广东广州，原为贡品与外销珍品，一说其名出自成语“鬼斧神工”。1338年曹昭《格古要论》已载可转动的多层象牙球，1591年高濂见十二层石球，1792年广州有十三层球出售；清代乾隆朝达鼎盛，有学者讨论其与欧洲车削象牙球的相互影响。制作须先用车床制球，纸上设计孔径与层距，钻锥形小孔后用L形刀分层，再逐层镂空并抛光；名师分离三十层需三十小时以上。研究者以X光、CT扫描证实各内层皆有雕饰。广东翁氏五世传承，2003年翁耀祥创五十七层纪录。象牙雕刻于2006年列入首批国家级非物质文化遗产名录。因大象濒危，中国2015年基本禁止象牙进出口，2017年底全面停止加工销售，工匠改用骨、猛犸牙等材料，手感不同、传承艰难。为保存技艺，广州等地推出虚拟雕刻仿真教学。

---

## 22. Windows 3.1 源代码泄露

**原文标题**: Windows 3.1 source code leaked

**原文链接**: [https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/)

无法访问该文章链接

---

## 23. 用动漫少女帮网站拦截机器人的方案 Anubis

**原文标题**: The anime girl blocking bots from websites

**原文链接**: [https://www.keyspace.blog/p/the-anime-girl-protecting-websites](https://www.keyspace.blog/p/the-anime-girl-protecting-websites)

许多网站用CAPTCHA阻挡爬虫与抓取机器人，但传统验证码骚扰用户，且已被AI图像模型破解（苏黎世联邦理工曾100%破解reCAPTCHA v2）；基于IP与设备指纹的新型验证码又带来隐私问题。Anubis是开源、可自托管的替代方案：它不出逻辑谜题、不收集追踪信息，只让浏览器用SHA-256暴力求解密码学难题，默认难度5（哈希须以五个零开头），难度可调，用户只需等数秒。其原理是“工作量证明”（PoW，与Hashcash、比特币同理，但和加密货币无关），目的是抬高爬取的经济成本。批评者认为浪费算力、拦不住机器人；作者回应称用户端能耗微乎其微，而必须依赖JavaScript环境本身就让大规模抓取更昂贵。Linux内核仓库git.kernel.org的案例显示：日均约610万次请求中，Anubis拦下逾400万次，仅210万通过，其中真实用户约11.7万；但部分机器人已能解题，故它更像第一道防线，可与其他防护手段结合。

---

## 24. 我自制了一枚像人眼一样的相机镜头

**原文标题**: "I Built a Camera Lens That Works Like the Human Eye" [video]

**原文链接**: [https://www.youtube.com/watch?v=C0heNYbhG3s](https://www.youtube.com/watch?v=C0heNYbhG3s)

摘要：所给材料并未包含视频的实际内容，正文仅为YouTube页面的页脚与法务样板文字，因此无法提取该镜头的原理、结构或实验结果等要点。可获取的信息包括：页面导航与栏目（条款、隐私权、关于、新闻、版权、联系我们、创作者、广告、开发者、政策与安全、YouTube的运作方式、测试新功能）；版权信息标注© 2026 Google LLC，列示Sundar Pichai及地址1600 Amphitheatre Parkway, Mountain View, CA 94043, USA，并附免费电话0807-882-594与支持邮箱yt-support-solutions-kr@google.com，注明由Google LLC托管、含举报非法拍摄内容等入口。此外还有免责声明：创作者在YouTube上展示、标注或推荐的商品由第三方商家销售，适用商家条款，YouTube不出售这些产品且不对其负责。如需概括视频核心内容，需要提供视频的实际介绍或字幕文本。

---

## 25. 史上最大规模元综述：减少犯罪与暴力，哪些有效、哪些无效

**原文标题**: Meta-review identifies what works and what doesn't, to reduce crime and violence

**原文链接**: [https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and)

乔治梅森大学与马里兰大学团队综合1990—2023年169篇系统综述（为此前2016年43篇的近四倍），在《Campbell系统综述》发表“减少社区暴力：何者有效”元综述，以新工具GEAR按证据强度与效果方向评级58类干预。11类获最高“高—正面”评级：认知行为干预、扰乱性警务与行人拦停、转处项目、药物与酒精治疗、早期预防、家庭治疗、热点警务、心理健康治疗、多系统治疗、问题导向警务、修复性司法（行人拦停需谨慎）。焦点威慑、药物法院、重返社会项目属中等正面。监禁、矫正训练营、社区警务、允许隐蔽携枪与坚守阵地法有中等证据无效或有害，后者增加枪支凶杀。有效策略六主题：瞄准最高风险者与地、主动解决问题、惩罚须配治疗支持、适当转处、重视执行质量、多管齐下。局限：仅35篇专测暴力，评级不含效应大小，仅18类证据质量高，部分证据逾十年，研究多来自欧美。

---

## 26. 日本2026年度新语“ギュられる”——意为被AI抢走饭碗

**原文标题**: Japan's word of the year is 'gyurareru', a term for losing your job to AI

**原文链接**: [https://www.nippon.com/en/articles/-/58275](https://www.nippon.com/en/articles/-/58275)

摘要：日本辞书出版社三省堂将“ギュられる”（gyurareru）评为2026年度新语。该词取自“singularity（技术奇点）”中的“ギュ”音，加上表示被动、遭受的日语后缀“られる”，属网络流行语，指人类被AI击败、取代或淘汰。文中给出例句，如“再这样下去又要被AI比下去了”。AI进步已威胁到辞书编辑本身，评选委员会曾讨论词汇学家会否成为下一个被取代的职业。评委、资深辞书编辑大野雅博回忆年轻时编写“老妻”词条的经历，认为AI难以体会其中与人共度一生的隐微情感， editors 借此表达不甘被AI超越的自豪感。竞争对手小学馆则选“〇〇疲れ”（某事疲劳）为年度新语，读者提交31种用法，包括SNS疲劳、刷屏疲劳和AI疲劳；次新语为“景色”“ドパガキ”。三省堂十大新语另含“ドパる”“フレネミー”“微攻击”“重だるい”“物理AI”“予后”“トクリュウ”“お盆玉”“宫都”。

---

## 27. 你不能强迫别人去修复问题：科林·珀西瓦尔访谈

**原文标题**: You Can't Force People to Fix Things: An Interview with Colin Percival

**原文链接**: [https://www.saasmag.com/you-cant-force-people-to-fix-things-colin-percival-tarsnap/](https://www.saasmag.com/you-cant-force-people-to-fix-things-colin-percival-tarsnap/)

摘要：本文是一篇访谈整理内容，聚焦SaaS创业者与增长话题。受访者为 Fame 创始人兼首席执行官汤姆·亨特（Tom Hunt）。他的核心观点是"营收是虚荣指标，利润才是生意本身"——单纯追逐收入规模意义有限，真正决定企业生死的是利润率与健康的单位经济模型。亨特还分享了他"现金机器"（Cash Machines）系列拆解的分析结论：他从中总结出那些能够稳定产生现金流、可预测且可持续的SaaS业务共同特征，并借此提示 founders 重新审视自身的定价、留存与获客成本结构。此外，他谈到如果今天重新开始创业，他会把"信任"作为起点——即先建立客户与团队之间的信任，再谈增长与扩张。文章面向SaaS创始人及关注SaaS增长策略的读者。

---

## 28. 马赫的平反？

**原文标题**: The Vindication of Ernst Mach?

**原文链接**: [https://aeon.co/essays/mach-vs-planck-the-feud-over-whether-reality-exists-without-us](https://aeon.co/essays/mach-vs-planck-the-feud-over-whether-reality-exists-without-us)

文章回顾20世纪初马赫与普朗克关于物理学是描述客观实在还是仅描述观察的争论。马赫认为“物自体”是形而上学虚构，科学应整理经验与观察，原子只是符号工具；普朗克则坚持物理定律描述独立于观察者的真实世界，并斥责马赫误导科学。 Einstein受马赫影响发展相对论，后转向普朗克的实在论。量子力学以可观测量为基础，借助叠加、纠缠等概念预示马赫式立场的回归。

---

## 29. Dither：一门面向创意编程的编程语言

**原文标题**: Dither is a programming language for creative coding

**原文链接**: [https://dither-lang.netlify.app/](https://dither-lang.netlify.app/)

摘要：Dither 是一门用于创意编程（creative coding）的编程语言，由 MIT 媒体实验室 Future Sketches 团队的 Lingdong Huang 于 2025 年推出，提供在线编辑器、积木式（Scratch 风格）编辑器、源码下载与示例。其特点是可解释执行以快速迭代，也可编译以获得高速运行；代码可直接编译为着色器，实现"一处编写、CPU/GPU、Web 与原生通用"，支持 Windows、macOS、Linux 和网页；变量类型自动推断，省去类型标注；向量与矩阵运算内建；标准库以"尽快把像素送上屏幕、把声音送到音箱"为核心。示例包括输出 hello world、递归求阶乘（含 %{x} 字符串插值）、Processing 风格的递归树绘制（drw 模块的矩阵变换与旋转）、直接写入声卡缓冲区播放半音阶（snd 模块），以及生成噪声地形并用相机渲染的 GPU 加速 3D 场景（rdr 模块）。用户可在在线编辑器中修改并运行示例，或下载后体验。

---

## 30. 为 Gemini 推出专门的密码分析安全防护措施

**原文标题**: Dedicated Cryptanalysis Safeguards for Gemini

**原文链接**: [https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

摘要：2026年12月27日，谷歌宣布针对 Gemini 模型上线专门的安全防护，以防有人利用 Gemini 破解广泛使用的密码方案、削弱密码学所依赖的困难假设，或以影响密码学的方式缩小计算复杂度类之间的差距。文章指出，现代密码学支撑着互联网安全，但从通信、金融系统到软件更新与云基础设施；近来密码分析领域进展迅速，部分广泛使用的方案在 AI 或量子计算机攻击下的安全性不如预期，AI 的运用正加速这一风险。本月早些时候，美国 NSA、CISA 与国家网络主任办公室发布12月2日通告，呼吁加快向后量子加密迁移，谷歌与另外七家 AI 实验室及互联网公司共同承诺支持该过渡。谷歌将在《生成式 AI 禁用政策》中更明确规定禁止用其模型降低广泛使用密码技术的安全性，并在最新模型（Carbon 与 Neon）上部署相关防护，同时尽量减小对防御性安全、教育及科研的影响：开发者仍可用 Gemini 将代码迁移到后量子密码、使用密码学库加固软件、进行安全审查与防御性安全运营；学术方面仍支持教科书式密码学与密码分析学习、数学证明生成与验证（如用 AlphaProof Code 对 Signal 协议的形式化验证）及更广泛的数理科学问答。谷歌承认双用途场景下可能产生误拒，将持续优化，并通过 Fairwind 计划与网络防御者合作提升整体网络安全水平。

---

