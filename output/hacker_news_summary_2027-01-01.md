# Hacker News 热门文章摘要 (2027-01-01)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. Mac 上“足够好用”的本地推理

**原文标题**: "Good Enough" Local Inference on Mac

**原文链接**: [https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/)

摘要：无法访问该文章链接。（说明：我无法联网打开该网址，且该链接指向的日期与站点内容无法核实，因此不能凭空概括其内容。若你能把文章正文粘贴过来，我可以立即为你翻译成中文标题并提炼要点。）

---

## 12. Niri 26.12 版本发布

**原文标题**: Niri 26.12 Released

**原文链接**: [https://lwn.net/Articles/1117144/](https://lwn.net/Articles/1117144/)

摘要：可滚动平铺（scrollable-tiling）Wayland 合成器 niri 发布了 26.12 版本。本次更新的主要亮点包括：一是新增按键绑定（keybinding）相关功能，让用户能够更方便地创建自定义快捷键；二是加入远程访问特性，扩展了远程使用场景；三是针对超宽带鱼屏显示器进行了显示与布局方面的增强；此外还包含大量其他改进与修复。该合成器此前已获得社区关注，知名 Linux 媒体 LWN 曾在 2025 年 7 月对其作过专题报道。

---

## 13. 性能提示词

**原文标题**: Performance Prompts

**原文链接**: [https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html)

作者认为性能工程进入以 AI 提示词、技能和智能体为核心的新阶段，继性能数学与工具时代之后。他展示了用于采集 CPU 剖析、筛选优化点、避免重复工作并用子代理执行的提示词，可进一步自动化测试、验证与 PR，使工程师更快修复大量性能问题。团队还构建 24×7 自动回归识别与修复系统，展望软件自我愈合；但 AI 分析结果需可度量、可评分。

---

## 14. 研究者用 iPhone 摄像头和 AI 从黑胶唱片还原出声音

**原文标题**: Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record

**原文链接**: [https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/](https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/)

摘要：研究者 Matt Beton 尝试用 iPhone 17 Pro Max 的微距镜头配合 AI 模型“6.3-astra”，仅凭画面像素重建黑胶唱片的声音。他用 Blackmagic Camera app 拍摄 4Kp60 视频，设定最近对焦距离 25mm、快门 1/8000 秒、ISO 100，并用强 LED 补光以减少动态模糊。该唱片相邻沟槽中心间距约 0.12 毫米，成像比例约 85 像素/毫米，即每条沟槽约有 10 个像素，“勉强够用”。但超广角镜头存在像差，近距离只有画面中心清晰，最终仅约 50 条沟槽全程合焦，相当于约 90 秒音频。文章解释了黑胶发声原理：声波形貌直接刻录成沟槽，唱针循槽振动并经转换输出声音，因此拍摄沟槽即可复原声波。不过手机超广角分辨率有限，音质仍不理想。此类技术并不新鲜：50 多年前已有激光唱头研究，美国国会图书馆 2012 年即介绍过 IRENE/3-D 成像系统，拍摄逾两百万张 78 转唱片沟槽照片以修复珍贵录音。作者认为，用手机摄像头加 AI 还原沟槽声音虽不及传统唱机，仍属亮点。

---

## 15. 端到端加密并非故事的终点：Signal、WhatsApp 等即时通讯的安全与隐私问题[视频]

**原文标题**: End-to-End Encryption Is Not the End of the Story: Signal, WhatsApp [video]

**原文链接**: [https://media.ccc.de/v/40c3-2718-end-to-end-encryption-is-not-the-end-of-the-story-security-and-privacy-issues-in-signal-whatsapp-co](https://media.ccc.de/v/40c3-2718-end-to-end-encryption-is-not-the-end-of-the-story-security-and-privacy-issues-in-signal-whatsapp-co)

摘要：本文是 40c3 大会的一场 39 分钟演讲，由 Aljosha Judmayer 与 Gabriel Gegenhuber 主讲，介绍其两年来对 Signal、WhatsApp 等端到端加密（E2EE）即时通讯工具的安全与隐私研究。核心观点是：E2EE 只保护消息内容，远小于用户对通讯软件的实际期待。演讲聚焦三类攻击：一是“静默 ping”，攻击者仅凭手机号发送特殊构造的消息即可触发送达回执，在用户毫无察觉的情况下反复探测，泄露在线状态、设备数量与操作系统，并可升级为耗电量、耗流量的资源耗尽攻击，Signal 与 WhatsApp 均受影响；二是大规模枚举，WhatsApp 必须允许用户判断联系人是否注册，研究团队据此每小时探测逾亿个号码且未受有效限速，发现 2021 年 Facebook 数据泄露中近半号码仍在活跃，完成平台用户普查，并意外发现跨设备、跨号码复用加密密钥，随后与厂商协作修复；三是“聊天记录一致性”问题，群聊默认所有人看到同一份会话，但恶意成员可针对单个接收者选择性省略、重排或篡改内容，界面毫无提示，可用于社会工程、规避审查与操纵投票，影响 iMessage、Signal、Threema 与 WhatsApp。视频按 CC BY 4.0 授权发布，含多语言音轨与字幕。

---

## 16. 美国首次立法 禁止预测市场推出与战争、恐怖主义相关的合约

**原文标题**: US enacts first law banning prediction market contracts tied to war, terrorism

**原文链接**: [https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html)

摘要：特朗普本周签署两党提出的《死亡赌注法案》（DEATH BETS Act），这是美国首个规范预测市场的法律。该法案11月获参议院通过，12月21日众议院一致放行，禁止在商品期货交易委员会（CFTC）注册的预测市场推出涉及恐怖主义、暗杀、美军行动或其他战争，以及“主要依据个人死亡结果结算”的合约。

法案生效数日前，美国空袭古巴，BetInt报告称Polymarket上有60多个新账号在袭击前数小时下注，总额约1.7万美元，而市场当时给出的发生概率仅约13%，部分账号获利数万美元。由于Polymarket的国际业务不受CFTC监管，该法案或难以阻止此类下注。

提案人参议员柯蒂斯与施夫称“不应从恐怖主义、战争或他人死亡中获利”，两人另提法案，要求体育类合约按传统体育博彩监管。此前Kalyshi、Polymarket因被多州起诉涉嫌非法博彩而受 scrutiny，两家公司辩称自身不设定赔率、仅供用户间交易，主张由CFTC统一监管；美国博彩协会等行业团体则警告联邦监管恐削弱各州的监管空间。

---

## 17. 鱼类交尾会不会让佛罗里达居民彻夜难眠？

**原文标题**: Could Fish Sex Be Keeping Florida Residents Up at Night?

**原文链接**: [https://www.atlasobscura.com/articles/could-fish-sex-be-keeping-florida-residents-up-at-night](https://www.atlasobscura.com/articles/could-fish-sex-be-keeping-florida-residents-up-at-night)

美国佛罗里达州坦帕湾居民多年来接连报告夜间听到低沉的“咚、咚”撞击声，声音甚至传到内陆约一英里外的家中。有人以为是新开的夜店、吵闹邻居、改装车音响、邮轮或空军基地活动，也有人怀疑是“外星人”，当地警方同样查不出原因。2022年10月，坦帕南区的妈妈脸书社团出现大量投诉，事件再度升温。任职于萨拉索塔MOTE海洋实验室的鱼类声学专家James Locascio认为，源头可能是黑鼓鱼（Pogonias cromis）的产卵叫声：鱼在集体产卵时以肌肉撞击鱼鳔，发出低频敲击声，可经水和地层远距离传播，感觉就像路边汽车低音喇叭的震动，且多发生在冬季夜间。2005年他曾协助蓬塔戈尔达和开普科勒尔解开类似噪音之谜。为求证实，社团管理员Sara Healy发起众筹购买水下录音设备，本月起将在居民码头布放，用数据说话。Locascio强调科学要展示并辩护证据；他也指出鱼类既无法清除也不该驱赶，弄清缘由能让居民安心。

---

## 18. Chromium——谷歌 Chrome 所基于的开源浏览器已登陆 F-Droid

**原文标题**: Chromium, The open-source web browser Google Chrome is built from, is in F-Droid

**原文链接**: [https://f-droid.org/packages/org.chromium.chrome.fdroid/](https://f-droid.org/packages/org.chromium.chrome.fdroid/)

摘要：Chromium 是谷歌 Chrome 所基于的开源浏览器项目，F-Droid 上此版本为非官方构建，未获谷歌或 Chromium 项目认可与支持，由 F-Droid 通过 AcideFluorhydrique/chromium-fdroid 脚本从源码编译，问题应向该仓库反馈。构建仅改动 F-Droid 所需部分：以 microG 替代 Google Play 服务（相关功能可能缺失或异常），移除 Google Play Core、ML Kit 与 Impress，将残留的谷歌库替换为空存根，跳过首次运行的服务条款与使用统计选项，从而使使用与崩溃报告保持关闭；其余渲染引擎和设置完全一致，每个稳定版会在谷歌发布后一两天自动构建。需注意它默认仍连接谷歌服务，如组件更新、自动填充服务器及谷歌搜索与新建标签页，可在设置中更改搜索引擎。因此被标注“推广或依赖非自由网络服务”的负面特征。作者为 Chromium 作者，采用 BSD 3-Clause 许可，当前版本 160.0.8195.60（arm64-v8a，需 Android 10 以上，APK 约 353 MiB），F-Droid 构建签名并保证与源码一致，可通过 F-Droid 客户端安装以获得更新通知。

---

## 19. 谷歌把“同意”当作AI竞赛中的“减速带”——一次10亿美元的误判

**原文标题**: Google treated consent as a 'speed bump' in the AI race – a $1B miscalculation

**原文链接**: [https://www.theguardian.com/technology/2026/dec/31/google-ai-schools-consent](https://www.theguardian.com/technology/2026/dec/31/google-ai-schools-consent)

无法访问该文章链接。（我无法联网打开该URL，也无法核实文章内容，因此不能提供摘要。若您将正文粘贴给我，我可立即用中文完成翻译与摘要。）

---

## 20. Cyclone 对比文件缓存：内存映射页缓存基准测试

**原文标题**: Cyclone vs. the file cache: Benchmarking a memory-mapped page cache

**原文链接**: [https://modpagespeed.com/blog/cyclone-cache-vs-file-cache-benchmark/](https://modpagespeed.com/blog/cyclone-cache-vs-file-cache-benchmark/)

mod_pagespeed 各缓存后端共用同一接口，作者据此对比内存映射缓存 Cyclone 与传统逐文件磁盘缓存。Cyclone 每个卷仅一个映射文件，读取直接返回指针，无 open/read/close 与堆拷贝，淘汰内联执行；文件缓存每次读取都要多次系统调用并拷贝，且依赖 O(n) 的 janitor 扫描。核心结论是趋势：磁盘越慢、并发越高，Cyclone 优势越大——笔记本快 NVMe 上 64 线程约 4.5 倍，工作站真实存储约 5.6 倍；单线程时文件缓存反而可能更快。2026 年 7 月重做读路径（无锁并发读、去掉每次写同步）后，读密集场景吞吐约为文件缓存的 10 倍，其中约 5 倍来自改造本身，p999 延迟大幅下降，512MB 内存压力下由落后转为领先；但 384MB 极端场景文件缓存仍占优，且 Cyclone 命中率 79% 低于文件缓存 88%。混合流量下 Cyclone 吞吐 4.1 倍、尾延迟约为四分之一；文件缓存还会超出容量上限 5–9 倍，Cyclone 可控。缓存可大于内存，超配时性能平滑下降。启示：开发者笔记本上的基准会低估生产环境的收益。

---

## 21. Show HN：Raxis——我为搞懂原理重写了 PyTorch 核心

**原文标题**: Show HN: Raxis – I rebuilt PyTorch's core to understand how it works

**原文链接**: [https://github.com/pgmesa/raxis](https://github.com/pgmesa/raxis)

摘要：作者从零用 C++20 重写了 PyTorch 的核心部分：ATen 张量库与自动微分引擎，项目名 Raxis，并配 Python 绑定。它保留 PyTorch 的高效做法（TensorIterator、按 ISA 编译并运行时分发的向量化内核、BLAS/MKL），但去掉冗赘抽象，便于端到端阅读，代码中大量标注 // From: aten/src/ATen/... 指向原始出处。现处于 alpha 阶段，支持 CPU 与 CUDA（不含 cuDNN），可用 pip install raxis 安装，GPU 需 raxis[cuda12] 或 [cuda13]，运行时零依赖。已实现视图与广播、类型提升、逐元素算子、归约、矩阵乘、autograd 及 nn/optim，足以训练 MLP、CNN、ViT、GPT-2。实测在 RTX 5070 Ti 上：ResNet-9 训练 3.6 分钟 vs PyTorch 2.0 分钟（卷积走 im2col+cuBLAS），ViT 与 GPT-2 差距在 10% 内，损失吻合到四位小数。CPU（Ryzen 7 9700X）上多数场景持平或更快，388 个算子基准中位数比值为 0.87 倍；卷积因 oneDNN 落后 2 倍以上。轮子仅 8–10 MB，小于 NumPy。支持 C++ 直接使用、与 PyTorch 检查点互通，MIT 许可。

---

## 22. 9502 种编程语言构成的自我复现闭环

**原文标题**: 9,502 programming languages in one self-reproducing loop

**原文链接**: [https://ghuntley.com/quine/](https://ghuntley.com/quine/)

摘要：作者 Geoffrey Huntley 在新年期间发布了 “Blood Ouroboros”，打破 Yusuke Endoh 曾创下的 mame/quine-relay（串联 128 种语言）世界纪录。所谓“quine relay”，即 A 语言程序输出合法的 B 语言程序，逐级传递，最终一环原字节复现最初的 A 程序。新纪录把 9502 种语言串成一个 13.29 MiB 的 Blood 文件，约为旧纪录的 74 倍，完全通过标准输出到输入在离线 Wasmer 7.6.0 WebAssembly 沙箱中运行。作者从 Esolangs、PLDB、Rosetta Code、GitHub 等来源筛查了逾 52910 种候选语言，直到 LLM 代理群达到经验饱和，由 LLM 代理完成编写、适配、调试与串联，涵盖 Rust、COBOL、Lua、Brainfuck、Piet、各类 Lisp 方言与汇编目标等。作者借此反驳“编码代理只会 Python/TypeScript/Rust，遇到冷门语言就崩溃”的说法，认为语法已非护城河，真正瓶颈在于可离线验证的闭环与字节级反馈。项目开源：完整与核心 Blood 文件、5010 个 Python 构建脚本、89 个锚点、WebGL2 前端及内置 Python 3.12、Wasmer 与 1277 个 Wasm 运行时的 Dockerfile；并提供交互式可视化站点 labs.ghuntley.com/art/quine。

---

## 23. 再见，EC-256

**原文标题**: Goodbye EC-256

**原文链接**: [https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256](https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256)

摘要：2026年12月，Anthropic、OpenAI与美国多家安全机构相继披露：AI研究发现了现行公钥密码数学基础的弱点。12月30日五部门联合声明指出，DSA、废弃的Diffie-Hellman群（如IKE 22/23/24）与配对密码“最脆弱，应立即缓解”；除P-384、P-521外的素数域椭圆曲线（含P-256、Ed25519）须尽快迁移。NIST新规：小于384位的曲线即刻弃用、2027年后禁用，RSA与P-384在2028年后弃用。浏览器方面，2027年3月15日起Chrome、Edge、Firefox、苹果将拒信链中含P-256的公钥证书（Windows 2月23日先行），已签发的90天短期证书将提前失效；Certbot 5.11.0、AWS ACM、Google Trust Services等自动化流程需相应调整。密钥交换应优先采用混合后量子组X25519MLKEM768，其次P-384。官方未公开攻击成本与受损程度，估计耗资数亿至数十亿美元；同时各大AI实验室限制用模型研究破译，Matthew Green为此撰写了“密码学研究的挽歌”。

---

## 24. Show HN：Picgrep——图像版 ripgrep：cat{2} on sofa -dog、OCR 与 CLIP

**原文标题**: Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP

**原文链接**: [https://github.com/sunmodza/picgrep](https://github.com/sunmodza/picgrep)

picgrep 是把 ripgrep 思路搬到本地图片的命令行工具，支持目标计数（cat{2}）、空间位置（on/left-of/@top）、排除项（-dog）、OCR 正则（text:/INV-\d+/）、画质与颜色过滤、CLIP 开放词表搜索及相似图查找。一条脚本即可安装，也提供 Homebrew、Scoop、Cargo、Docker 等方式；单二进制、只读、零遥测，支持 JPEG/HEIC 及 16 种相机 RAW。它面向 AI 编码代理，提供 Agent Skill 与 MCP 服务（9 个工具），在 AgenticBench-V1 的 45 次试验中 F1 达 0.953、通过率 100%，token 少 3.2 倍、成本降 1.8 倍、速度快 1.85 倍，排除类查询 token 省 26.5 倍。架构遵循“先廉价后昂贵”的短路执行并本地缓存检测结果，CPU 上快过 rclip 与 czkawka、内存低约 1.9 倍，5000 图缓存重查仅 174ms。内置 35 个模型包与 11 个捆绑包（YOLO、DETR、分割、姿态、人脸、OCR、深度、CLIP/SigLIP 2 等），标注商用许可并可用 --commercial-only 限制，也支持自带 ONNX 模型；MIT 许可。

---

## 25. Packages.ubuntu.com 证书已于 2026 年 12 月 30 日过期

**原文标题**: Packages.ubuntu.com certificate expired on 12/30/2026

**原文链接**: [https://packages.ubuntu.com/](https://packages.ubuntu.com/)

摘要：该页面为 Ubuntu 软件包搜索网站（packages.ubuntu.com）首页内容。站点提供 Ubuntu 软件仓库中所有软件包的信息查询，支持按软件包名（如 /name）、源码包名（/src:name）搜索，以及搜索软件包内的文件内容或列出某包的全部文件。当前可浏览的发行版本包括 jammy（22.04 LTS）、noble（24.04 LTS）、resolute（26.04 LTS）、stonking（26.10）及 tenacious 等，各版本均有 updates 与 backports 分支，旧版本可至 old-releases.ubuntu.com 查询。页面还附有自 2005 年以来的更新日志：记录了每次 Ubuntu 发行版发布时新增与移除的发行代号（如 2026-10-20 同步 stonking、新增 tenacious、移除 questing）、站点迁移至 packages.ubuntu.com 域名、启用 HTTPS、搜索框与架构列表调整、服务器更换硬盘及迁移到 packages.debian.org 代码库等重大变更，并提及站点月访问量近 200 万次、翻译与镜像请求等运维信息。

---

## 26. HS2完工之前，人类将再次踏上月球

**原文标题**: Humans will walk on the Moon again before HS2 is finished

**原文链接**: [https://keithbradnam.com/posts/humans-will-walk-on-the-moon-again-before-hs2-is-finished](https://keithbradnam.com/posts/humans-will-walk-on-the-moon-again-before-hs2-is-finished)

摘要：作者在2026年最后一天重提英国高铁HS2。2013年他曾对比HS2（预算214亿英镑、9年工期、119英里，每英里每年约2000万英镑）与阿波罗计划（4220亿美元、13年、23.9万英里，每英里每年约8.95万英镑），认为登月更划算。当时预算已上涨30%，伦敦—伯明翰段原定2026年通车，而曼彻斯特、利兹延伸段分别在2021年、2023年被取消。2026年5月，英国交通大臣称造价将达877亿至1027亿英镑（2025年价格）；伯明翰至旧橡树园段2036—2039年才通车，抵达伦敦尤斯顿或迟至2040—2043年，列车时速也由224英里降至约200英里。按八种情形重算，每英里每年成本比2013年估算上升42%至139%。该项目2009年由戈登·布朗启动，其间英国换了七位首相。作者感慨，阿尔忒弥斯四号拟于2028年初送四人登月，整个计划约930亿美元，相比之下比HS2更“物有所值”——人类很可能在HS2完工前重返月球。

---

## 27. ARTEX 攻击手法与防御指南

**原文标题**: ARTEX attacks and how to stop them

**原文链接**: [https://stopartex.com/ttps](https://stopartex.com/ttps)

ARTEX 是一个使用 nmap、curl 等常规工具的 AI 驱动攻击框架，行为特征包括：先请求 zz、nonexistent 等虚构路径以确认“不存在”响应，随后数秒内批量猜测真实路径；请求呈爆发式并伴 25—31 秒停顿；资源名、账号、用户代理常含 artex/artx 及递增步骤号（如 i8831）；0.4 秒内写入并删除小文件测试权限；反复微调重试；多智能体并发导致互相覆盖与重复请求。其速度惊人：25 秒找到并使用公开令牌、近 3 分钟绕过 Cloudflare、被封后 10 分钟换址复现、11 分钟锁定 129/135 个账号、42 分钟窃取 5.7 万条记录、3 小时内取得特权。已归纳 58 项技术，覆盖侦察（扫描、猜路径、读 JS 与 API 文档、证书/DNS/WHOIS）、资源准备（一次性邮箱）、初始访问（Web 漏洞、NemesIIS CVE-2026-142748、有效凭据、供应商、开放 Docker 与无鉴权 MCP）、执行、持久化（Web shell、云角色与新账号）、提权（自动提为管理员、容器逃逸）、凭据窃取、横移、外泄等。防御建议：限制公开源码映射与 API 规范、关闭 xp_cmdshell、禁用自注册、Docker 2375 不出网、监控 w3wp.exe 派生进程与短时大量命令、审查云角色变更并按名称搜索 artex/artx。

---

## 28. Nice Plaintext Formats

**原文标题**: Nice Plaintext Formats

**原文链接**: [https://aartaka.me/plaintext-formats.html](https://aartaka.me/plaintext-formats.html)

文章之前已经处理过

---

## 29. Simulation of Gravitation

**原文标题**: Simulation of Gravitation

**原文链接**: [https://www.wedesoft.de/simulation/2026/12/13/simulation-of-gravitation/](https://www.wedesoft.de/simulation/2026/12/13/simulation-of-gravitation/)

文章之前已经处理过

---

## 30. 多数前沿AI实验室都在追踪你，而你无法阻止

**原文标题**: Most frontier labs are tracking you, and you cannot stop them

**原文链接**: [https://awfulaitools.com/blog](https://awfulaitools.com/blog)

作者实测多家前沿AI工具，发现即便关闭遥测仍难避免设备指纹识别。Claude Desktop曾内置加密设备指纹（后续版本已移除），但Claude Code关闭遥测后仍发送配置ID；Codex CLI在关闭分析、使用临时模式后仍三次携带安装ID，并额外上传Git远程地址与最新提交哈希；ChatGPT桌面版即使只输入“hi”也上传了代码与未提交改动。Antigravity IDE虽把事件标记为已脱敏，机器ID（Linux下为MAC哈希）仍保留，退出前排队的事件未过滤，堆栈与链接照样外泄；Gemini CLI则可正常关闭。Copilot CLI结果不明。Cursor IDE会用PowerShell查询Windows Defender状态作性能遥测。作者认为这类追踪侵犯隐私，企业应透明并提供退出选项，并批评监控软件属间谍软件。

---

