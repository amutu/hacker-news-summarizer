# Hacker News 热门文章摘要 (2026-12-25)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. OpenAI Codex 现拒绝通过 MIDI、乐谱和代码创作原创音乐

**原文标题**: OpenAI Codex now refuses to compose original music via MIDI, notation, and code

**原文链接**: [https://github.com/openai/codex/issues/70477](https://github.com/openai/codex/issues/70477)

摘要：GitHub 议题 #70477（2026年12月24日提交，标记为 CLI、model-behavior，状态 Backlog）反映：Codex 引入 Sound 插件后，模型开始拒绝直接以 MIDI、乐谱或代码创作原创音乐，即使不涉及任何版权内容，只会改为生成 WAV 音频再转录。发帖人指出，成品音频无法替代可编辑的 MIDI/乐谱，属完全不同的工作流，要求恢复直接作曲能力并允许用户关闭 Sound。多位用户跟帖印证：即使在 config.toml 中禁用 Sound 或移除 audiogen 技能，模型仍拒绝并提示重新启用已关闭的插件。受影响场景包括受 16MB 体积限制游戏所用的 .xm/.mod 追踪模块、Three.js 小型项目、自适应音乐系统、MIDI+FluidSynth、Ableton 编曲，以及用 Python 编写 FM 合成器与混音完成的完整曲目。有人测试发现 API 与 Playground 开启 Code Interpreter 后仍可导出多轨可编辑 MIDI，认为限制源自产品层而非模型能力。核心诉求：仅在需要生成音频时套用 Sound 指令、区分编辑/序列化/作曲/渲染、支持导出 MIDI 与 MusicXML。议题已获 54 个赞。

---

## 2. 开源AI阵营集结华盛顿，备战立法之争

**原文标题**: Open-source AI backers are organizing for a Washington fight

**原文链接**: [https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)

一个由AI研究者、非营利组织与科技公司组成的松散联盟，正试图在华盛顿凝聚，为预计旷日持久的AI政治之争做准备：向新国会普及开源AI、反对其视为“乱立法”的法案并提出替代方案，以制衡Anthropic、OpenAI等资金雄厚的前沿实验室。因开源阵营最强盟友英伟达及其CEO黄仁勋深陷调查与国会质询，开源方视之为介入契机。FINNEY基金会（前身比特币政策研究所）执行主任康纳·布朗称已进入“组建联盟模式”，并开设Slack频道；其他成员包括Hugging Face的德拉格、DeFi教育基金、Open Intelligence基金会与Mozilla。行动有：DeFi基金1月中旬举办网络安全峰会邀请议员及幕僚、拟带研究者上国会山、争取言论自由团体。他们尤其反对TRACE法案（要求Hugging Face、GitHub核实向中国、伊朗、朝鲜等上传下载模型者身份），并希望化解英伟达收购Hugging Face的反垄断审查，德拉格反驳了沃伦的批评。白宫态度相对友好：万斯曾援引黄仁勋支持开源，人事管理局负责人称开源是对抗权力集中的“自由市场解药”。德拉格主张只监管具体用途而非技术本身。

---

## 3. 开放模型入门指南

**原文标题**: Getting Started with Open Models

**原文链接**: [https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)

本文是快速上手开放权重模型的实用指南。作者强调，智能体框架（harness）、模型与推理API服务器是可互换组件，均有优质开源替代品；入门只需决定选哪个框架和哪个模型。开放权重不等于能本地运行：前沿模型（如Kimi）需价值数十万至数百万美元的8卡B300集群。托管模型建议从OpenRouter起步（充10–20美元，限美国服务商，可选ZDR）；框架首选OpenCode，通用桌面助手推荐Goose。前沿场景用Kimi K3，日常用DeepSeek V4.1 Flash或GLM 5.3 Flash等“Flash”经济版，缓存命中可大幅省钱。作者称按API付费能锻炼token成本管理技能，并劝读者少看跑分、多比实际输出。本地模型不宜指望长程任务，但写SQL、tc命令、总结Git提交等日常需求已够用：Mac用LM Studio加MLX版Qwen4-35B-A3B，NVIDIA显卡用vLLM跑量化版Qwen3.8-27B。进阶可试llama.cpp、vLLM-mlx、TensorFold、Unsloth，均支持OpenAI兼容接口。

---

## 4. 支持 AMD RDNA3 显卡 Metal 驱动的 Arm 架构 Hackintosh

**原文标题**: An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs

**原文链接**: [https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)

摘要：作者（Jeff Geerling）在一台搭载安培 Altra Max 128 核 CPU、System76 Thelio Astra 主板的 ARM 服务器上原生启动了 macOS 27，并在树莓派 5 上同样运行 macOS，同时自制了 Metal 驱动。驱动方面，他与 Pectin、Project Malum 维护者协作，使 Xcode 与 iPhone 模拟器可用，并编写了原生 Arm 版 AMD 显卡 Metal 驱动 Windfall，理论上支持 Polaris 至 RDNA3 各代显卡，也支持树莓派的 VideoCore VII GPU。

性能上：树莓派 5 搭配 RX 580 在小模型（如 Llama 3.2 3B）token 生成上超过基础款 M4 Mac mini；Thelio Astra 搭配 RX 6700 XT 在 Metal 计算上胜过 M4 Pro。作者绕过了苹果硬编码的 64 核上限（需修改 XNU 内核），实现 126 核，FP64 算力达 1.6 TFLOPS，略高于 M3 Ultra 的 1.3 TFLOPS。Astra 拥有 128 条 PCIe 4.0 通道，PCIe x16 槽实测 252 Gbps，远超雷电 5 的带宽；树莓派受 PCIe 3.0 x1 限制较大。llama-bench 测试显示独立显卡的大显存显著提升 LLM 性能，但在提示处理上 M3 Ultra 仍领先。

不足：并非苹果官方支持，需关闭 SIP，Apple TV、信息、Apple Music 等不可用；受 ARM 核心性能与渲染 bug 影响，部分界面卡顿、显示异常（作者借助 Claude 调试修复）。作者还搭建了 JetKVM、GLiNet KVM、智能插座、调试探针等远程管理方案。适用场景包括低成本的 macOS CI 构建机，以及大规模 ARM 核心的实验平台。

---

## 5. 2025年12月起上游 anacron 中存在后门

**原文标题**: Backdoor in upstream anacron since Dec 2025

**原文链接**: [https://www.openwall.com/lists/oss-security/2026/12/24/12](https://www.openwall.com/lists/oss-security/2026/12/24/12)

摘要：Google 安全团队（Charlie Schaezlein 等）在审计 Debian 软件包时发现，anacron 2.3-46 至 2.3-53 版本被植入后门。该后门借 Debian 漏洞编号 #1120956 的“修复”提交引入，伪装成对 anacron 文件做完整性校验的功能。实际实现在 readtab.c 的 err_msgs 数组中，把一段 base64 编码的 SHA256 哈希藏在“无效哈希信息”错误提示里，并由新增的 parse_line 解码。程序会检查 /tmp/anacron-XXXXXXX 文件是否存在且恰好 4KB，若其内容哈希匹配内置值 d7f2db3b…4d01d，则把该文件内容当作“mailer 命令”，在 launch_job/run_job 中经 execl 以 root 权限执行，相当于可被利用的提权与任意代码执行入口。为掩盖痕迹，main.c 在 fake_jobs、explain_intentions 等日志输出时跳过该后门任务记录 sen_job_rec。作者用替换哈希为“id > /tmp/backdoor”的补丁本地验证成功，并以 Python 脚本暴力枚举临时文件名触发。相关信息已于 2026 年 12 月 23 日通报 Debian 安全团队；具体载荷内容仍未知，推测为可加载任意代码的下载器/引导程序。

---

## 6. Roc 是一种 sans-io 语言

**原文标题**: Roc is sans-io

**原文链接**: [https://arjunbajaj.com/roc-is-sans-io/](https://arjunbajaj.com/roc-is-sans-io/)

摘要：Roc 是 Richard Feldman 开发的函数式语言，刚发布 v0.1，编译快、语法友好、类型系统强，可输出原生二进制、共享/静态库与 Wasm，程序崩溃途径极少。它是纯语言：副作用函数必须以 ! 结尾，纯函数不能调用效果函数；标准库内没有任何 IO，所有效果都由“平台”（宿主）提供，宿主可用 Rust、Zig、Go、C/C++ 编写，只需实现内存管理与 crash/expect/dbg 处理函数。因此 Roc 没有环境 IO，天然契合 sans-io 模型：纯逻辑与状态机留在 Roc，IO 只在最顶层驱动，从而便于确定性模拟测试、单元测试与用模拟宿主替换真实宿主。文中以 Crossing 交通灯与行人过街状态机为例，timer 只返回期望效果，由 main 调用 Sleep、Stdin、Stdout 执行；同一模块可替换为 GPIO 平台用于微控制器。作者还为 RP2040/RP2350 添加了架构支持，并着手 picoroc（后续扩展为 microroc）项目，以推动更安全、简洁的嵌入式开发。

---

## 7. 中情局驻墨西哥城站：肯尼迪遇刺档案中最后的秘密

**原文标题**: The CIA Station in Mexico: The Last JFK Assassination Records Secrets

**原文链接**: [https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records](https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records)

摘要：本文以1968年10月2日特拉特洛尔科（Tlatelolco）大屠杀为核心，援引纪录片《El Grito》的剧照（资料来源：墨西哥国立自治大学电影资料馆/YouTube），揭露美国中央情报局在墨西哥的隐蔽行动。文章指出，在墨西哥政府军警对Student运动血腥镇压前后，中情局针对墨西哥学生团体开展了多项秘密干预与情报活动，显示美方深度介入当时席卷墨西哥城的学运局势。适逢大屠杀58周年之际，相关档案机构公开呼吁中央情报局依据《肯尼迪遇刺档案披露法案》的精神，解密全部与1968年学生杀戮事件相关的剩余档案，以便还原历史真相、回应受害者家属与公众长期以来的知情诉求。

---

## 8. 荷兰法院责令Meta暂停在荷兰销售智能眼镜

**原文标题**: Dutch court orders Meta to halt sales of smart glasses in the Netherlands

**原文链接**: [https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/)

无法访问该文章链接

---

## 9. Show HN：Say Sans——一眼看出英语单词怎么读

**原文标题**: Show HN: Say Sans – see how English sounds

**原文链接**: [https://adam.am/saysans/](https://adam.am/saysans/)

摘要：开发者推出一款名为 Say Sans 的英文字体，把拼写与读音的对应关系直接做进字形里：输入任意文字，字体便以固定的字形提示发音。表中每个字母组合始终对应同一读音，例如红色的 i 一律读 “sit” 中的短音，“night” 中的 i 则写成 “eye”；还有 aas（cat）、awas（saw）、eyeas（my）、ooas（moon）、uras（fur）等元音提示，以及 ch、sh、th、zh、gz、ksh、tsh、wuh、way、juh 等辅音与组合的专门字形（如 chin、shop、pleasure、vision、pizza、once、education、graduating）。它还能标注不发音字母、隐藏音与重音，并附示例句展示效果，如 “the knight and the scientist negotiate”。使用方式：下载 1MB 压缩包（含网页版 woff2），Mac 双击安装、Windows 右键安装，建议行距约 1.7，用 @font-face 引入。无需注册，输入内容不会离开本地。字体在 SIL 开源字体许可下，可用于个人与商业项目。

---

## 10. 意识的“困难问题”与任何东西都不相关

**原文标题**: The hard problem of consciousness doesn't correlate with anything

**原文链接**: [https://www.astralcodexten.com/p/the-hard-problem-of-consciousness](https://www.astralcodexten.com/p/the-hard-problem-of-consciousness)

摘要：作者长期猜想，人们对“意识的困难问题”（无生命的物质如何产生有体验的主体）之所以分歧巨大，可能源于心理差异：如有些人缺乏“心象”视觉（视觉缺失症）、有些人有解离或人格解体感、有些创伤后应激者内感受迟钝，或有禅修者称“超真实感”。他用ACX调查检验，结果几乎全为阴性：量表1（毫无意义）到5（真实且迷人）上，全体平均3.33，抑郁者3.35、PTSD者3.37、视觉缺失者3.36，差异均不显著；性别、政治倾向、智商、孤独症、情绪亦无影响。唯一相关的是普遍焦虑倾向：在最担忧AI恐怖主义 politically 议题的人中，意识量表得分更高（2.87 vs 3.47，p<0.001，通过多重比较校正），全球变暖与民主倒退的担忧也类似，作者认为这只是“习惯性轻视各类担忧”的反应偏差，效应仅解释数个百分点的方差。此外，越有灵性（宗教、自然神论或“无神但灵性”）的人越觉得困难，无神且非灵性者越觉得简单；认为大模型有意识者更倾向否定该问题；年轻人觉得更神秘。数据公开，供读者复核。

---

## 11. 几十年来，他疏通墨西哥城的下水道，却无人愿接手这份工作

**原文标题**: For decades, he unclogged Mexico City's sewers. No one wants to replace him

**原文链接**: [https://www.nytimes.com/2026/12/23/world/americas/mexico-city-sewer-drains-diver.html](https://www.nytimes.com/2026/12/23/world/americas/mexico-city-sewer-drains-diver.html)

无法访问该文章链接

---

## 12. 剪切文件是一个有缺陷的抽象

**原文标题**: Cutting files is a broken abstraction

**原文链接**: [https://whynothugo.nl/journal/2026/10/04/cutting-files-is-a-broken-abstraction/](https://whynothugo.nl/journal/2026/10/04/cutting-files-is-a-broken-abstraction/)

摘要：剪贴板的机制是：源程序宣告“我有内容可供粘贴”，目标程序来索取。在文本编辑器或图像编辑器里，“剪切”其实是立即“复制并删除”。但剪切文件时，文件管理器只是复制文件并在内部做标记：粘贴回同一管理器才会真正移动，粘贴到聊天软件等其他程序则仍是普通复制，原文件保留。若改为剪切即删除，风险很大——比如在聊天窗口按 Esc 取消发送后文件已消失；而且文本是复制时就删除，文件却是粘贴时才删除，语义不一致。结论是：文件剪切无法跨应用工作，也没有简单易懂的抽象方案。macOS 不允许剪切文件，只能复制，但粘贴分“拷贝到这里”和“移到这里”两种，其实很合理。作者还怀念 NextStep 的“架子”（shelf）隐喻：把文件拖到屏幕侧边的架子上暂存（类似剪贴板只存引用），再拖到目标位置，适合跨目录收集文件和触屏小屏设备，但需为键盘操作优化；若菜单像从前那样显示快捷键，就能发现 ⌘+⌥+V 的“移动粘贴”。

---

## 13. IBM大型机：它如何运行、为何长盛不衰（2023）

**原文标题**: The IBM mainframe: How it runs and why it survives (2023)

**原文链接**: [https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/)

全球约1万台大型机在用，覆盖三分之二的世界500强、50大银行中的45家，IBM几乎独占。其核心是冗余与高吞吐：内存、CPU、磁盘可热插拔，系统分为独立逻辑分区（LPAR），Telum芯片可对出错核心透明复位或迁移至备用核（“大脑移植”）；parallel sysplex可耦合最多32颗CPU并行，支持动态扩缩容与跨地域灾备。Telum CPU主频5.2GHz、三星7nm、源自POWER架构，每芯片8核、每核32MB L2，可组成256MB虚拟L3乃至8GB虚拟L4缓存，整机最多250核；片上AI加速器用于反欺诈，另有zEDC压缩、排序与AES全面加密等硬件加速。存储用Hitachi G1500阵列，容量6.7PB、吞吐48GBps。Z/OS为64位专有操作系统，兼容MVS，支持COBOL、C、Java及Linux等分区，通过RACF与加密保障安全；文件称数据集，路径最多8级限定符。

---

## 14. 我为孩子的桌上冰球游戏做了一个实时解说器

**原文标题**: I built a live commentator for my kids' table hockey game

**原文链接**: [https://simedw.com/2026/12/23/tinyrink-ice-hockey/](https://simedw.com/2026/12/23/tinyrink-ice-hockey/)

作者因脚伤无法滑雪、在家庭滑雪旅行中有大量空余时间，于是为孩子的桌上冰球游戏开发了 iPhone 应用 TinyRink，可实时追踪球与球员、自动解说并生成赛后集锦。他把手机用铁丝绑在低垂的台灯旁，事先在照片上画出所有球杆可移动的轨道，再用冰面广告图案经 ORB 特征匹配算出单应变换，得到固定俯视图，中间帧用光流跟踪；并按 12 个区域校正 RGB 以应对光照变化，结合头盔颜色与全局匹配同时识别 12 名球员。冰球检测先用卡尔曼滤波预测位置，再由仅 4761 个参数（19 kB）的小型 CNN 判断候选是否为真球，命中率从 49/67 升至 63/67，“瞬移”次数由 68 降到 1。因进球时球会消失，他依据消失前的行进方向并等待 0.4 秒来修正比分。解说完全不依赖网络，预先用 Gemini 3.8 Flash TTS 生成 197 条音频，用冷却与重复间隔规则控制话量，进球时打断旧语音。120 fps 录制便于生成慢动作集锦。他还用 3D 模型估计球员朝向，仅提升 1.1 度便放弃，并制作了各球员使用时长的热力图。

---

## 15. Shellvetica

**原文标题**: Shellvetica

**原文链接**: [https://eieio.games/shellvetica/](https://eieio.games/shellvetica/)

文章之前已经处理过

---

## 16. 用 rogue-unit 以 SIMD 速度验证 UTF-8 与 UTF-16

**原文标题**: Validating UTF-8 and UTF-16 at SIMD speed with rogue-unit

**原文链接**: [https://www.yagiz.co/validating-utf8-and-utf16-with-rogue-unit](https://www.yagiz.co/validating-utf8-and-utf16-with-rogue-unit)

摘要：JavaScript 字符串由 16 位码元构成，可能出现无法编码为 UTF-8 的孤立代理项（rogue code unit），ECMA-262 因此定义了 isWellFormed 与 toWellFormed。作者据此编写了纯 Rust、no_std 的 SIMD 库 rogue-unit，提供 UTF-8/UTF-16 验证、WHATWG 有损解码、isWellFormed/toWellFormed、流式零分配验证器、Cow::Borrowed 免拷贝返回及 Wasm 组件，并支持 NEON、AVX-512(+VBMI)、AVX2、SSE、RVV、LASX、Wasm SIMD128、core::simd 与 u64 SWAR 等十余种后端。

两大性能设计：一是 UTF-16 只加载一次数据，用 1 码元移位携带 is_high 掩码跨向量边界，以 mismatch = prev_high ^ is_low 定位孤立代理项；NEON 用 vuzp2q_u8 一次取出 16 个高位字节，替换时用 bic/orr 写入 0xFFFD 而非 vbsl。验证分「干净、成对、损坏」三级自适应循环。二是 UTF-8 按每块最大字节分五档：ASCII、1+2 字节、1+3 字节、1+4 字节与 Keiser–Lemire 通用路径，避免对纯西里尔文或中日文执行全套四字节规则；1+2 字节档仅 8 条 ALU 指令，用 min(v+0x40)>=2 的环绕加法排除过长的 0xC0/0xC1。错误定位放在 #[cold] 路径中。

---

## 17. NitroUI：用 React 与 TypeScript 构建原生 iOS 与 Android 应用

**原文标题**: NitroUI builds native iOS and Android apps with React and TypeScript

**原文链接**: [https://github.com/margelo/nitro-ui](https://github.com/margelo/nitro-ui)

摘要：NitroUI 是一套由 Margelo 开源（MIT 许可）的框架，可用 React 和 TypeScript 直接构建真正的原生 iOS 与 Android 应用。其核心特点是渲染真实的 UIKit 与 Android 视图，并在主线程同步执行；通过 Nitro 从 TypeScript 规范自动生成的类型化绑定，直接调用 Swift 与 Kotlin 代码；布局默认采用 Lynx Starlight，也可切换为 Yoga；核心包预编译为 Static Hermes 单元/FFI 以提升性能。文档给出了一段示例代码，从 'nitro-ui-renderer' 导入 Text、View 等组件，用 flex 布局输出文本界面。快速启动方式为依次执行 bunx create-nitro-ui@latest MyApp、cd MyApp、bun run start，随后按 i 运行 iOS、按 a 运行 Android。环境要求方面：iOS 需搭载 Apple Silicon 芯片的 Mac 与 Xcode 27；Android 可在 Mac、x86-64 Linux 或 x86-64 Windows 上构建，完整配置见安装指南。此外，项目为从 React Native 或 Expo 迁移的开发者提供了可供编码智能体使用的迁移技能。

---

## 18. 黄仁勋称英伟达将成为前沿AI模型公司

**原文标题**: Jensen Huang says Nvidia will now be a frontier AI model company

**原文链接**: [https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

摘要：黄仁勋在董事会复职后首次受访（No Priors播客）表示，英伟达要做前沿AI模型公司。公司已布局五条开放模型线：Nemotron（语言）、Cosmos（物理AI）、Groot（人形机器人）、Alpamayo（自动驾驶）、BioNeMo（生物），自称除语言外均处前沿。语言上靠联盟：Mistral、Perplexity、Cognition以Nemotron为基座做后训练；Mistral 12月17日发布Mistral 5 Nano与Flash开放权重，4220亿参数的Flash对标DeepSeek、GLM、Qwen。黄称不必做通用前沿，只需“接近前沿+后训练做强”，让沃尔玛、福特等企业自建模型；英伟达与SpaceXSI已加入前沿模型论坛，网络安全亦应靠海量免费开放模型对抗。治理上，公司将新设直接向董事会汇报的首席合规官，首次雇情报界人士组建芯片追踪团队，并称芯片将“以租代售”、保留全供应链所有权，以打造巨额经常性收入。他承认对妻子不忠的“严重过错”，称已100%回归；同期美国国会以331比0零票通过芯片出口管制法案，公司并设立“临时首席运营团队”以防不测。

---

## 19. 一种手术或能让假肢感觉像身体的自然延伸

**原文标题**: A surgery could help prosthetics feel like a natural extension of the body

**原文链接**: [https://www.statnews.com/2026/12/23/muscle-surgery-prosthetic-limb-embodiment-hugh-herr-mit-lab/](https://www.statnews.com/2026/12/23/muscle-surgery-prosthetic-limb-embodiment-hugh-herr-mit-lab/)

摘要：该文出自“实验室（In the Lab）”栏目。标题显示，研究者提出一种外科手术有望改善假肢使用者的体验，使假肢不再只是被动的体外装置，而是能像真正的肢体一样被感知，成为身体的“自然延伸”。此类思路一般涉及把残端神经与义肢的感觉反馈系统相连接，以重建触觉与本体感觉信号，从而提升控制精度与融入感（此处仅为方向性说明，原文未提供细节）。需要说明的是，所给材料几乎只有页面栏目标题、日期等导航信息，正文缺失，因此无法说明手术的具体名称、实验对象与阶段、受试效果、研究团队及发表时间等关键信息。同一页面另载一则相关消息：2026年12月23日，一项在小鼠中测试的新型疫苗或可预防胃癌。

---

## 20. 头文件颂

**原文标题**: An Ode to Header Files

**原文链接**: [https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html)

作者认为现代语言（如 Rust、Java）将声明与实现合并到单一文件、仅靠 pub/public 标记的做法是一种遗憾。他主张一种“现代化”头文件：不再使用 #include 文本包含，而应像 C++20 模块那样卫生、模块化；且只包含公开 API 声明与文档注释，不含任何实现细节。头文件的价值在于接口与实现的分离——它是模块的契约，可被 diff、追溯、评审和版本化，这是文档生成器所无法替代的。针对“重复维护、违反 DRY”的质疑，他设想由编译器自动生成 .api 与 .abi 头文件，用以监测 API/ABI 变化并驱动增量重编译。具体好处有二：一是“深模块”设计，头文件越小、源文件越大，模块越深，庞大头文件即是代码异味；二是软件版本管理，如 Protobuf 的例子中，只改 .cc 即可断定未破坏 API，而 Rust 虽有 cargo-semver-checks 等工具，却依赖人工配置，研究显示仍有 17.2% 的 crate 存在 semver 违规——这是工具的缺失，而非人的疏忽。

---

## 21. 新技术仅需少量血液，一小时内可诊断四种致命疾病

**原文标题**: New technology can diagnose four deadly diseases in an hour with little blood

**原文链接**: [https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/)

摘要：美国圣母大学 Hsueh-Chia Chang 教授团队研发出一种申请专利的诊断平台，只需少量血液即可在一小时内筛查并识别结直肠癌、胶质母细胞瘤、胰腺癌和阿尔茨海默病四种疾病。研究以87份来自健康人或患者的血浆样本进行盲测，对每种疾病存在与否的判断准确率达90%至99%。其原理是检测血液中携带疾病蛋白的外泌体：团队制成"免疫雅努斯粒子"，一半固定抗体，一半带荧光。检测时取10微升血样用盐水稀释，与粒子混合10至60分钟，抗体即锁定外泌体表面的疾病特异性蛋白，随后在显微镜下观察。粒子在荧光下如夜空中闪烁的繁星，团队自研程序借助布朗运动分析其闪烁频率，判断是否存在疾病标记物，可检出单个外泌体，而其他小分子不产生信号，因而兼具灵敏度与选择性。研究由美国国立卫生研究院资助，成果发表于《自然·生物医学工程》。与现有主流外泌体检测技术相比，该方法更准确、快速且成本低。Chang表示，若能更早筛查这些疾病，患者生存机会可能更大。

---

## 22. 保罗·狄拉克是如何发现那个著名方程的

**原文标题**: How Paul Dirac Discovered His Famous Equation

**原文链接**: [https://physicsespresso.substack.com/p/how-paul-dirac-discovered-his-famous](https://physicsespresso.substack.com/p/how-paul-dirac-discovered-his-famous)

1927年底，25岁的狄拉克在剑桥研究如何把量子力学与狭义相对论统一起来。当时已知的克莱因–戈登方程对时间是二阶的，概率密度无法恒为正，不适合做单电子波动方程。文中还澄清一个常见误解：狄拉克1925年在剑桥郊外散步时的灵感闪现，讲的是量子对易子与经典泊松括号的对应，而非相对论电子方程；狄拉克方程是在数周的持续数学探索后于1928年1月2日投稿、2月发表的。他坚持方程对时间和空间都必须是一阶的，于是对能量–动量关系"开平方"，假设哈密顿量对动量呈线性形式，并要求其中的系数彼此反对易。普通数满足交换律，无法做到，因此必须是矩阵。他借鉴泡利1927年为电子自旋引入的2×2矩阵，但需要四个互相反对易的矩阵，遂升级为4×4矩阵，得到狄拉克方程，其波函数是四分量旋量（bispinor）。这一结构自然给出电子自旋1/2和g=2的磁矩，狄拉克称之为"意外的收获"。方程同时保留了正能量与负能量两支解；他1930年提出"空穴理论"，1931年确认那个正电伙伴并非质子，而是与电子等质量的新粒子——正电子，1932年安德森在宇宙线云室实验中予以证实，人类由此发现反物质。狄拉克始终相信数学之美与自洽性能指引新规律，凭此获1933年诺贝尔物理学奖（与薛定谔分享）。

---

## 23. Show HN：我用 3D 重建了 5.3 公里柏林墙，并复原其 1984 年的涂鸦

**原文标题**: Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti

**原文链接**: [https://mackgrenfell.com/berlin-wall](https://mackgrenfell.com/berlin-wall)

摘要：一位开发者在 Hacker News 上展示了自制项目：他以三维方式重建了柏林墙西侧共 5.3 公里的墙体，精确还原其 1984 年 6 月时的原貌，包括当时墙面上涂鸦所在的位置，让参观者能在虚拟空间中看到那道隔离墙彼时的真实外观与标语、图案分布。项目以可交互的 3D 地图形式呈现，用户需在启用 JavaScript 的浏览器中查看；若无法加载地图，也可通过作者撰写的说明文章了解其数据采集与建模的具体方法。该项目把实物遗迹的测绘细节与街头文化记录结合起来，为研究柏林墙历史、保存已消失墙面图像的公众记忆提供了一种数字化的存档与展示方式。

---

## 24. Show HN：Wikimile——维基百科版《Pokémon Go》

**原文标题**: Show HN: Wikimile: Pokémon Go for Wikipedia

**原文链接**: [https://wikimile.com/](https://wikimile.com/)

摘要：Wikimile 是一款步行收集游戏，把维基百科中关于真实地点的条目做成可收集的卡片，玩家必须亲自徒步抵达该地才能开启。每走 2000 步累积 1 英里，开一张卡消耗 1 英里，传说卡需 10 英里；身处地点现场时每天还有免费开启次数。已收集的卡片会钉在你的城市地图上，集齐“寺庙、市场、车站、博物馆、公园”等系列可获得徽章，并可每周与好友比拼收集数量。全球已在 250 个国家和地区收集 64 万张卡，按稀有度分为普通 450,201、稀有 141,417、史诗 48,705、传说 3,397，地点越知名卡片越稀有。每张卡含照片、简介与维基链接，便于现场延伸阅读，主打发现指南书略过的小众去处。应用免费，iPhone 可在 App Store 下载；安卓因 Google Play 仍在审核，暂提供 APK 自装，并可留邮箱（用 Google 登录）在上线后获通知。

---

## 25. 爱因斯坦与哥德尔，左右颠倒了

**原文标题**: Einstein and Gödel, Reversed

**原文链接**: [https://mikecaulfield.substack.com/p/einstein-and-godel-reversed](https://mikecaulfield.substack.com/p/einstein-and-godel-reversed)

摘要：作者 Caulfield 以一张爱因斯坦与哥德尔在普林斯顿高等研究院会面的照片为例，说明细节核查的价值。反向搜图可确认照片真实（可在高等研究院官网档案中找到），但档案版本却是镜像反转的，研究院还专门留言提醒网友流传版本常被翻转。作者最初的第一轮 AI 核查采信了该档案，视为权威；但第二轮用 Claude Opus XHigh 核查历史照片时发现：对比 AIP Emilio Segrè 影像档案（同为 Richard Arens 拍摄、朝向相同）的副本，逐一检查"左右手"线索——哥德尔胸前的笔、爱因斯坦衬衫口袋的笔与手表，在流传版本中均在正常左侧，而研究院的印本全部反向。结论是研究院的印本才是被翻转的，即当天爱因斯坦确实在哥德尔右侧。作者认为小事易验证，正可观察系统运行与来源冲突的处理。文末附言回顾自己曾称大模型是"高级自动补全""抄袭机器"，后因其地理定位、视觉与检索实证能力而修正观点，呼吁曾传播错误论断者公开更新看法，而非挪动球门。

---

## 26. 太阳风暴预警系统如何为地球报警

**原文标题**: How A Solar Storm Early Warning System Will Alert Earth

**原文链接**: [https://spectrum.ieee.org/guarding-from-solar-storms](https://spectrum.ieee.org/guarding-from-solar-storms)

摘要：欧空局正研制30公斤级的“太阳层先锋”CubeSat——HENON，计划2027年3月随普朗托（Plato）系外行星探测任务乘阿里安6火箭搭车发射。它将是首个仅靠自身推进器飞离地月系统、抵达太阳“远距离逆行轨道”（该轨道由法国天文学家米歇尔·埃农1969年提出）的小型卫星，其微型氙气栅极离子推力器需一年多将其推入轨道。该轨道距地球1200万至2400万公里，每年约三个月位于日地之间，比L1点更接近太阳十分之远，可提前最多6小时采样日冕物质抛射（CME）。日冕物质抛射约需三天抵达地球，冲击磁层引发地磁风暴，可瘫痪电网、损坏卫星与输油管道、干扰GPS；危害程度还取决于等离子体磁场方向，而目前只有L1点的DSCOVR、SOLAR-1等卫星能实测，预警最多提前1小时，电网运营方需2至3小时。HENON携带磁强计、高能粒子通量望远镜与法拉第杯分析仪，自主判断并发送警报，但不用于官方预报。项目还将深空任务成本从约2.5亿欧元降至约2500万欧元，未来或组建星座实现全年预警。

---

## 27. 莎士比亚新发现的始末解析

**原文标题**: Anatomy of a Shakespeare Discovery

**原文链接**: [https://www.folger.edu/blogs/shakespeare-and-beyond/anatomy-of-a-shakespeare-discovery/](https://www.folger.edu/blogs/shakespeare-and-beyond/anatomy-of-a-shakespeare-discovery/)

1593年，莎士比亚因欠债与理查德·伯比奇等人一同被起诉，这一记录由加州大学圣克鲁兹分校历史教授Benjamin Breen借助新上线的机器转录库Glyph Machina发现。该库免费开放，由Elise Wang等学者基于人工拉丁文法律手稿转录训练模型，可检索英国国家档案馆AALT项目近1100万页、跨越700年的法庭卷宗图像。其转录错误多、置信度低（莎士比亚被识别为Thakespere、Scakespere、Sakespere等），但足以在难以穿透的海量档案中缩小范围。作者Heather Wolfe以模糊检索“*akespeare”复现结果，并经档案专家Daniel Gosling、Alan Nelson、Lucy Munro、Jonathan Powell等独立核实与人工转写。此案早于已知莎翁与伯比奇关联记录一年多，牵涉沙阿、克罗斯等六名戏剧界人物，反映瘟疫停演期间的财务窘境，为理解1594年宫内大臣剧团成立前莎士比亚的处境提供新线索，相关文献已收入Folger的“莎士比亚文献”网站。机器转录正使早期现代档案更民主地开放。

---

## 28. 一项莎士比亚新发现的来龙去脉

**原文标题**: Anatomy of a Shakespeare Discovery

**原文链接**: [https://www.folger.edu/blogs/shakespeare-and-beyond/anatomy-of-a-shakespeare-discovery/](https://www.folger.edu/blogs/shakespeare-and-beyond/anatomy-of-a-shakespeare-discovery/)

1593年，莎士比亚与同剧伙伴理查德·伯比奇等六人被共同起诉，各索债40英镑，出自伦敦国家档案馆的普通诉讼法庭卷宗（CP 40/1520）。这一线索由历史学家本杰明·布林发现：他借助免费开源的机器转录库Glyph Machina，对英国“英美法律传统”（AALT）项目中近1100万幅英格兰法庭 parchment 卷宗影像进行模糊检索，在莎士比亚名字被误拼为“Thakespere”“Scakespere”等多种低置信度读法中锁定线索。随后经国家档案馆专家丹尼尔·戈斯林、阿兰·纳尔逊（据Shakespeare Documented）、露西·芒罗与乔纳森·鲍威尔等独立核验，加州大学圣克鲁兹分校布林还自行改进判读，确认卷宗明载“William Shakespere, 伦敦, 约曼”。《伦敦时报》于12月16日报道。此发现意义重大：它是莎士比亚与伯比奇关联的最早记录，早于已知记载一年多，并牵涉谢伊、克罗斯、帕泰森等五人，指向1594年宫廷大臣剧团成立前的经历；当时瘟疫致剧场关闭，还债极为艰难。作者希瑟·沃尔夫（福格尔图书馆手稿部主任）指出，机器学习正让早期现代档案大众化，“档案发现”已非少数人专利，新记录须与既有史料整合才有意义；相关条目已加入莎士比亚文献数据库。

---

## 29. 亚马逊强迫孕期员工提举、搬运、用力，涉嫌违法

**原文标题**: Amazon Makes Its Pregnant Workers Hoist, Haul, and Strain in Violation

**原文链接**: [https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/](https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/)

无法访问该文章链接

（说明：我无法联网打开该网址，因此无法核实并概括文章内容。若你能把文章正文粘贴过来，我可以据此写出中文摘要；仅从标题看，该文似为报道一桩针对亚马逊的诉讼，指控其未按《孕期工作歧视法》等要求为怀孕员工调整工作，仍让其从事提举、搬运、用力等重体力作业。）

---

## 30. 朗兰兹实验室

**原文标题**: The Langlands Lab

**原文链接**: [https://xenaproject.wordpress.com/2026/12/22/the-langlands-lab/](https://xenaproject.wordpress.com/2026/12/22/the-langlands-lab/)

摘要：英国帝国理工学院凯文·巴扎德（Kevin Buzzard）发布博文宣布，自2027年10月起他将招收五名四年制博士生和三名四年制博士后，组建一个“实验室”式的科研团队，研究方向为朗兰兹纲领。应聘者需对该领域感兴趣、乐于教学与传播数学、对合理使用AI持开放态度，并愿意尝试大规模合作。博文强调，纯数学的博士培养体制已亟需改革，而到2031年没人知道数学前沿乃至AI能否让人看清前沿；既然如今借助AI“证明新定理”已变得容易，培养方式必须改变，但培养目标（成为领域专家、能攻克抽象问题、清晰表达、深度思考、坚韧不拔）不能变。实验室将聚焦于人的培养：研读并推广最新成果、互相教学、编写高质量Lean代码、探索超越传统PDF的数学传播方式、抢救记录匮乏且专家凋零的领域、用AI深化而非取代自身学习，成果免费向数学界开放，并定期考核。博士后还须承担授课与指引AI工具方向之责。作者坦言过程将极为紧张，鼓励愿意付出努力者申请。评论区就工作强度、AI对环境的可持续性以及部分数学家拒绝使用AI等议题展开了争论。

---

