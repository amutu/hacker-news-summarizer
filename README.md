# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-25.md)

*最后自动更新时间: 2026-12-25 06:42:22*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 2 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 3 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 4 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 5 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 6 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 7 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 8 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 9 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 10 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 11 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 12 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 13 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 14 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 15 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 16 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 17 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 18 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 19 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 20 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 21 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 22 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 23 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 24 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 25 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 26 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 27 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 28 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 29 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 30 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 31 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 32 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 33 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 34 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 35 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 36 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 37 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 38 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 39 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 40 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 41 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 42 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 43 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 44 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 45 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 46 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 47 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 48 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 49 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 50 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 51 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 52 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 53 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 54 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 55 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 56 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 57 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 58 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 59 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 60 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 61 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 62 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 63 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 64 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 65 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 66 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 67 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 68 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 69 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 70 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 71 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 72 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 73 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 74 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 75 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 76 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 77 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 78 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 79 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 80 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 81 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 82 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 83 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 84 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 85 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 86 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 87 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 88 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 89 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 90 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 91 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 92 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 93 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 94 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 95 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 96 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 97 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 98 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 99 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 100 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 101 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 102 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 103 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 104 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 105 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 106 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 107 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 108 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 109 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 110 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 111 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 112 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 113 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 114 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 115 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 116 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 117 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 118 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 119 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 120 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 121 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 122 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 123 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 124 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 125 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 126 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 127 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 128 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 129 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 130 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 131 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 132 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 133 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 134 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 135 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 136 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 137 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 138 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 139 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 140 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 141 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 142 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 143 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 144 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 145 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 146 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 147 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 148 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 149 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 150 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 151 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 152 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 153 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 154 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 155 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 156 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 157 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 158 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 159 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 160 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 161 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 162 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 163 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 164 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 165 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 166 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 167 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 168 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 169 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 170 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 171 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 172 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 173 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 174 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 175 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 176 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 177 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 178 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 179 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 180 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 181 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 182 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 183 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 184 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 185 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 186 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 187 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 188 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 189 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 190 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 191 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 192 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 193 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 194 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 195 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 196 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 197 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 198 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 199 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 200 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 201 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 202 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 203 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 204 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 205 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 206 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 207 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 208 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 209 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 210 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 211 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 212 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 213 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 214 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 215 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 216 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 217 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 218 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 219 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 220 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 221 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 222 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 223 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 224 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 225 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 226 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 227 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 228 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 229 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 230 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 231 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 232 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 233 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 234 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 235 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 236 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 237 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 238 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 239 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 240 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 241 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 242 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 243 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 244 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 245 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 246 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 247 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 248 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 249 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 250 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 251 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 252 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 253 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 254 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 255 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 256 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 257 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 258 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 259 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 260 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 261 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 262 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 263 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 264 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 265 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 266 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 267 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 268 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 269 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 270 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 271 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 272 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 273 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 274 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 275 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 276 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 277 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 278 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 279 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 280 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 281 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 282 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 283 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 284 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 285 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 286 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 287 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 288 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 289 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 290 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 291 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 292 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 293 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 294 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 295 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 296 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 297 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 298 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 299 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 300 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 301 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 302 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 303 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 304 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 305 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 306 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 307 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 308 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 309 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 310 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 311 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 312 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 313 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 314 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 315 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 316 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 317 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 318 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 319 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 320 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 321 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 322 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 323 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 324 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 325 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 326 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 327 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 328 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 329 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 330 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 331 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 332 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 333 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 334 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 335 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 336 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 337 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 338 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 339 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 340 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 341 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 342 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 343 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 344 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 345 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 346 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 347 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 348 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 349 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 350 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 351 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 352 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 353 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 354 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 355 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 356 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 357 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 358 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 359 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 360 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 361 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 362 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 363 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 364 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 365 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 366 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 367 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 368 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 369 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 370 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 371 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 372 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 373 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 374 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 375 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 376 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 377 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 378 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 379 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 380 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 381 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 382 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 383 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 384 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 385 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 386 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 387 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 388 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 389 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 390 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 391 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 392 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 393 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 394 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 395 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 396 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 397 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 398 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 399 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 400 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 401 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 402 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 403 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 404 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 405 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 406 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 407 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 408 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 409 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 410 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 411 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 412 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 413 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 414 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 415 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 416 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 417 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 418 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 419 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 420 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 421 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 422 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 423 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 424 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 425 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 426 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 427 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 428 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 429 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 430 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 431 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 432 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 433 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 434 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 435 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 436 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 437 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 438 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 439 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 440 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 441 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 442 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 443 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 444 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 445 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 446 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 447 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 448 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 449 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 450 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 451 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 452 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 453 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 454 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 455 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 456 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 457 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 458 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 459 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 460 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 461 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 462 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 463 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 464 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 465 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 466 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 467 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 468 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 469 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 470 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 471 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 472 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 473 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 474 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 475 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 476 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 477 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 478 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 479 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 480 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 481 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 482 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 483 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 484 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 485 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 486 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 487 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 488 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 489 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 490 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 491 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 492 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 493 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 494 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 495 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 496 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 497 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 498 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 499 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 500 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 501 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 502 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 503 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 504 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 505 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 506 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 507 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 508 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 509 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 510 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 511 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 512 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 513 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 514 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 515 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 516 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 517 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 518 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 519 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 520 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 521 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 522 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 523 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 524 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 525 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 526 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 527 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 528 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 529 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 530 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 531 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 532 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 533 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 534 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 535 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 536 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 537 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 538 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 539 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 540 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 541 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 542 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 543 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 544 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 545 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 546 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 547 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 548 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 549 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 550 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 551 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 552 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 553 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 554 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 555 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 556 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 557 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 558 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 559 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 560 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 561 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 562 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 563 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 564 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 565 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 566 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 567 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 568 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 569 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 570 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 571 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 572 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 573 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 574 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 575 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 576 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 577 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 578 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 579 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 580 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 581 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 582 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 583 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 584 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 585 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 586 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 587 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 588 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 589 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 590 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 591 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 592 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 593 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 594 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 595 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 596 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 597 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 598 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 599 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 600 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 601 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 602 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 603 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 604 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 605 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 606 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 607 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 608 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 609 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 610 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 611 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 612 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 613 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 614 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 615 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 616 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 617 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 618 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 619 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 620 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 621 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 622 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 623 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 624 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 625 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 626 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 627 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 628 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 629 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 630 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 631 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 632 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 633 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 634 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 635 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 636 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 637 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 638 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 639 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 640 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 641 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
