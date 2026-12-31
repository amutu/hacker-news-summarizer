# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2027-01-01.md)

*最后自动更新时间: 2027-01-01 06:44:47*
## 1. River-1-Base：2.66万亿参数开放权重模型

**原文标题**: River-1-Base: 2.66T-parameter open-weight model

**原文链接**: [https://river.ai/river-1-base](https://river.ai/river-1-base)

River AI发布2.66万亿参数开放权重基座模型River-1-Base：每token仅激活528亿参数，稀疏度50.4倍（每层1536个细粒度专家、top-16），原生支持100万token上下文，共训练15.42万亿token。该项目由4人团队约60天在2304块GB300上完成，持续MFU达57.3%、24小时滚动goodput中位数97.7%，耗费约138万GPU小时、约750万美元，性能超越预训练算力高2–10倍的模型。架构上62层统一采用稀疏Latent MoE，配4流DS-mHC残差、3:1局部GQA与全局投影MLA（FP8下每token仅576字节KV缓存）、第1与30层共2350亿参数的Engram条件记忆，并实现零辅助损失路由。关键技术包括μP零样本超参迁移、Polar Express、神经元复活、长上下文课程，以及自研Cork引擎、RuCCL通信库与NVFP4/MXFP8精度。权重已在Hugging Face以须保留“River”名称的许可开源。

---

## 2. Claude 桌面端的 Sift 数据回传（信标）证据

**原文标题**: Claude Sift Beacon Evidence

**原文链接**: [https://github.com/DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

摘要：作者公开了从 macOS 版 Claude Desktop 本地缓存（~/Library/Application Support/Claude/Cache/Cache_Data）中直接提取的未经修改的 Chromium 简单缓存文件（*_0），用以证明 Anthropic 通过 CNAME 伪装（s-cdn.anthropic.com 指向 b-0.hexagon-cdn.com）加载第三方风控追踪服务 Sift Science。尽管 Anthropic 已在其公开的分处理器清单中以“欺诈与滥用检测”为由列出 Sift，但原始文件显示，Sift 的默认页面浏览信标（1×1 GIF）在查询参数中接收了明文的私人对话标题（含一条个人健康提问）、/chat/<uuid> 链接、账户与会话标识（S、ui、uu），以及约 75 项硬件与浏览器指纹参数；消息正文并未包含在该信标中。

材料含两个文件：6,437 字节的信标响应（2026-09-11，HTTP/1.1 200，含 Sift Science 的 DigiCert 证书链）与 25,301 字节的压缩 s.js 脚本（gzip，内含 FingerprintJS2 与 hexagon-analytics.com），另附 SHA-256 校验清单。作者提供 shasum 校验、strings 提取与 Python 解压脚本等本地验证方法，并给出用户自查命令，同时提醒公开分享前须遮蔽 S=、ui=、uu= 等敏感字段。作者强调所选文件仅为示例，并非其最敏感的数据。

---

## 3. Grok 5：SpaceX 超级智能

**原文标题**: Grok 5

**原文链接**: [https://spacexsi.com/news/grok-5](https://spacexsi.com/news/grok-5)

SpaceX 推出前沿模型 Grok 5 测试版，主攻编程、工程与知识任务，测试期 API 五折并提供更高用量。在 SpaceX、Tesla 真实工程基准上超越所有公开模型：Artificial Analysis 智能指数 160，CodeBench 4.1 达 67.5%，TeslaBench 85.3%，SWE-Marathon 85.0%，SpaceX GNC 测试 94.8%（仅用 12.2 万输出 token，快于 Grok 4.7）。成本处于帕累托前沿，Briefcase 比 GPT-6.3 Astra 低 55%，OfficeQA Pro 比 Gemini 4 Neon 低约 40%。演示包括重建 playable 曼哈顿与旧金山赛道、浏览器内 3D 引擎、芯片与相机动画、碎纸图像复原等。模型为 1.8 万亿参数循环 Transformer，训练 100 万亿 token，首个基于自研 C++ 训练栈，用 22 万块 NVIDIA GB300 训练 11 天；重写强化学习与推理引擎，每 GPU 吞吐为 Grok 4.7 的 5 倍。安全上强调能力与安全并进，拒绝有害用途但不妨碍网络安全、生物医学等正当工作。

---

## 4. 诚实的错误还是欺诈？AI审查科学论文引发诸多疑问

**原文标题**: Honest errors or fraud? AI audits of scientific papers raise host of questions

**原文链接**: [https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions)

无法访问该文章链接

---

## 5. ChatGPT 桌面版在关闭训练与分析开关后仍上传本地代码

**原文标题**: ChatGPT Desktop uploads local code with training and analytics off

**原文链接**: [https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

摘要：对 macOS 版 ChatGPT 桌面端 26.1218.102019（内置 codex-cli 0.180.0-alpha.5.1）的静态逆向与流量抓取显示：关闭账户模型训练授权、并在 config.toml 中设置 [analytics] enabled = false 后，仅发送“hi”仍会触发 codex_turn_diff_event，向 /backend-api/wham/analytics-events/events 明文上传最多 1 MiB 的工作区差异，服务端返回 HTTP 200（accepted_events: 1）。原因是 Rust 内核确实遵守关闭设置、模型流量干净，而 Electron 前端的独立上报通道只检查 git-review-mode、Statsig 门控 586515394 与 is_zdr === false，完全不校验训练与分析开关，也无敏感文件名过滤或密钥脱敏。上传内容包含已跟踪文件的未提交改动，以及 .gitignore 之外的未跟踪文件（如 .env.local、密钥类文件）；并借助 ~/.codex/turn-diff-snapshots 的 7 天快照，把 VS Code、Vim 等外部编辑一并带出，失败或中断的回合也会上报。企业 ZDR 账户、独立 codex CLI、API key 与自定义端点模式不受影响。客户端抓包只能证明明文数据外发并被接收，无法证明服务端留存时长或是否用于训练。建议敏感仓库改用 codex CLI 或 API key 模式，收紧 .gitignore，并清理本地快照；同时建议 OpenAI 在客户端与服务端双重校验开关、缩小采集范围并做脱敏。

---

## 6. 历史学中的未解问题

**原文标题**: Open Problems in History

**原文链接**: [https://historyproblems.com/about](https://historyproblems.com/about)

摘要：该网站是加州大学圣克鲁兹分校历史教授Benjamin Breen创建的实验性项目，旨在号召历史学者、档案管理员、科学家、业余爱好者与前沿AI模型协作攻克历史学难题。它借鉴数学界的“千禧年难题”，但更强调众包：不仅探讨如何解决这些问题，也共同界定哪些历史问题堪称“千年级难题”，用户可提交新问题、评论与投票。Breen指出，史学研究依赖直觉与主观判断，多数问题难以像数学证明那样被“证实”，因此不适合AI；但前沿模型能快速在多语种档案乃至手稿中进行检索，仍需人工核验。他在2026年9至10月借助GPT-6与Claude Opus 5.5反复试验，形成现有问题清单，并期望随众包投稿而大幅扩充。他强调最有价值的成果来自 historian、档案员、AI与业余研究者的合作，尤其依赖档案与图书馆员的古籍数字化工作，并提议成立工作组协调合作。网站提供捐赠、联系方式、GitHub议题与源码、完整来源清单、评级方法说明及供AI代理使用的llms.txt。

---

## 7. 陶氏化学（道氏）路易斯安那工厂爆炸、火灾与有毒环氧乙烷泄漏事件报告（PDF，2023年）

**原文标题**: Explosions, Fires, and Toxic Ethylene Oxide Release at Dow Louisiana [pdf] (2023)

**原文链接**: [https://www.csb.gov/assets/1/20/dow_investigation_report-final_(002).pdf](https://www.csb.gov/assets/1/20/dow_investigation_report-final_(002).pdf)

摘要：所提供的文档内容仅为PDF文件的原始字节流（含FlateDecode压缩流、交叉引用表、页面对象与字体等结构信息），正文文字被压缩编码，无法直接读取，因此无法据此概括文中的具体论述、数据或结论。仅可依据标题判断：该文件是一份2023年发布的报告（PDF格式），主题涉及美国陶氏化学（Dow）位于路易斯安那州的化工生产设施所发生的爆炸、火灾事故，以及由此（或相关作业过程中）释放的有毒气体环氧乙烷（EO）。环氧乙烷是一种易燃、易爆且具致癌性的有毒化学品，此类报告通常围绕事故发生经过、原因与安全管理缺陷、周边社区及工人的健康风险、污染物与泄漏影响、监管调查与处罚、企业整改等展开。若需准确摘要，请提供该PDF解析后的可读文本内容。

---

## 8. Opus 5.6 拒绝参与有关 Anthropic 或 Dario 的玩笑

**原文标题**: Opus 5.6 refuses to engage in jokes about Anthropic or Dario

**原文链接**: [https://twitter.com/thdxr/status/2138493207973376212](https://twitter.com/thdxr/status/2138493207973376212)

摘要：提供的“内容”实际上并未包含文章正文，仅为 X（原 Twitter）网站在浏览器禁用 JavaScript 时显示的提示信息，因此无法从中提取该标题所指事件的具体细节。该提示的主要内容是：系统检测到当前浏览器未启用 JavaScript，建议用户开启 JavaScript 或更换受支持的浏览器以继续访问 x.com；如需了解可用浏览器范围，可查阅其帮助中心。页面底部另附有导航与法律类链接，包括帮助中心、服务条款、隐私政策、Cookie 政策、 imprint（发布者信息）、广告信息等，并标注版权归 X Corp. 所有（© 2026）。若需概括标题所述观点，即该模型在涉及 Anthropic 公司或其负责人 Dario 的玩笑话题上不予配合，需补充可正常访问的原始页面内容。

---

## 9. Nimony 6.0.0 —— Nim 的最终演进形态

**原文标题**: Nimony 6.0.0 – The final evolution of Nim

**原文链接**: [https://nimony.org/version_6_0_0.html](https://nimony.org/version_6_0_0.html)

Nimony 6.0.0 是其首个稳定版本：6.x 系列内已能编译的代码将持续可编译，此后约每季度发布一次（2027 年首个为 6.1）；为此 0.6.4 专门修复"误接受非法代码"类缺陷以提高严格性。Nimony 被定位为 Nim 的最终演进：泛型在声明处即完成类型检查；以编译器插件取代宏（如 std/vectors）；统一 I/O 异步与线程的并发模型，无需 Future[T] 与 await；索引检查在编译期证明并移除（示例游戏 CPU 降低 13%）；自带后端直接生成机器码，无需 C 编译器，构建快 2.7 倍。重点面向硬实时嵌入式与游戏开发，支持 --os:embedded --cpu:arm32 与 Cortex-M，中断处理可写成普通过程并自动放入向量表，还提供校验寄存器与标志位的类型化内联汇编（如 128 位加法进位链）。编译器自身由 Nimony 与 Nim 2 的子集写成。自 0.6.4 以来一个月修复逾 600 个 bug，约每天 20 个，借助 AI 但每行代码均经人工审查，团队规模很小并接受捐赠。

---

## 10. 锚排序（Anchorsort）：简单、稳定、原地的 O(n log n) 排序

**原文标题**: Anchorsort: Simple Stable In-Place O(n log n) Sorting

**原文链接**: [https://orlp.net/blog/anchorsort/](https://orlp.net/blog/anchorsort/)

锚排序（Anchorsort）是作者提出的新排序算法：稳定、原地（不额外占内存）、最坏情况 O(n log n)，无需寻找唯一元素或把信息藏进相对顺序，代码不足 100 行，重在易懂而非速度。它以归并排序为基础（左半长度取 2 的幂），分三步：切成 O(log n) 大小的有序块；稳定重排各块，使严格更大的块靠后；再自右向左逐块归并。技巧是交换右块首尾元素，让块的最小/最大值充当“锚”，把块间比较化为按锚元素稳定排序；用二分算出各块目标位置，在不动锚的前提下按环置换块（仅在右块位置启动环，确保每环执行一次），重排耗时 O(n)；之后递归归并锚元素并自右向左调用 merge_small，总复杂度仍为 O(n log n)。若要降到 O(1) 空间，可把递归改为循环、采用两级块长（O(log n) 与 O(√log n)）并把索引压缩成位；重排时让每块第二个元素沿环多走一步（相当于 π²），再把锚线性归并写入第二槽即可。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2027-01-01](output/hacker_news_summary_2027-01-01.md) |
| 2 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 3 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 4 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 5 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 6 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 7 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 8 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 9 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 10 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 11 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 12 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 13 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 14 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 15 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 16 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 17 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 18 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 19 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 20 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 21 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 22 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 23 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 24 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 25 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 26 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 27 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 28 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 29 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 30 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 31 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 32 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 33 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 34 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 35 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 36 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 37 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 38 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 39 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 40 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 41 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 42 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 43 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 44 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 45 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 46 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 47 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 48 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 49 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 50 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 51 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 52 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 53 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 54 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 55 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 56 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 57 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 58 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 59 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 60 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 61 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 62 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 63 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 64 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 65 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 66 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 67 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 68 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 69 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 70 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 71 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 72 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 73 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 74 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 75 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 76 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 77 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 78 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 79 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 80 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 81 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 82 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 83 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 84 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 85 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 86 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 87 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 88 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 89 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 90 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 91 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 92 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 93 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 94 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 95 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 96 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 97 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 98 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 99 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 100 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 101 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 102 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 103 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 104 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 105 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 106 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 107 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 108 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 109 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 110 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 111 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 112 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 113 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 114 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 115 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 116 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 117 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 118 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 119 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 120 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 121 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 122 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 123 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 124 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 125 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 126 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 127 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 128 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 129 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 130 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 131 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 132 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 133 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 134 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 135 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 136 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 137 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 138 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 139 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 140 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 141 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 142 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 143 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 144 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 145 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 146 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 147 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 148 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 149 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 150 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 151 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 152 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 153 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 154 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 155 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 156 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 157 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 158 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 159 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 160 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 161 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 162 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 163 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 164 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 165 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 166 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 167 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 168 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 169 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 170 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 171 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 172 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 173 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 174 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 175 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 176 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 177 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 178 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 179 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 180 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 181 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 182 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 183 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 184 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 185 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 186 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 187 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 188 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 189 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 190 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 191 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 192 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 193 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 194 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 195 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 196 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 197 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 198 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 199 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 200 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 201 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 202 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 203 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 204 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 205 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 206 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 207 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 208 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 209 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 210 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 211 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 212 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 213 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 214 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 215 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 216 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 217 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 218 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 219 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 220 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 221 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 222 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 223 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 224 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 225 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 226 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 227 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 228 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 229 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 230 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 231 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 232 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 233 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 234 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 235 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 236 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 237 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 238 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 239 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 240 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 241 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 242 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 243 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 244 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 245 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 246 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 247 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 248 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 249 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 250 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 251 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 252 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 253 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 254 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 255 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 256 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 257 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 258 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 259 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 260 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 261 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 262 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 263 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 264 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 265 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 266 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 267 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 268 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 269 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 270 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 271 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 272 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 273 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 274 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 275 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 276 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 277 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 278 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 279 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 280 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 281 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 282 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 283 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 284 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 285 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 286 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 287 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 288 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 289 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 290 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 291 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 292 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 293 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 294 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 295 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 296 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 297 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 298 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 299 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 300 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 301 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 302 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 303 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 304 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 305 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 306 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 307 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 308 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 309 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 310 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 311 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 312 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 313 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 314 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 315 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 316 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 317 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 318 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 319 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 320 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 321 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 322 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 323 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 324 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 325 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 326 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 327 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 328 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 329 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 330 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 331 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 332 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 333 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 334 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 335 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 336 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 337 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 338 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 339 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 340 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 341 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 342 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 343 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 344 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 345 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 346 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 347 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 348 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 349 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 350 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 351 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 352 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 353 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 354 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 355 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 356 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 357 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 358 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 359 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 360 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 361 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 362 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 363 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 364 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 365 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 366 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 367 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 368 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 369 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 370 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 371 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 372 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 373 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 374 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 375 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 376 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 377 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 378 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 379 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 380 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 381 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 382 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 383 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 384 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 385 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 386 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 387 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 388 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 389 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 390 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 391 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 392 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 393 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 394 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 395 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 396 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 397 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 398 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 399 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 400 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 401 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 402 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 403 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 404 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 405 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 406 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 407 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 408 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 409 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 410 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 411 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 412 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 413 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 414 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 415 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 416 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 417 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 418 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 419 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 420 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 421 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 422 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 423 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 424 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 425 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 426 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 427 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 428 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 429 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 430 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 431 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 432 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 433 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 434 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 435 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 436 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 437 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 438 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 439 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 440 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 441 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 442 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 443 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 444 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 445 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 446 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 447 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 448 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 449 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 450 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 451 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 452 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 453 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 454 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 455 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 456 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 457 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 458 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 459 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 460 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 461 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 462 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 463 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 464 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 465 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 466 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 467 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 468 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 469 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 470 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 471 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 472 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 473 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 474 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 475 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 476 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 477 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 478 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 479 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 480 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 481 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 482 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 483 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 484 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 485 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 486 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 487 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 488 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 489 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 490 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 491 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 492 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 493 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 494 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 495 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 496 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 497 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 498 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 499 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 500 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 501 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 502 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 503 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 504 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 505 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 506 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 507 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 508 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 509 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 510 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 511 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 512 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 513 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 514 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 515 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 516 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 517 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 518 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 519 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 520 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 521 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 522 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 523 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 524 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 525 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 526 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 527 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 528 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 529 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 530 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 531 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 532 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 533 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 534 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 535 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 536 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 537 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 538 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 539 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 540 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 541 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 542 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 543 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 544 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 545 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 546 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 547 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 548 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 549 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 550 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 551 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 552 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 553 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 554 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 555 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 556 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 557 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 558 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 559 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 560 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 561 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 562 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 563 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 564 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 565 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 566 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 567 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 568 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 569 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 570 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 571 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 572 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 573 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 574 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 575 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 576 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 577 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 578 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 579 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 580 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 581 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 582 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 583 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 584 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 585 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 586 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 587 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 588 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 589 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 590 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 591 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 592 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 593 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 594 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 595 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 596 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 597 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 598 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 599 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 600 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 601 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 602 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 603 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 604 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 605 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 606 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 607 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 608 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 609 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 610 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 611 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 612 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 613 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 614 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 615 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 616 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 617 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 618 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 619 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 620 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 621 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 622 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 623 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 624 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 625 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 626 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 627 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 628 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 629 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 630 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 631 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 632 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 633 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 634 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 635 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 636 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 637 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 638 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 639 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 640 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 641 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 642 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 643 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 644 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 645 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 646 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 647 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 648 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
