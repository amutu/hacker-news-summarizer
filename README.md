# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-24.md)

*最后自动更新时间: 2026-12-24 06:43:45*
## 1. Shellvetica：运行在字体里的操作系统

**原文标题**: Shellvetica

**原文链接**: [https://eieio.games/shellvetica/](https://eieio.games/shellvetica/)

摘要：Shellvetica 是一个现代、便携、类 Unix 的“字体操作系统”，它借助 TrueType 字形排版技术，把整套操作系统呈现在一个字体文件中，整页内容不依赖任何 JavaScript。它对 Unix 用户友好，适合基础数据处理（如 cut、grep 等命令）和文本编辑（使用 Unix 标准编辑器 ed），并遵循 Unix 的文件与目录权限约定。使用方式很简单：先输入“$”再接命令名，需要回车时输入“空格＋反斜杠”组合，直接按回车无效。由于文本编辑器本身的限制，超过二十行左右的长会话可能出现内存不足，此时可删除部分已输入的命令来缓解。部分现代浏览器也能运行 Shellvetica，但苹果新版 Safari 表现可能不佳。用户可分别下载 Shellvetica 字体文件与许可证，安装后（步骤依操作系统而异）在文本编辑器中选用该字体即可，其字形取自 Wei Huang 的 Fragment Mono。作者提示：在非 Unix 主机系统（如微软 Windows）上部分功能可能失效，其他缺陷可发邮件反馈，但团队不保证回复。

---

## 2. 我们正进入软件奇点

**原文标题**: We are entering the software singularity

**原文链接**: [https://borischerny.com/ai/2026/12/21/software-singularity.html](https://borischerny.com/ai/2026/12/21/software-singularity.html)

作者将软件史分为三段：机器码与汇编（1948–1957）、高级语言（1957–2024）、AI 提示（2024 至今）。每次抽象升级都把“摩擦”（即交易成本）降低一个数量级，让更多人能编程，软件总量激增。如今大模型再次降低摩擦：模型可自主完成的任务时长从 2025 年 3 月的约 50 分钟延长到 30–40 小时；Claude Code 上线时 AI 仅占 Anthropic 合并代码的个位数百分比，15 个月后超过 80%，现已接近 100%；Google 新代码中 AI 占比约四分之三。产量激增的同时缺陷更少、可靠性更高，审查与发布流程也在自动化，但过程并非坦途（三月曾上线一个“失忆”缺陷）。提速源于逐环节消除瓶颈、基础设施本身也是代码，以及精简流程、充分授权的文化。项目周期大幅压缩，长期路线图失效，团队重点转为界定问题与系统设计。真正的限制不再是写代码，而是想象力。作者称之为“软件奇点”：构建软件比规划软件更快；它窄于 Good、Vinge 等人的奇点概念，可能是通用奇点的最初迹象。

---

## 3. Show HN：追踪 Hacker News 上对各家 AI 实验室及其模型的情绪

**原文标题**: Show HN: Tracking HN sentiment on AI labs and their models

**原文链接**: [https://www.adriankrebs.ch/hn-lab-sentiment/](https://www.adriankrebs.ch/hn-lab-sentiment/)

摘要：该项目用图表呈现 Hacker News 评论对 AI 公司的情绪与讨论热度：可按 2023 年起逐月或近 12 周查看，核心指标是提及某实验室的评论中正面与负面占比之差（净得分），覆盖 OpenAI、Anthropic、Google、DeepSeek、Qwen、Kimi/GLM/MiniMax、Meta、xAI、Mistral 等，并提供图表与表格视图。数据显示多数实验室净分长期为负且持续走低。第二部分聚焦具体模型口碑——评价的是模型本身而非公司，因此多数模型为正、多数公司为负；净分在发布后 45 天内仍会变动。用户可按最新发布、最高/最低净分、评论数、输入输出价格等筛选排序，表中列出负面与正面占比、净分、评论与评分样本量、与上一代的变化及每百万 token 价格、是否开放权重，并附 HN 搜索链接。例：Mistral 5 净 +68、DeepSeek V4.1 Flash 1214 +66、Gemini 4 Neon +60、GPT-6.3 Astra +44；而 GPT-6 Sol −47、Claude Sonnet 5 −43、Claude Opus 5 −30、GPT-6.2 −31。

---

## 4. 逆向解析一枚能播放圣诞乐曲的1980年代微型芯片（2021）

**原文标题**: Reverse-engineering a tiny 1980s chip that plays Christmas tunes (2021)

**原文链接**: [http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html](http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html)

作者用煮沸的硫酸溶解环氧封装，对1980年代的UM66T音乐芯片进行开盖与逆向分析。该芯片为TO-92三脚封装，外形酷似三极管，接上电池和扬声器即可播放《铃儿响叮当》《圣诞老人来临》《祝你圣诞快乐》等乐曲；裸片仅约1.8×1.8毫米，CMOS工艺，金属线宽约3.3微米，芯片上有8个焊盘（3脚对外，其余用于测试）。它并非微控制器，而完全由触发器和逻辑门构成：64×6位旋律ROM存放4位音高索引与2位音长，音阶ROM把音高索引映射为分频初值；音高产生电路采用7位线性反馈移位寄存器，从ROM加载初值并运行到1000000为止，以省去计数器晶体管，频率为32768÷步数（如B5需34步，约963Hz）。片内RC-反相器振荡器产生64kHz时钟，经九级二分频、节奏ROM、节拍发生器和速度发生器决定音长与速度（128–1920拍/分），6位计数器充当程序计数器，另有少量逻辑门处理启动与测试模式（测试时歌曲加速512倍）。只需改动金属层掩膜，即可生产不同曲目、音阶和速度的版本；作者以“没有什么比把一枚略微跑调的圣诞歌曲芯片开盖更能体现圣诞精神”作结。

---

## 5. 《Paged Out!》第 10 期（PDF）

**原文标题**: Paged Out Issue #10 [pdf]

**原文链接**: [https://pagedout.institute/download/PagedOut_010.pdf](https://pagedout.institute/download/PagedOut_010.pdf)

摘要：该文件为 Ghostscript 生成的 PDF 2.0 文档，卷首保留了完整的转换命令与参数：采用 /prepress 预设、不自动旋转页面、嵌入并子集化字体、RGB 色彩不转换、彩色与灰度图像 720 dpi 双三次重采样、单色图像 2880 dpi 并以 CCITT Fax 编码、启用透明与重叠打印设置、页面压缩与 Flate 压缩、去重图像等。正文部分仅呈现多个对象（如 164、169、240、302、339 号）的压缩二进制流，无可解析的明文文本，因此无法从中提取具体文章内容。从标题可知，这是面向黑客与极客文化的免费可打印纯文本杂志《Paged Out!》的第 10 期，该刊以 ASCII 艺术排版为特色，内容通常涵盖编程、逆向工程、复古计算机与硬件DIY等主题，供读者自行打印装订成册。

---

## 6. 用普通 Rust 击败高度优化的 CUDA

**原文标题**: Beating optimized CUDA with ordinary Rust

**原文链接**: [https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/)

VectorWare 称其把 Rust 标准库、async/await、线程与 SIMD 移植到了 GPU 上：每个 std::thread 对应一个 warp，每个 SIMD 通道对应 warp 的一条通道。因此 CPU 端的性能优化经验（多线程、SIMD、减少线程竞争、让数据靠近计算）同样适用于 GPU，原本为 CPU 写的高性能 Rust 代码无需修改即可在 GPU 上运行并提速，Mandelbrot 示例在 DGX Spark 上 GPU 比 CPU 快约 10 倍。

文中以两个案例验证：一是给 blake3 加入 portable SIMD、增大每线程工作块、改为连续内存读取，GPU 吞吐从 8.1 GB/s 提升到 103.3 GB/s（CPU 为 31.3 GB/s，快 3.3 倍），且这些改动在 CPU 上也比手写 NEON 代码更快；二是把 CPU 端 Rust 实现 hyalite 移植到 GPU，仅用 std::thread 与 std::simd、无 unsafe 或 GPU 专用代码，就在 GB10、H100、B200、L40S、A100 五种 GPU 上超过专家手写并针对各代 GPU 调优的 CUDASW++ 4.0（快 4%–18%），并在部分芯片上功耗低 6%–14%。作者认为这使 GPU 优化与 CPU 优化合而为一，也让 AI 编码代理更容易胜任 GPU 编程。

---

## 7. 运动不会导致男性患心房颤动

**原文标题**: Exercise does not cause Atrial Fibrillation in men

**原文链接**: [https://www.hippocraticpost.com/heart-lung/exercise-does-not-cause-atrial-fibrillation-in-men/](https://www.hippocraticpost.com/heart-lung/exercise-does-not-cause-atrial-fibrillation-in-men/)

无法访问该文章链接

---

## 8. AI Agent 沙箱选型：Firecracker 与 gVisor 对比

**原文标题**: Firecracker vs. GVisor for AI Agent Sandboxes

**原文链接**: [https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)

摘要：文章为 AI Agent 沙箱比较两种隔离方案。Firecracker 是基于 KVM 的 Rust 虚拟机监控器，每个沙箱独享客户机 Linux 内核，配合 jailer、seccomp、cgroups 等多层防护；无需特殊配置即可运行 Docker/Compose、数据库和各类测试套件，支持 ext4 等块设备文件系统、KVM 与全量快照（暂停后内存不丢），但依赖 KVM（AWS Nitro Sandbox 例外，不能快照），启动约 125ms、VMM 开销约 5MiB，GPU 直通仍为开发者预览。gVisor 用 Go 编写的用户态内核 Sentry 拦截系统调用，仅需 Linux 主机、可在无嵌套虚拟化的云 VM 上运行，并已通过 nvproxy 支持 NVIDIA GPU；但仅实现 385 个 amd64 系统调用中的 295 个，缺少 ext4 等块文件系统，iptables 与 io_uring 受限，容器内跑 Docker 需专用参数。结论：工具链固定且经测试宜用 gVisor（如 Kubernetes RuntimeClass），工具链多变、需完整内核或 Docker 则选 Firecracker。文中还列出 2026 年双方披露的漏洞（PwnEscape、Copy Fail 等）及修复与各家立场。

---

## 9. Perplexity 工程版发布介绍

**原文标题**: Perplexity for Engineering

**原文链接**: [https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)

无法访问该文章链接

---

## 10. 整数分解可归约至求解纳什均衡

**原文标题**: Integer Factorization Reduces to Finding Nash Equilibrium

**原文链接**: [https://hexagonmath.org/2612.06298v1](https://hexagonmath.org/2612.06298v1)

摘要：本文给出一个多项式时间归约，将整数分解问题纳入PPAD复杂度类。核心构造是随机化的，但可借助近期由AI推动的解析数论进展（如Dedekind zeta函数的准黎曼猜想类结果，并有Lean形式化验证）予以去随机化。该思路与构造方式和现有证明纳什均衡计算密码学硬度的方法截然不同，尤其不意味着CLS类的硬度。文后附来源声明：主要结果由作者与多个AI系统及人类专家（Daskalakis、Sotiraki、Zadik）历时约两年讨论获得，高层思路两年前提出，关键步骤在GPT Astra 6.2发布后完成，证明于2026年12月17日在6.3辅助下完成。人类作者已理解、验证并大幅简化证明，计划数周内上传更易懂版本；关于PPAD及通用群模型中TFNP复杂度的其他结果也在准备中。所用工具包括ChatGPT 6.2/6.3/5.6与Claude Fable 5.1。该文由Manolis Zampetakis提交，共14页，2026年12月23日按审核意见修订。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 2 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 3 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 4 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 5 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 6 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 7 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 8 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 9 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 10 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 11 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 12 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 13 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 14 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 15 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 16 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 17 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 18 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 19 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 20 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 21 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 22 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 23 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 24 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 25 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 26 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 27 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 28 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 29 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 30 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 31 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 32 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 33 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 34 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 35 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 36 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 37 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 38 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 39 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 40 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 41 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 42 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 43 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 44 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 45 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 46 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 47 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 48 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 49 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 50 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 51 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 52 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 53 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 54 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 55 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 56 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 57 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 58 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 59 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 60 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 61 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 62 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 63 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 64 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 65 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 66 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 67 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 68 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 69 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 70 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 71 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 72 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 73 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 74 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 75 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 76 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 77 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 78 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 79 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 80 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 81 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 82 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 83 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 84 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 85 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 86 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 87 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 88 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 89 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 90 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 91 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 92 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 93 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 94 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 95 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 96 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 97 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 98 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 99 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 100 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 101 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 102 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 103 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 104 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 105 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 106 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 107 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 108 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 109 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 110 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 111 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 112 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 113 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 114 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 115 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 116 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 117 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 118 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 119 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 120 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 121 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 122 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 123 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 124 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 125 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 126 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 127 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 128 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 129 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 130 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 131 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 132 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 133 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 134 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 135 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 136 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 137 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 138 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 139 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 140 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 141 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 142 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 143 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 144 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 145 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 146 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 147 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 148 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 149 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 150 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 151 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 152 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 153 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 154 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 155 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 156 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 157 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 158 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 159 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 160 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 161 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 162 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 163 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 164 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 165 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 166 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 167 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 168 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 169 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 170 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 171 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 172 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 173 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 174 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 175 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 176 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 177 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 178 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 179 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 180 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 181 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 182 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 183 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 184 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 185 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 186 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 187 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 188 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 189 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 190 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 191 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 192 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 193 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 194 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 195 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 196 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 197 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 198 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 199 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 200 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 201 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 202 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 203 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 204 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 205 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 206 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 207 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 208 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 209 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 210 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 211 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 212 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 213 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 214 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 215 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 216 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 217 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 218 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 219 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 220 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 221 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 222 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 223 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 224 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 225 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 226 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 227 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 228 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 229 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 230 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 231 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 232 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 233 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 234 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 235 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 236 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 237 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 238 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 239 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 240 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 241 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 242 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 243 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 244 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 245 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 246 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 247 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 248 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 249 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 250 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 251 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 252 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 253 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 254 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 255 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 256 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 257 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 258 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 259 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 260 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 261 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 262 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 263 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 264 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 265 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 266 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 267 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 268 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 269 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 270 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 271 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 272 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 273 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 274 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 275 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 276 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 277 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 278 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 279 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 280 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 281 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 282 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 283 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 284 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 285 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 286 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 287 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 288 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 289 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 290 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 291 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 292 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 293 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 294 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 295 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 296 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 297 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 298 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 299 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 300 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 301 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 302 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 303 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 304 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 305 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 306 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 307 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 308 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 309 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 310 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 311 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 312 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 313 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 314 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 315 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 316 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 317 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 318 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 319 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 320 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 321 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 322 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 323 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 324 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 325 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 326 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 327 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 328 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 329 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 330 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 331 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 332 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 333 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 334 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 335 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 336 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 337 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 338 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 339 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 340 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 341 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 342 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 343 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 344 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 345 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 346 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 347 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 348 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 349 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 350 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 351 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 352 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 353 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 354 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 355 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 356 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 357 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 358 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 359 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 360 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 361 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 362 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 363 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 364 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 365 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 366 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 367 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 368 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 369 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 370 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 371 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 372 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 373 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 374 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 375 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 376 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 377 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 378 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 379 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 380 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 381 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 382 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 383 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 384 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 385 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 386 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 387 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 388 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 389 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 390 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 391 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 392 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 393 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 394 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 395 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 396 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 397 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 398 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 399 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 400 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 401 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 402 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 403 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 404 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 405 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 406 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 407 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 408 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 409 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 410 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 411 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 412 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 413 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 414 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 415 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 416 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 417 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 418 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 419 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 420 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 421 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 422 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 423 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 424 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 425 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 426 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 427 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 428 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 429 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 430 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 431 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 432 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 433 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 434 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 435 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 436 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 437 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 438 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 439 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 440 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 441 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 442 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 443 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 444 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 445 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 446 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 447 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 448 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 449 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 450 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 451 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 452 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 453 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 454 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 455 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 456 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 457 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 458 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 459 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 460 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 461 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 462 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 463 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 464 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 465 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 466 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 467 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 468 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 469 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 470 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 471 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 472 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 473 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 474 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 475 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 476 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 477 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 478 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 479 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 480 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 481 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 482 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 483 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 484 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 485 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 486 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 487 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 488 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 489 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 490 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 491 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 492 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 493 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 494 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 495 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 496 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 497 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 498 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 499 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 500 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 501 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 502 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 503 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 504 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 505 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 506 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 507 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 508 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 509 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 510 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 511 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 512 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 513 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 514 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 515 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 516 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 517 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 518 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 519 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 520 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 521 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 522 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 523 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 524 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 525 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 526 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 527 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 528 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 529 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 530 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 531 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 532 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 533 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 534 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 535 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 536 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 537 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 538 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 539 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 540 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 541 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 542 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 543 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 544 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 545 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 546 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 547 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 548 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 549 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 550 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 551 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 552 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 553 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 554 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 555 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 556 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 557 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 558 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 559 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 560 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 561 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 562 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 563 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 564 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 565 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 566 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 567 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 568 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 569 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 570 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 571 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 572 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 573 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 574 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 575 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 576 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 577 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 578 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 579 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 580 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 581 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 582 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 583 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 584 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 585 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 586 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 587 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 588 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 589 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 590 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 591 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 592 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 593 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 594 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 595 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 596 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 597 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 598 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 599 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 600 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 601 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 602 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 603 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 604 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 605 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 606 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 607 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 608 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 609 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 610 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 611 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 612 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 613 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 614 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 615 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 616 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 617 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 618 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 619 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 620 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 621 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 622 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 623 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 624 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 625 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 626 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 627 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 628 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 629 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 630 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 631 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 632 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 633 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 634 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 635 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 636 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 637 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 638 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 639 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 640 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
