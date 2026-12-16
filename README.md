# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-17.md)

*最后自动更新时间: 2026-12-17 06:42:29*
## 1. 《安娜档案的终结》

**原文标题**: The end of Anna's Archive

**原文链接**: [https://annas-archive.gl/](https://annas-archive.gl/)

无法访问该文章链接

---

## 2. 掌控自己的手机倡议

**原文标题**: Own Your Phone Initiative

**原文链接**: [https://www.ownyourphone.org/](https://www.ownyourphone.org/)

摘要：该倡议主张用户应真正拥有并掌控自己的手机设备。其核心内容包括：在所有硬件上无条件开放引导加载程序（bootloader）的解锁与重新上锁功能，并支持用户使用自定义密钥完成这一过程；同时明确，进行此类操作无需获得手机制造商的许可，也不会因此导致设备保修失效。这意味着消费者可以自由选择刷入第三方系统、修改设备软件，或在需要时将设备恢复到原始状态，而不会失去厂商提供的保修权益。该倡议强调，设备的所有权应归属于购买者而非厂商，用户有权决定运行在自有硬件上的软件，从而推动移动设备在软件层面的开放性与用户自主权。

---

## 3. Gemini Live 1 与 Gemini Live Duplex 1

**原文标题**: Gemini Live 1 and Gemini Live Duplex 1

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

谷歌推出两款实时语音对话模型。Gemini Live Duplex 1 是首个全双工模型，可同时看、听、说：它能边说边持续观察摄像头与屏幕画面，主动发出“嗯哼”等倾听反馈，也能中途插话纠错、辩论或提出不同意见，让用户无需等待轮流发言即可自然协作。该模型以英语为主，支持2000多种音色。Gemini Live 1 面向规模化生产级语音智能体，覆盖70多种语言与2000多种音色，在多语言任务完成、边思考边多步工具调用时的流畅叙述方面显著提升，Tau-Bench 3.0 Voice 任务完成率由79.2%升至88.0%。

两款模型均升级自 Gemini 4 Live，语音更温暖自然，并支持隐式上下文缓存（缓存输入令牌折扣95%）。评测方面，Duplex 1 在 Artificial Analysis 语音转语音指数排名第一，Live 1 排名第三，两者均在 Hume VoiceEQ 榜单领先；Duplex 1 在 Full-Duplex-Bench v1.5 平均得分88.4%。谷歌还发布新基准 LiveAV-Bench，用于评估实时音视频对话能力。安全上，所有音频流均嵌入 SynthID 水印。现已在 Google AI Studio、Gemini API 及 Gemini 应用移动端推出。

---

## 4. iOS 中点击“不允许”未能阻止应用访问摄像头

**原文标题**: Tapping Don't Allow did not stop an app from accessing camera in iOS

**原文链接**: [https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/)

摘要：本文披露 CVE-2026-86990：一个沙盒 PoC 应用无任何特殊权限，相机权限被用户拒绝且始终显示 denied，却能持续收到实时画面。原因是相机守护进程的全局源列表保存着所有应用（含苹果自家应用）的源，而按 sourceToken 查找源的函数只比对 token，从不校验发送方是否为该源的所有者；权限判定结果在应用申请源时被写入源对象，激活源时据此决定画面是否变黑。由于相机、麦克风与 ProprietaryDefaults（类型 4）源的 sourceToken 取自同一自增计数器，应用可先申请一个无需权限的类型 4 源读出计数值 A，打开“测量”App 后再读出 B，遍历其间的 token，命中“测量”的源即可按其已授权状态拿到非黑帧，绿色指示灯也不亮。应用还能重写 AVFoundation 会话中的 sourceToken 绕过进程内授权检查。苹果已在 iOS/iPadOS 27.2、26.7.2、18.7.11、macOS 27.2/26.7.2 与 visionOS 27.2 修复：查找时增加 audit token 比对，他人 token 视同不存在。8 月 15 日报告，10 月 26 日修复，获 2 万美元赏金，12 月 15 日公开。

---

## 5. Redis确认数据泄露：26个客户数据库共8.4MB备份被窃取

**原文标题**: Redis confirms breach: 8.4 MB of backups from 26 customer databases taken

**原文链接**: [https://redis.io/blog/security-incident-redis-development-systems-122026/](https://redis.io/blog/security-incident-redis-development-systems-122026/)

摘要：12月13日，攻击者入侵Redis用于管理软件测试结果的第三方服务，14日利用窃取的访问密钥读取存储凭据，并向公开及内部Redis仓库植入恶意GitHub Actions工作流，在构建与测试系统上运行未授权代码，泄露少量凭据。攻击者还从第三方服务的Redis托管存储中取走26个入门级数据库共8.4MB备份数据，未波及其他层级，Redis已逐一通知相关用户。Redis已于14日吊销GitHub令牌，在208个仓库禁用Actions，其中9个公开仓库（含Redis Search、RedisJSON、Redis TimeSeries）受影响。经核查，暂未发现Redis软件包或容器镜像（Docker Hub记录截至15日04:55 UTC）被篡改，发布审查仍在进行；Terraform Provider 2.21.0未被推送恶意工作流。Redis已轮换Open Source签名密钥，为APT与RPM分别设新钥并将签名迁至AWS KMS，重新签名packages.redis.io上的APT元数据与RPM包，用户须在下次安装前替换旧密钥；官方客户端库均未受影响。此外已更换三个GitHub App密钥，并扩大审查云密钥、AI凭据及jsonpath_rs的crates.io发布令牌。建议保持APT签名校验开启，升级与备份核查请联系Redis支持。

---

## 6. Alpöge–匿名者–Claude 所发表 41 条定理之外的更多定理

**原文标题**: Further theorems beyond the 41 dropped by Alpöge–Anon–Claude

**原文链接**: [https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html)

本文核查某 Lean 仓库中未被作者列为公布成果的“更多定理”：README 列出 62 条，其中 60 条已为本版配好仅依赖 Mathlib 的独立陈述（19–210 行）、待证 challenge，以及不含数学、仅证定义等价并导出结论的 bridge；陈述内容与命名由本版选定。另 2 条为两条 Artin L 函数定理的条件形式。核查显示：陈述可对 Mathlib 编译，bridge 可编译，#print axioms 仅含 Lean 三条标准公理；对 challenge 与 solution 各执行八项检查（con-leche、con-ron、默认内核、paranoid 内核、nanoda、lake comparator 等），480 项全部通过。nanoda 因工作线程栈固定，多线程会栈溢出，改单线程后通过，三条定理曾复跑。整闭包重放未重复，AbcConjecture 除外。表格列出动力高度下界、椭圆挠点界、Büchi 问题、渐近费马、有理距离集、abc 显式推论等定理及行数与结果。

---

## 7. Xorg 服务器 26.1.0 版本发布

**原文标题**: Xorg-Server 26.1.0

**原文链接**: [https://lists.x.org/archives/xorg-announce/2026-December/003775.html](https://lists.x.org/archives/xorg-announce/2026-December/003775.html)

摘要：Alan Coopersmith 宣布发布 X.Org Xservers 26.1.0，包含除 Xwayland 外的全部服务器，如 Xorg、Xephyr、Xnest、Xvfb、Xwin（Windows）与 Xquartz（macOS）。本版仅列出相对 11 月发布的候选版本 RC4（26.0.99.904）之后的改动。官方建议构建 Xorg 时搭配 2026 年 3 月发布的 libpciaccess 0.19 或更新版本，因为至少一项修复依赖该版本引入的新 API，且仅在 meson 检测到时才会调用。主要变更集中于 XQuartz 与 rootless：修复窗口哈希中帧记录的释放后使用、修复帧尺寸调整与绘制流程、限制无框窗口裁剪、修正 Glyphs 损伤区域坐标；新增 AppleWM FrameDrawWithIcon 请求、可访问性支持（向辅助功能客户端报告并操作 X11 窗口、移动与调整窗口）、Dock 图标弹跳、强制退出提示、合并显示变更事件、实时跟踪 Dock 变化；XQuartz 仅接受 8 与 24 位深度并移除多项旧设置。DIX 与输入方面修复首个客户端被拒后的重置、精灵光标初始化及 libX11 Xkb 符号冲突。安全公告明确非合规硬件、服务器崩溃与 DoS 不计为安全问题；另新增并完善 checked-math 溢出检查工具与测试。

---

## 8. AI 正在背离数十年来关于有效解决问题的研究

**原文标题**: AI undermines decades of research on effective problem solving

**原文链接**: [https://www.fast.ai/posts/2026-12-09-problem-finding/](https://www.fast.ai/posts/2026-12-09-problem-finding/)

作者基于其在 NeurIPS 2026 教育分会的演讲指出：半个多世纪的研究表明，难题的关键往往不在求解，而在先找到并定义正确的问题。Getzels 与 Csikszentmihalyi 在芝加哥艺术学院的实验发现，花更多时间探索、更换方案再动笔的"问题发现者"作品更受评委青睐，五年后艺术事业更成功；急于动笔者最易放弃该行业。分子生物学的研究区分"寻找证据"与"寻找假设"；工业设计研究显示问题空间与解决方案空间相互共同演化。然而当前大模型被训练为对边界清晰的问题直接给出答案，恰恰忽略了最难的部分。Almeida 称"最苦的教训"是：选对任务比数据、算力与算法更重要。Narayanan 提出应区分"自动化代理"与"协作代理"，二者在训练、评估与失效模式上应不同，而业界几乎只押注自动化。Acemoglu 提醒要追问"谁的利益、哪些人的利益"。作者主张发展协作式工具（如 SolveIt），并期待更多元的价值观参与塑造 AI 的未来路径。

---

## 9. 美光与苹果扩大合作，将量产美国制造的存储器芯片

**原文标题**: Micron and Apple expand partnership with American-made memory

**原文链接**: [https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/)

美光科技与苹果12月16日宣布达成多项战略协议，扩大双方长期合作。核心是为苹果自研5G基带芯片开发集成内存方案，产品将在美光位于弗吉尼亚州马纳萨斯的工厂制造，涉及约85亿美元直接采购承诺。该内存采用美光1α工艺，将是美国首次量产LPDDR5X，也是美国本土制造的最先进低功耗DRAM，预计2028年投产并延续至2030年以后。美光将追加逾10亿美元扩充马纳萨斯产能，使弗吉尼亚州累计投资超过35亿美元，支持逾3100个制造及社区就业岗位；并延续其在美国存储制造与研发领域超2500亿美元的投资承诺，目前需求持续超过供给。此举呼应苹果"美国制造计划"（AMP）及6000亿美元美国投资承诺，美光成为其最新AMP合作伙伴。苹果CEO约翰·特努斯表示，在消费类产品内存仍趋紧张之际，此为美国本土内存生产迈出的重要一步；美光CEO梅赫特拉称，双方将共同创新，支持未来苹果产品。

---

## 10. Muse Ember 1.1：Meta 最小、最高性价比的多模态模型

**原文标题**: Muse Ember 1.1

**原文链接**: [https://dev.meta.ai/models/muse-ember](https://dev.meta.ai/models/muse-ember)

摘要：Muse Ember 1.1 是 Meta 推出的体积最小、成本最低的多模态模型，专为高频、大规模的 Agent 工作流设计，可并行处理代码修改、工具调用、文档抽取等任务，原生支持文本、图像、音频与视频输入。它擅长多步骤自动化、视觉与 3D 原型构建及长输入快速处理，并可与 Muse Wonder、Muse Spark 搭配，按任务复杂度分配模型能力，用小模型做批量执行、大模型做规划推理与调度。Box、Cline、Oracle、Cloudflare、You.com 等合作方评价其在准确率、速度、token 效率和子任务执行上的优势，如尾部延迟快约 30%、p95 延迟 2.2 秒。基准测试中，其在 AutomationBench-AA（42.2）、Agents' Last Exam（66.4）、Terminal-Bench 4.1（54.0）、Arena-3D（1690 Elo）等指标上优于前代与 Claude Haiku 5.5、GPT-6 Luna。模型上下文窗口 1M，缓存输入每百万 token 0.002 美元、输入 0.07 美元、输出 0.35 美元。接入方式包括 Muse Code、Meta Model API、OpenRouter 与 Google Cloud，订阅分 5/15/50/200 美元四档，另有快速上手示例与开发指南。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 2 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 3 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 4 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 5 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 6 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 7 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 8 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 9 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 10 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 11 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 12 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 13 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 14 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 15 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 16 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 17 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 18 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 19 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 20 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 21 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 22 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 23 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 24 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 25 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 26 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 27 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 28 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 29 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 30 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 31 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 32 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 33 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 34 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 35 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 36 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 37 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 38 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 39 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 40 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 41 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 42 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 43 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 44 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 45 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 46 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 47 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 48 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 49 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 50 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 51 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 52 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 53 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 54 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 55 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 56 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 57 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 58 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 59 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 60 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 61 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 62 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 63 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 64 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 65 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 66 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 67 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 68 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 69 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 70 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 71 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 72 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 73 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 74 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 75 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 76 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 77 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 78 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 79 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 80 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 81 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 82 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 83 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 84 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 85 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 86 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 87 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 88 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 89 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 90 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 91 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 92 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 93 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 94 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 95 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 96 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 97 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 98 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 99 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 100 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 101 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 102 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 103 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 104 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 105 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 106 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 107 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 108 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 109 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 110 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 111 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 112 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 113 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 114 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 115 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 116 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 117 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 118 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 119 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 120 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 121 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 122 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 123 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 124 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 125 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 126 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 127 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 128 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 129 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 130 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 131 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 132 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 133 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 134 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 135 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 136 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 137 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 138 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 139 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 140 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 141 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 142 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 143 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 144 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 145 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 146 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 147 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 148 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 149 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 150 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 151 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 152 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 153 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 154 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 155 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 156 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 157 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 158 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 159 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 160 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 161 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 162 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 163 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 164 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 165 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 166 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 167 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 168 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 169 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 170 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 171 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 172 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 173 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 174 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 175 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 176 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 177 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 178 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 179 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 180 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 181 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 182 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 183 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 184 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 185 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 186 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 187 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 188 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 189 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 190 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 191 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 192 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 193 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 194 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 195 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 196 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 197 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 198 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 199 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 200 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 201 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 202 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 203 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 204 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 205 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 206 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 207 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 208 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 209 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 210 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 211 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 212 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 213 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 214 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 215 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 216 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 217 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 218 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 219 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 220 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 221 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 222 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 223 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 224 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 225 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 226 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 227 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 228 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 229 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 230 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 231 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 232 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 233 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 234 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 235 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 236 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 237 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 238 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 239 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 240 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 241 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 242 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 243 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 244 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 245 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 246 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 247 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 248 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 249 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 250 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 251 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 252 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 253 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 254 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 255 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 256 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 257 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 258 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 259 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 260 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 261 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 262 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 263 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 264 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 265 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 266 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 267 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 268 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 269 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 270 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 271 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 272 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 273 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 274 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 275 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 276 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 277 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 278 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 279 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 280 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 281 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 282 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 283 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 284 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 285 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 286 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 287 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 288 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 289 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 290 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 291 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 292 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 293 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 294 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 295 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 296 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 297 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 298 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 299 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 300 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 301 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 302 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 303 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 304 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 305 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 306 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 307 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 308 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 309 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 310 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 311 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 312 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 313 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 314 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 315 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 316 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 317 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 318 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 319 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 320 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 321 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 322 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 323 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 324 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 325 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 326 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 327 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 328 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 329 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 330 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 331 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 332 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 333 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 334 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 335 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 336 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 337 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 338 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 339 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 340 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 341 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 342 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 343 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 344 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 345 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 346 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 347 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 348 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 349 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 350 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 351 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 352 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 353 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 354 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 355 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 356 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 357 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 358 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 359 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 360 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 361 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 362 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 363 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 364 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 365 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 366 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 367 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 368 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 369 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 370 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 371 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 372 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 373 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 374 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 375 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 376 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 377 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 378 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 379 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 380 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 381 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 382 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 383 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 384 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 385 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 386 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 387 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 388 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 389 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 390 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 391 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 392 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 393 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 394 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 395 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 396 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 397 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 398 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 399 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 400 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 401 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 402 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 403 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 404 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 405 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 406 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 407 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 408 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 409 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 410 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 411 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 412 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 413 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 414 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 415 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 416 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 417 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 418 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 419 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 420 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 421 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 422 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 423 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 424 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 425 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 426 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 427 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 428 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 429 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 430 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 431 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 432 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 433 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 434 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 435 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 436 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 437 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 438 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 439 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 440 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 441 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 442 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 443 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 444 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 445 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 446 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 447 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 448 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 449 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 450 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 451 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 452 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 453 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 454 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 455 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 456 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 457 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 458 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 459 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 460 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 461 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 462 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 463 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 464 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 465 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 466 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 467 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 468 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 469 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 470 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 471 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 472 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 473 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 474 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 475 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 476 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 477 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 478 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 479 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 480 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 481 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 482 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 483 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 484 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 485 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 486 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 487 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 488 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 489 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 490 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 491 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 492 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 493 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 494 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 495 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 496 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 497 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 498 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 499 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 500 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 501 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 502 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 503 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 504 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 505 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 506 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 507 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 508 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 509 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 510 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 511 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 512 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 513 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 514 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 515 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 516 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 517 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 518 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 519 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 520 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 521 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 522 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 523 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 524 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 525 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 526 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 527 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 528 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 529 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 530 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 531 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 532 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 533 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 534 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 535 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 536 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 537 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 538 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 539 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 540 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 541 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 542 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 543 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 544 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 545 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 546 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 547 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 548 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 549 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 550 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 551 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 552 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 553 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 554 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 555 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 556 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 557 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 558 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 559 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 560 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 561 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 562 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 563 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 564 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 565 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 566 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 567 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 568 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 569 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 570 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 571 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 572 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 573 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 574 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 575 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 576 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 577 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 578 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 579 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 580 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 581 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 582 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 583 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 584 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 585 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 586 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 587 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 588 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 589 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 590 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 591 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 592 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 593 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 594 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 595 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 596 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 597 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 598 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 599 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 600 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 601 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 602 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 603 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 604 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 605 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 606 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 607 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 608 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 609 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 610 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 611 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 612 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 613 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 614 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 615 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 616 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 617 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 618 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 619 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 620 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 621 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 622 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 623 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 624 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 625 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 626 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 627 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 628 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 629 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 630 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 631 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 632 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 633 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
