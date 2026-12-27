# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-28.md)

*最后自动更新时间: 2026-12-28 06:42:19*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 2 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 3 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 4 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 5 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 6 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 7 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 8 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 9 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 10 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 11 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 12 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 13 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 14 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 15 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 16 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 17 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 18 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 19 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 20 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 21 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 22 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 23 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 24 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 25 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 26 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 27 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 28 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 29 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 30 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 31 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 32 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 33 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 34 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 35 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 36 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 37 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 38 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 39 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 40 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 41 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 42 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 43 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 44 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 45 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 46 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 47 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 48 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 49 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 50 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 51 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 52 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 53 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 54 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 55 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 56 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 57 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 58 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 59 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 60 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 61 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 62 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 63 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 64 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 65 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 66 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 67 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 68 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 69 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 70 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 71 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 72 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 73 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 74 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 75 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 76 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 77 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 78 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 79 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 80 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 81 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 82 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 83 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 84 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 85 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 86 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 87 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 88 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 89 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 90 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 91 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 92 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 93 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 94 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 95 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 96 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 97 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 98 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 99 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 100 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 101 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 102 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 103 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 104 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 105 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 106 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 107 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 108 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 109 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 110 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 111 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 112 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 113 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 114 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 115 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 116 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 117 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 118 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 119 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 120 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 121 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 122 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 123 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 124 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 125 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 126 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 127 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 128 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 129 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 130 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 131 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 132 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 133 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 134 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 135 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 136 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 137 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 138 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 139 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 140 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 141 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 142 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 143 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 144 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 145 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 146 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 147 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 148 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 149 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 150 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 151 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 152 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 153 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 154 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 155 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 156 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 157 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 158 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 159 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 160 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 161 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 162 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 163 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 164 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 165 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 166 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 167 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 168 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 169 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 170 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 171 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 172 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 173 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 174 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 175 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 176 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 177 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 178 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 179 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 180 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 181 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 182 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 183 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 184 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 185 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 186 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 187 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 188 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 189 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 190 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 191 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 192 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 193 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 194 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 195 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 196 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 197 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 198 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 199 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 200 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 201 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 202 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 203 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 204 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 205 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 206 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 207 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 208 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 209 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 210 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 211 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 212 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 213 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 214 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 215 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 216 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 217 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 218 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 219 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 220 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 221 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 222 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 223 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 224 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 225 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 226 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 227 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 228 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 229 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 230 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 231 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 232 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 233 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 234 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 235 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 236 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 237 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 238 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 239 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 240 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 241 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 242 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 243 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 244 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 245 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 246 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 247 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 248 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 249 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 250 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 251 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 252 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 253 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 254 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 255 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 256 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 257 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 258 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 259 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 260 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 261 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 262 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 263 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 264 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 265 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 266 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 267 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 268 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 269 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 270 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 271 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 272 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 273 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 274 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 275 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 276 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 277 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 278 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 279 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 280 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 281 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 282 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 283 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 284 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 285 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 286 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 287 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 288 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 289 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 290 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 291 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 292 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 293 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 294 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 295 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 296 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 297 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 298 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 299 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 300 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 301 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 302 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 303 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 304 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 305 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 306 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 307 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 308 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 309 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 310 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 311 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 312 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 313 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 314 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 315 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 316 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 317 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 318 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 319 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 320 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 321 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 322 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 323 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 324 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 325 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 326 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 327 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 328 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 329 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 330 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 331 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 332 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 333 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 334 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 335 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 336 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 337 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 338 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 339 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 340 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 341 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 342 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 343 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 344 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 345 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 346 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 347 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 348 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 349 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 350 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 351 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 352 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 353 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 354 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 355 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 356 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 357 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 358 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 359 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 360 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 361 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 362 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 363 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 364 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 365 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 366 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 367 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 368 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 369 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 370 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 371 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 372 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 373 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 374 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 375 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 376 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 377 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 378 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 379 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 380 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 381 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 382 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 383 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 384 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 385 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 386 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 387 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 388 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 389 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 390 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 391 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 392 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 393 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 394 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 395 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 396 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 397 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 398 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 399 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 400 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 401 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 402 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 403 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 404 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 405 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 406 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 407 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 408 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 409 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 410 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 411 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 412 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 413 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 414 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 415 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 416 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 417 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 418 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 419 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 420 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 421 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 422 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 423 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 424 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 425 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 426 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 427 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 428 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 429 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 430 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 431 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 432 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 433 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 434 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 435 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 436 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 437 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 438 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 439 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 440 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 441 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 442 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 443 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 444 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 445 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 446 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 447 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 448 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 449 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 450 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 451 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 452 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 453 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 454 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 455 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 456 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 457 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 458 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 459 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 460 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 461 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 462 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 463 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 464 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 465 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 466 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 467 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 468 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 469 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 470 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 471 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 472 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 473 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 474 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 475 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 476 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 477 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 478 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 479 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 480 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 481 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 482 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 483 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 484 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 485 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 486 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 487 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 488 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 489 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 490 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 491 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 492 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 493 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 494 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 495 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 496 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 497 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 498 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 499 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 500 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 501 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 502 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 503 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 504 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 505 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 506 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 507 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 508 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 509 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 510 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 511 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 512 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 513 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 514 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 515 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 516 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 517 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 518 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 519 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 520 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 521 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 522 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 523 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 524 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 525 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 526 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 527 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 528 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 529 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 530 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 531 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 532 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 533 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 534 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 535 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 536 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 537 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 538 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 539 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 540 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 541 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 542 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 543 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 544 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 545 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 546 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 547 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 548 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 549 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 550 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 551 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 552 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 553 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 554 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 555 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 556 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 557 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 558 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 559 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 560 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 561 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 562 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 563 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 564 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 565 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 566 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 567 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 568 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 569 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 570 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 571 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 572 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 573 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 574 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 575 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 576 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 577 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 578 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 579 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 580 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 581 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 582 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 583 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 584 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 585 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 586 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 587 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 588 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 589 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 590 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 591 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 592 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 593 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 594 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 595 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 596 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 597 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 598 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 599 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 600 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 601 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 602 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 603 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 604 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 605 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 606 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 607 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 608 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 609 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 610 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 611 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 612 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 613 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 614 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 615 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 616 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 617 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 618 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 619 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 620 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 621 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 622 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 623 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 624 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 625 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 626 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 627 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 628 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 629 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 630 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 631 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 632 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 633 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 634 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 635 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 636 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 637 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 638 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 639 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 640 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 641 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 642 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 643 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 644 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
