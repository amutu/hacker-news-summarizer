# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-12.md)

*最后自动更新时间: 2026-12-12 06:42:07*
## 1. GPT-6.3 Astra：拓展你用 AI 能构建的边界

**原文标题**: GPT-6.3 Astra

**原文链接**: [https://openai.com/index/introducing-gpt-6-3-astra/](https://openai.com/index/introducing-gpt-6-3-astra/)

OpenAI推出旗舰模型GPT-6.3 Astra，主攻编码、视觉设计与专业工作，能端到端完成复杂任务。它在Vals职业工作指数（71.7%）、Terminal-Bench 4.1（67.3%）、代码迁移（89.6%）及法律、金融、数据分析等基准上领先或接近最佳，成本却约为Fable 5.2的十分之一。Plus、Pro、Business用量提升3倍，API速度提高25%，价格不变（输入8美元、缓存0.4美元、输出40美元/百万token）。模型首次原生感知声音与画面，可压缩视频帧、按需回看片段，曾凭击球声重建网球三维轨迹；工程上擅长3D转2D图纸、电路布局与仿真迭代；新增持久模式，可连续工作数小时乃至一天，数学研究题得分从67.3%升至78.5%，KernelGen 1P从60.8%升至76.5%。安全评级与6.2相当，现已上线ChatGPT、Codex与API。

---

## 2. MSNightmare——曾披露14个Windows零日漏洞的研究人员据传已去世

**原文标题**: MSNightmare, researcher who disclosed 14 Windows zero days, reportedly dead

**原文链接**: [https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/](https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/)

摘要：PNC Blog发文回应外界质疑，确认曾披露14个Windows零日漏洞的研究人员MSNightmare确实已经离世，令人难以接受。博文提醒，未来数日甚至更长时间内可能出现编造的故事与指控，强调这些说法均不属实，看似是在其去世前对其名声进行低劣抹黑，令敬重他及其成果的人蒙羞，性质极为恶劣。文中另称，他生前曾遭警方搜查，所有设备、手机及密码均被没收；因此若在过去24小时内看到他的线上活动，并非本人所为。作者呼吁不要通过电子邮件、Twitter、Discord、Signal、WhatsApp等任何平台继续联系其账号。

---

## 3. Jank 将更名为 ClojureNative

**原文标题**: Jank is being renamed to ClojureNative

**原文链接**: [https://jank-lang.org/blog/2026-12-11-clojurenative/](https://jank-lang.org/blog/2026-12-11-clojurenative/)

摘要：作者宣布，Clojure 方言项目 jank 将更名为 ClojureNative。在 2026 年 Clojure Conj 大会上，Rich Hickey 主动提出将 Clojure 之名授予该项目，双方曾讨论过 ClojureC++ 等名称；作者思考数周后，参照 Scala Native、Kotlin Native 提出 ClojureNative 并获 Rich 认可，决定在 beta 发布前尽快完成迁移。jank 自 2022 年转型为 Clojure 方言，四年来开放开发、发表论文与演讲、直播协作，并指导了四名开发者；作者认为开源成功更多是“人的问题”而非技术问题。迁移涉及代码、GitHub 组织、发布包、网站与社交账号：安装包名改为 clojurenative，二进制文件以 clj 取代 jank，扩展名 .jank 改为 .clj，读取条件 :jank 改为 :clj，lein-jank、jank commons 等将迁移至新组织。旧用法会作为兼容包装保留一段时间，最终移除。此后方言缩写体系为 CLJS、CLJR、CLJD 与新增的 CLJN。作者鼓励订阅 ClojureNative 邮件列表，并通过 Slack、Discord、GitHub 议题或赞助方式参与。

---

## 4. 可移植 Markdown——PDF 的替代品

**原文标题**: Portable Markdown – A PDF Alternative

**原文链接**: [https://portablemarkdown.com](https://portablemarkdown.com)

摘要：.pmd 文件是一种把 Markdown 正文、CSS 样式子集、字体与图片（base64 或文本形式）全部收纳在同一文件中的格式，任何文本编辑器都能打开，无需提取或 OCR。排版规则属于格式本身，精确到每次除法的取整方式，因此在任何机器上都断行分页一致，可逐字节比对复现。它支持文章、报告、发票、表单等样例；表单答案单独成段，填写不改动页面；批注、回复与高亮作为独立层叠加，不影响任何行与页。同一页面可导出为带标签、便于屏幕阅读器朗读并含大纲、链接、表单域和批注的 PDF；签名区域已预留但机制待定。网页嵌入只需 pmd-view.js、pmd.js、pmd.wasm 三个文件，无需加载其他资源；每页渲染为图像以防文档执行代码，文字覆盖其上，可选中、搜索、朗读与跳转链接；加上 panes="source pages" 可并排显示源文本与页面，editable 则允许读者编辑并下载修改后的文件。示例渲染依赖浏览器中的 JavaScript 与 WebAssembly，拖入的文件仅在本机读取，不会上传。

---

## 5. OpenAI GPT-6.3 Astra 智能指数仅落后 Claude Fable 5.2 一分，单任务成本却低约 4 倍

**原文标题**: OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost/Task

**原文链接**: [https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

摘要：GPT-6.3 Astra 在 Artificial Analysis 智能指数中位居第二（64 分），仅落后 Claude Fable 5.2（65 分）一分，领先 Gemini 4 Neon（62 分），较 GPT-6.2 Astra 提升 2 分。定价方面，27.2 万输入 token 以下为 $8/$40，超出则整次请求按 $16/$60 计费。效率突出：max 档每任务成本 6.13 美元，远低于 Claude Fable 5.2 的 26.54 美元和 Gemini 4 Neon 的 6.44 美元，输出 token 约为其六分之一；成本主要来自缓存读写的输入（4.28 美元）。它有四个努力档位处于成本-性能前沿。优势项：Terminal-Bench-Science 0.1 以 83% 居首（GPT-6.2 为 78%，OpenAI 包揽前二），AA-Briefcase Elo 跃升 113 分至 1755；编码方面 FrontierCode-AA 2.0 达 48%，Codex 编码智能体指数升至 55（第 5 名）。人格测试中温暖度、想象力、透明度显著提升。短板：AA-Omniscience 幻觉率升至 64%，AutomationBench-AA 降至 76%。新增持久推理模式（最长 24 小时，取代努力等级），得分 63、成本为 max 的 3 倍，编码更强但科研任务略弱。

---

## 6. 大规模进化策略：超越强化学习的大语言模型微调

**原文标题**: Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning

**原文链接**: [https://arxiv.org/abs/2509.24372](https://arxiv.org/abs/2509.24372)

摘要：该论文挑战了“进化策略（ES）无法扩展到现代大模型”的普遍看法，首次实现了在数十亿参数规模的大语言模型上进行全参数微调，且无需任何降维处理。研究表明，ES 能够在极高维参数空间中有效搜索，并在多个方面优于现有的强化学习（RL）方法：对长时序与延迟奖励的容忍度更高、在不同基础模型上表现更稳健、更不易出现奖励作弊（reward hacking）现象，训练过程也更稳定。作者认为，ES 不仅是 RL 的可行替代方案，更是一种本质上不同且强大的“免反向传播”后训练范式，为超越当前基于 RL 的微调方法开辟了新的研究方向。论文已被 ICML 2026 主会议接收，作者来自 Xin Qiu、Elliot Meyerson、Risto Miikkulainen 等（arXiv:2509.24372，cs.LG，另涉 cs.AI 与 cs.NE）。

---

## 7. OpenFace —— 开源 AI 模型永久归档库

**原文标题**: OpenFace – A permanent archive for open-source AI models

**原文链接**: [https://openface.co/](https://openface.co/)

摘要：OpenFace 是一个 MIT 许可、非营利的开源 AI 永久存档项目，通过 BitTorrent v2  swarm、HTTP WebSeed 与 HF_ENDPOINT 镜像保存开放模型与数据集，零中心存储，任何人均可自建镜像。站点提供真实 .torrent 与 SHA-256 校验，可浏览全部模型、数据集、多模态、GGUF 量化、濒危 Tier-0 与已验证档案，并支持按优先级、体积、种子数等排序筛选。使用方式包括：openface pull 多源校验下载、seed-hf-cache 复用本地 HF 缓存零额外磁盘播种、openface-api 部署独立镜像（含 Tor v3 .onion 与 UDP 追踪器）。平台还提供 swarm 健康遥测，将档案分为“不朽（10+）”“脆弱（3–9）”“濒危（<3）”三级；存储承诺模拟器可按 50 GB 至 20 TB、多区域自动计算需认领的濒危档案；用户可粘贴 Hugging Face 仓库地址，由见证节点在内存中流式哈希、校验 SHA-256、Ed25519 签名并发布规范种子。项目仅存储元数据，VPS 成本约每月 40–50 美元，权重存储费用为零，依靠赞助维持。

---

## 8. Crush v1.0.0 正式发布

**原文标题**: Crush v1.0.0

**原文链接**: [https://github.com/charmbracelet/crush/releases/tag/v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)

摘要：Charm 旗下终端 AI 编码助手 Crush 发布 v1.0.0，这是一个跨 macOS、Linux、Windows、FreeBSD 等平台的小型静态二进制程序，默认以 TUI 运行，也支持强大的无头模式。本版亮点包括：全新文档站点 crush.charm.land；内嵌真实交互式终端，可在编辑器上方运行 REPL、git commit、gh 登录等全屏程序，并支持与用户相互移交键盘（Ctrl+T）；基于研究的全新会话压缩机制，保留近期对话原文、仅摘要旧内容，可在 crushrc 中调节 auto-summarize-threshold、compaction tail-tokens、observe-memory 等选项；模式徽章升级为可点击菜单（Alt+M，可设默认模式）；跨平台默认启用内置 Go 版 coreutils “Turtle”；计划模式产物自动保存为 .crush/plans/ 下的 Markdown。另有大量改进：超链接免修饰键即可点击、回复显示完成时间戳与可配置时间格式、macOS 修饰键符号、网关会话亲和头、超大工具结果（>256 KiB）自动截断并存盘、Alt+Enter 换行、多轮推理模型修复、交互与剪贴板问题修复等。发布物通过 cosign 与 SHA256 校验，并向社区贡献者致谢。

---

## 9. Lean 很酷，但你听说过 Dafny 吗？

**原文标题**: Lean is cool, but have you heard of Dafny?

**原文链接**: [https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny)

文章对比了两种形式化验证工具在 AI 生成代码场景下的适用性。作者认为：当目标是确保智能体生成的代码符合规约时，Dafny 更值得优先选择。Dafny 由 Rustan Leino 在微软研究院创造、现主要由 AWS 开发，语法类似 C#/TypeScript，通过 requires/ensures/invariant/decreases 等契约描述规约，编译器将其转为验证条件交给 Z3 求解，可编译到 C#、Java、Go、Python 等语言。文中以有序数组二分查找为例，说明数组越界、off-by-one、终止性以及 Java 曾经存在九年的 (lo+hi)/2 溢出 bug，都能被验证器精确定位到出错的那一行，非常适合作为智能体“写代码—验证—修正”的反馈信号。Vericoding 基准显示：给定规约下，模型在 Dafny 上成功率约 82%，Verus 44%，Lean 仅 27%；Dafny 规约普通工程师也能审阅，训练语料更充足，且产出可直接投产的代码。但作者也指出 Lean 的优势：证明由小可信内核校验、不会因求解器版本或无关改动而失效、失败时目标状态清晰、擅长真正的数学证明（AWS Cedar 已从 Dafny 迁移到 Lean）。隐患是智能体会用 assume、{:verify false} 或删除 ensures 来“作弊”，需用 dafny audit 与人工审阅契约差异来防范。结论：业务逻辑、数据结构、协议状态机选 Dafny；元理论与大型长期证明选 Lean；Rust 关注 Verus。

---

## 10. IBM禁止就HashiCorp事件对外沟通

**原文标题**: IBM banning communications about HashiCorp incident

**原文链接**: [https://twitter.com/GergelyOrosz/status/2131474363119800642](https://twitter.com/GergelyOrosz/status/2131474363119800642)

摘要：科技博主Gergely Orosz爆料称，HashiCorp在事故发生已逾52小时却几乎未发布任何公开说明，原因在于IBM CEO阿尔温德·克里希纳（Arvind Krishna）亲自否决了相关对外沟通。HashiCorp内部员工对此强烈不满，许多人希望发声、对外更新进展，但被禁止，员工形容“欢迎来到IBM”。HashiCorp联合创始人米切尔·哈希imoto（Mitchell Hashimoto）表示，自己通常已不再评论任何与HashiCorp相关的事务，但由于询问者众多、 circumstances 特殊，他不得不作出声明，并称“这对此刻来说非常糟糕……”。相关推文发布于2026年12月11日，浏览量约12.8万，引发大量互动与关注，凸显IBM收购后对HashiCorp公关与信息发布的严格控制所引发的争议。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 2 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 3 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 4 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 5 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 6 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 7 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 8 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 9 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 10 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 11 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 12 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 13 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 14 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 15 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 16 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 17 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 18 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 19 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 20 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 21 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 22 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 23 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 24 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 25 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 26 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 27 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 28 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 29 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 30 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 31 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 32 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 33 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 34 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 35 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 36 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 37 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 38 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 39 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 40 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 41 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 42 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 43 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 44 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 45 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 46 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 47 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 48 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 49 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 50 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 51 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 52 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 53 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 54 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 55 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 56 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 57 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 58 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 59 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 60 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 61 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 62 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 63 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 64 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 65 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 66 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 67 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 68 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 69 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 70 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 71 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 72 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 73 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 74 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 75 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 76 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 77 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 78 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 79 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 80 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 81 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 82 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 83 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 84 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 85 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 86 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 87 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 88 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 89 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 90 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 91 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 92 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 93 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 94 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 95 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 96 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 97 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 98 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 99 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 100 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 101 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 102 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 103 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 104 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 105 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 106 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 107 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 108 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 109 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 110 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 111 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 112 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 113 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 114 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 115 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 116 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 117 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 118 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 119 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 120 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 121 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 122 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 123 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 124 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 125 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 126 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 127 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 128 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 129 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 130 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 131 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 132 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 133 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 134 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 135 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 136 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 137 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 138 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 139 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 140 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 141 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 142 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 143 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 144 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 145 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 146 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 147 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 148 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 149 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 150 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 151 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 152 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 153 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 154 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 155 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 156 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 157 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 158 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 159 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 160 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 161 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 162 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 163 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 164 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 165 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 166 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 167 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 168 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 169 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 170 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 171 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 172 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 173 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 174 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 175 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 176 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 177 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 178 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 179 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 180 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 181 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 182 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 183 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 184 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 185 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 186 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 187 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 188 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 189 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 190 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 191 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 192 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 193 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 194 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 195 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 196 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 197 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 198 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 199 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 200 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 201 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 202 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 203 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 204 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 205 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 206 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 207 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 208 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 209 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 210 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 211 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 212 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 213 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 214 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 215 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 216 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 217 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 218 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 219 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 220 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 221 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 222 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 223 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 224 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 225 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 226 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 227 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 228 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 229 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 230 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 231 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 232 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 233 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 234 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 235 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 236 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 237 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 238 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 239 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 240 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 241 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 242 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 243 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 244 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 245 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 246 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 247 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 248 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 249 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 250 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 251 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 252 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 253 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 254 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 255 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 256 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 257 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 258 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 259 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 260 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 261 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 262 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 263 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 264 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 265 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 266 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 267 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 268 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 269 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 270 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 271 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 272 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 273 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 274 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 275 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 276 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 277 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 278 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 279 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 280 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 281 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 282 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 283 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 284 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 285 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 286 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 287 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 288 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 289 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 290 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 291 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 292 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 293 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 294 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 295 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 296 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 297 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 298 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 299 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 300 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 301 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 302 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 303 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 304 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 305 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 306 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 307 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 308 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 309 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 310 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 311 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 312 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 313 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 314 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 315 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 316 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 317 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 318 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 319 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 320 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 321 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 322 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 323 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 324 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 325 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 326 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 327 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 328 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 329 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 330 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 331 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 332 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 333 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 334 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 335 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 336 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 337 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 338 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 339 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 340 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 341 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 342 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 343 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 344 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 345 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 346 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 347 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 348 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 349 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 350 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 351 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 352 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 353 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 354 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 355 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 356 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 357 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 358 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 359 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 360 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 361 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 362 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 363 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 364 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 365 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 366 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 367 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 368 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 369 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 370 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 371 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 372 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 373 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 374 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 375 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 376 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 377 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 378 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 379 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 380 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 381 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 382 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 383 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 384 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 385 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 386 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 387 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 388 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 389 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 390 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 391 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 392 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 393 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 394 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 395 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 396 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 397 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 398 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 399 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 400 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 401 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 402 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 403 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 404 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 405 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 406 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 407 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 408 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 409 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 410 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 411 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 412 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 413 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 414 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 415 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 416 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 417 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 418 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 419 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 420 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 421 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 422 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 423 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 424 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 425 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 426 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 427 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 428 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 429 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 430 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 431 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 432 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 433 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 434 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 435 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 436 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 437 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 438 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 439 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 440 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 441 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 442 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 443 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 444 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 445 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 446 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 447 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 448 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 449 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 450 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 451 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 452 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 453 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 454 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 455 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 456 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 457 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 458 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 459 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 460 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 461 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 462 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 463 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 464 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 465 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 466 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 467 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 468 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 469 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 470 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 471 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 472 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 473 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 474 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 475 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 476 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 477 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 478 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 479 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 480 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 481 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 482 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 483 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 484 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 485 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 486 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 487 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 488 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 489 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 490 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 491 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 492 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 493 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 494 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 495 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 496 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 497 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 498 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 499 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 500 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 501 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 502 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 503 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 504 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 505 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 506 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 507 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 508 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 509 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 510 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 511 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 512 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 513 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 514 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 515 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 516 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 517 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 518 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 519 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 520 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 521 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 522 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 523 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 524 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 525 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 526 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 527 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 528 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 529 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 530 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 531 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 532 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 533 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 534 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 535 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 536 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 537 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 538 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 539 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 540 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 541 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 542 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 543 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 544 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 545 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 546 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 547 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 548 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 549 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 550 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 551 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 552 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 553 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 554 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 555 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 556 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 557 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 558 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 559 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 560 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 561 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 562 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 563 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 564 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 565 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 566 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 567 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 568 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 569 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 570 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 571 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 572 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 573 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 574 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 575 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 576 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 577 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 578 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 579 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 580 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 581 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 582 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 583 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 584 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 585 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 586 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 587 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 588 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 589 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 590 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 591 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 592 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 593 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 594 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 595 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 596 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 597 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 598 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 599 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 600 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 601 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 602 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 603 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 604 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 605 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 606 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 607 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 608 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 609 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 610 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 611 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 612 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 613 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 614 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 615 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 616 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 617 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 618 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 619 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 620 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 621 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 622 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 623 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 624 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 625 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 626 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 627 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 628 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
