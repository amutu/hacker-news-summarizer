# Hacker News 热门文章摘要 (2026-12-16)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 因苹果未作回应，研究人员公开 iOS 零日漏洞

**原文标题**: Researcher releases iOS zero-day after no response from Apple

**原文链接**: [https://github.com/lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)

摘要：研究者发布名为 Hotd0g 的 iOS 越狱沙箱漏洞，影响 iOS 15.0 至 27.3（RC）。漏洞核心在 siriactionsd 暴露的 XPC 接口 VCVoiceShortcutManagerXPCInterface：其 resolveBookmarkData:completion: 方法直接解析调用者传入的书签数据并返回 FPSandboxingURLWrapper，却遗漏了其他方法都会执行的 allowFileBookmarksAccess 权限校验；同时它只验证书签中的 HMAC blob，而不校验 provider 与 item，因此可保留合法 blob、任意替换提供者和路径项。攻击者将 provider 换为 PhotosFileProvider，利用其目录穿越缺陷（item 设为 ../../../../Data/Application），即可读写其他应用容器；配合 LocalStorage 以 inode 号解析文件，可访问 /private/var/mobile/Library。最终获得 /private/var/mobile 下 Containers、Media、Library 等目录的读写能力。作者称于 2026 年 7 月 24 日上报苹果，五个月无进展、修复时间估计被撤除，且漏洞已至少外泄给两人，故放弃等待赏金而以零日公开，并批评苹果的奖励与署名机制。

---

## 2. CVS 强制使用的处方药 App 以用户健康信息训练 AI 并投放广告

**原文标题**: CVS's Mandatory Prescription App Trains AI/sells ads based on your health info

**原文链接**: [https://www.health100.com/phr_privacy_policy](https://www.health100.com/phr_privacy_policy)

摘要：文章聚焦美国连锁药妆巨头 CVS 的处方药服务：患者若要在线管理处方、查看药量、续方或领取优惠，往往被要求下载并使用其官方 App，实际上构成了“强制使用”。问题在于，这类应用在收集处方记录、用药历史、门店消费与健康偏好等敏感个人信息的同时，还会将数据用于训练人工智能模型，并据此向用户推送定向广告与营销内容。作者质疑的是两点：一是用户在“同意隐私条款”时并未真正拥有选择权，因为服务已被设为唯一入口；二是健康数据一旦进入广告与算法训练流程，其用途便可能远超最初声明的范围，带来隐私泄露、数据被二次共享以及算法偏倚等风险。文中也指出，多数用户并未细读冗长的隐私政策，难以知晓数据流向。文章呼吁企业在推出医疗相关数字服务时提供更明确的告知、可撤回的授权选项与非 App 的替代渠道，并对健康数据的商业化使用加以限制，同时建议监管机构关注零售医疗平台在数据治理上的合规性。

---

## 3. OpenPilot 1.0

**原文标题**: OpenPilot 1.0

**原文链接**: [https://blog.comma.ai/openpilot1.0/](https://blog.comma.ai/openpilot1.0/)

摘要：openpilot 1.0 的驾驶能力来自“看人开车”：训练中只问一个问题——“看这段视频，人类会如何转向和加速？”没有人工编写红灯停车、车道居中、弯道减速等规则，全靠 1000 万分钟真实人类驾驶数据自行习得。在驾驶员保持专注的前提下，系统可连续行驶数小时不脱离；其基于视觉的驾驶员监测可在需要时提醒注意力，1.0 新增“始终开启”的睡眠检测，即使未启用 openpilot 也在工作，相当于“针对犯困的前碰撞预警”。硬件层面，它无需更换车辆，已支持丰田、现代、福特、Rivian 等 26 个品牌的 335 款车型，如同 CarPlay 升级导航与音乐一样升级原车巡航控制，搭配 comma four 约 5 分钟即可装好。openpilot 自始坚持开放，研究、数据集与代码全部公开，可自由使用、修改和量产；它是首个落地到真实用户的端到端驾驶策略（2021 年转向、2022 年加速度测试版，如今二者在 1.0 中兼备），在 NVIDIA 的驾驶基准测试上，性能领先 NVIDIA Alpamayo、Qwen-Drive 等开源驾驶模型。

---

## 4. fibmalloc：新一代最快的通用内存分配器

**原文标题**: Fibmalloc, the new fastest general-purpose memory allocator

**原文链接**: [https://github.com/rfgplk/fibmalloc](https://github.com/rfgplk/fibmalloc)

fibmalloc 是面向游戏引擎、服务器与计算线程的头文件式 C++23 内存分配器，基于 micron 库，兼容 abcmalloc 的 abc C++ 接口、弱 C 符号与 __boot_abcmalloc 启动钩子。小对象按每工作线程的固定步长尺寸类别运行与空闲缓存分配（25 类，各缓存 48 槽），页级大块用斐波那契伙伴分配器，超大请求走独立按需分页映射。每线程拥有独立竞技场，跨线程释放经 64 项 owner inbox 与位图溢出；窗口写预触发，可按字节预算或类别需求预置容量。提供守卫页、带外元数据、launder/retire/freeze 等时间性分配与窗口保护，并输出只读 ELF 堆检查描述符；支持 amd64、i386、ARMv7、AArch64 的 freestanding 构建。安装用 scripts/standalone.py（依赖 micron 1.10.2），可仅装头文件；也可用 LD_PRELOAD 替换 libc，但不提供 malloc_usable_size。

---

## 5. LLM 时代的 Go 代码贡献

**原文标题**: Go Contributions in the LLM Era

**原文链接**: [https://go.dev/blog/llm-era](https://go.dev/blog/llm-era)

Go 团队 2026 年 12 月指出，LLM 与智能体已具备专家级编码能力，但也让开源维护者负担剧增：近三个月 Go 的 CL 数量同比翻倍且仍在加速，"随意型"贡献增至三倍，成功合入率却腰斩至 30%。贡献门槛降低后，价值从"做什么"转向"为什么值得做"，判断力更为关键。文章强调，Go 是银行、医疗、工控等高风险领域的基础软件，必须坚持人类评审，以维护简洁性、可读性与长期可维护性，并保留工程经验积累与代码示范价值；把未经评审的机器输出转嫁给维护者，破坏了开源赖以运转的相互尊重与社会契约。新政策要求：提交前须自我评审并真正理解全部内容、符合 Go 的代码与文档风格、能逐行解释改动、不得将 AI 列为共同作者（仅人类可承担问责并签署 CLA）、须说明 bug 的实际影响与重要性、CL 描述顶部应有手写的简要概述。未达标者维护者可直接关闭不予评审，屡次违规者可能被禁止贡献。Go 团队还在探索 AGENTS.md、新贡献者自证声明等机制，并称将随技术发展适时修订该政策。

---

## 6. Anthropic 和 OpenAI 的 SDK 让我的 Go 二进制文件膨胀了 75 MB

**原文标题**: The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB

**原文链接**: [https://jo3-l.dev/posts/chonky-sdk/](https://jo3-l.dev/posts/chonky-sdk/)

作者的小型 Go 项目引入 Anthropic 与 OpenAI SDK 后，编译出的二进制膨胀到 100 MB 以上，其中 75 MB 来自这两个 SDK。他吐槽 Anthropic SDK 构建需 2 GB 内存、仓库根目录文件多到难以浏览，认为这些资源雄厚的大厂理应做得更好。原因有两方面：一是 Go 链接器的长期限制——项目中只要任何地方出现反射式 MethodByName 调用，链接器就会保守地全局禁用导出方法的死代码消除；作者并未直接使用 reflect，但 html/template 模板库大量依赖反射，导致约 500 个 OpenAI/Anthropic 服务方法被链接进来（实际只调用一个）。移除 html/template 后，Anthropic 由 25 MB 降至 8 MB，OpenAI 由 51 MB 降至 25 MB。二是 SDK 自身的设计选择：带判别标签的联合类型通过 func init 调用 apijson.RegisterUnion 在运行时注册判别符与变体，使从未被使用的类型也始终被引用。作者认为 SDK 方有义务绕开这些已知名题，并指出 AI 本可用于提升代码质量而非单纯堆代码。他后来在 HN 发帖后改为直接发 HTTP 请求，构建恢复正常，但仍坚持认为两家厂商应让 SDK 瘦身。

---

## 7. Pwned Rewind（数据泄露年度回顾）

**原文标题**: Pwned Rewind

**原文链接**: [https://rewind.haveibeenpwned.com/](https://rewind.haveibeenpwned.com/)

无法访问该文章链接

---

## 8. ZRuby：用 Zig 编写的 Ruby 实现

**原文标题**: ZRuby: A Ruby Implementation in Zig

**原文链接**: [https://github.com/tenderlove/zruby](https://github.com/tenderlove/zruby)

摘要：ZRuby 是一个以 Zig 语言编写的 Ruby 实现，目标对标 Ruby master（4.1），基于 Prism 解析器与 MMTk 垃圾回收器，内部结构与 CRuby 相似，虚拟机采用寄存器与寄存器传输语言。其编译器为优化编译器，将 Prism AST 转为带类型格的 SSA HIR，经常量折叠、Wimmer 线性扫描寄存器分配后降级为 LIR 与固定宽度 64 位字节码。作者最初为演练编译技术（用于 ZJIT）而写，现追求“以语言特性换速度与实现简易度”，不追求 100% 兼容，但对常见代码与惯用法高度兼容。当前已支持两套移动 GC、带非阻塞 IO 的绿线程、Ractors、强制 RBS 类型注解、实验性 C 扩展、内置格式化器与采样性能分析器，btest 仅剩 7 项已知失败，ruby/spec 约 2970/3790 文件通过。路线图分四阶段：提升大型应用兼容性、完善优化编译器、大编译单元与 AOT 及推测式 JIT、生态与运行时完善。主要不兼容点包括禁止别名调用 eval/binding、仅支持二进制与 UTF-8 字符串、字符串与 Time 默认冻结、移除 ruby2_keywords 与 trace 系列、强制 RBS 注解、核心方法不可重定义、zlib 输出字节不同。

---

## 9. 英格兰历史古迹保护署“消失”的档案

**原文标题**: Historic England's Vanishing Archive

**原文链接**: [https://www.sarsen.org/2026/09/historic-englands-photos-didnt-vanish.html](https://www.sarsen.org/2026/09/historic-englands-photos-didnt-vanish.html)

摘要：2026年9月初，因第三方图床服务商SmartFrame Technologies破产清算（8月26日任命管理人，资产约230万英镑、负债170万英镑），英格兰历史古迹保护署（Historic England）的档案图片全部无法显示，包括档案记录图、航拍照片浏览器、以及英国国家历史名录中的“英格兰图片”照片。该服务仅提供防下载的数字版权保护，并未存储底片。官方预计10月2日前恢复400×400缩略图，长期方案需数月，名录照片暂不替换。作者指出，保护署为此累计支付逾10万英镑许可费（2020/21至2023/24净额65,830英镑，覆盖逾百万张图片），却把纳税人已出资的图片锁住，与伦敦美术馆图像授权亏损的教训如出一辙。此外，9月16日新版Heritage Gateway上线却未对旧有永久链接作跳转，导致志愿者网站及该署自有的航拍考古地图浏览器中数千条链接失效，违背其自身HIAS原则。作者呼吁公开无版权图片、只收文件费而非浏览费，并强调改URL必须做跳转。（9月29日更新：链接问题似已修复。）

---

## 10. 康奈尔研发、能“看见原子”的探测器正式 commercially 上市—— EMPAD-G2 电子探测器面市

**原文标题**: Cornell-born detector that sees atoms now on the market

**原文链接**: [https://news.cornell.edu/stories/2026/11/cornell-born-detector-sees-atoms-now-market](https://news.cornell.edu/stories/2026/11/cornell-born-detector-sees-atoms-now-market)

摘要：康奈尔大学研发的第二代电子显微镜像素阵列探测器 EMPAD-G2 已由 Thermo Fisher Scientific 商业化上市，9月初在英国利物浦国际显微大会首发即获订单。该探测器如同电子的高速相机，每秒记录1万帧图像，对30至300千伏电子束实现单电子灵敏度，可同时捕捉强弱信号而无光晕效应。相较第一代，速度提升至多20倍，可承受的电子流从每秒1000万提高到60亿。研发者为 David Muller 与 Sol Gruner，最初 EMPAD 是为X射线设计，2016年发现可用于电子显微镜，2017年一代版授权给 FEI（后被 Thermo Fisher 收购）。其高速与高精度支撑4D-STEM与电子叠层成像技术，实现电子束扫描下原子级结构重建。应用涵盖半导体（检测仅10个原子宽的三维晶体管结构是否平整至原子级）、材料失效与器件寿命中原子迁移研究，以及细胞成像——被称为“细胞的MRI”，曾对厚达800纳米的完整细菌细胞成像。探测器售价数十万美元，配套电镜为200万至2000万美元。团队正研发下一代更快、像素更少的版本，目标是发现材料中“缺失的原子”。

---

## 11. 我在高斯素数中发现了一只“大鸟”

**原文标题**: I found a bird in Gaussian primes

**原文链接**: [https://garyrobinson.net/2026/12/09/gaussian-primes-and-the-moat-problem/](https://garyrobinson.net/2026/12/09/gaussian-primes-and-the-moat-problem/)

摘要：受OpenAI近期关于高斯素数“护城河问题”结论的启发——在高斯素数格点上行走且不重复访问，步长终将任意大——作者声称找到了最长已知的相关实例。在“非平凡”的最短步长（√2的“棋盘移动”）下，他以16,658,629,816,256,936,467为中心找到含27个高斯素数的簇，其中有一条贯穿25个素数、共24次√2步且从不重访的路径。该形状是1976年论文《高斯素数的局部分布》所述“大鸟”图案的一部分（可戏称为“中鸟”）；《高斯动物园》一文给出52种理论上可能的形状，据此推断最长的棋盘步行走可达40步、经41个点，但现实中是否存在尚属未知。作者让AI编写搜索程序，代码在M4 MacBook Pro上数分钟即出结果，并经另一程序独立验证，代码已发布于GitHub，他仍在运行以寻找更长的序列。作者回忆48年前的大学数学毕业课题正是相关研究，当年在IBM共享计算机上用APL语言补全了前人未找到的某些形状实例；已发表成果中最大的棋盘步簇仅含16个素数。

---

## 12. Lyria 4：从音乐生成迈向协同创作

**原文标题**: Lyria 4: Evolving music generation into co-production

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

摘要：谷歌DeepMind于2026年12月15日发布最新音乐模型Lyria 4，定位为“录音室里的协作伙伴”。它先理解音乐再生成：可解析音频的时间戳分段、乐器、转场、节奏（BPM）、风格与歌词，并在生成前规划出从主歌、副歌、桥段到结尾的完整结构，支持45秒至5分钟的作品。用户可上传自有录音作为起点，如单轨鼓点、吉他循环、哼唱旋律或5至20秒风格片段，由其扩展为完整编曲。编辑能力成为模型原生功能：支持按时间段“内部修补”重写某段歌词或器乐段落，通过提示词控制进行音色分轨（stem）的抽取、替换与再编排，制作保留人声的翻唱版本，或将整首曲子转换为新曲风（如海岛流行转为R&B）。 lyrics支持英、西、法、意、葡、日等多语翻译并保留音色与律动，输出为48kHz音频。该模型已在Google Flow Music、Gemini API、AI Studio及Gemini应用（AI Ultra订阅者预览）推出，并将在YouTube Dream Track中使用。所有产出均嵌入SynthID水印，训练素材合法合规，艺术家姓名仅作宽泛启发，同时坦承密集混音微调、复杂拍号转换等仍存在局限。

---

## 13. 为什么开发者不应拼接翻译好的字符串

**原文标题**: Why Devs Shouldn't Concatenate Translated Strings

**原文链接**: [https://ivylocalization.com/articles/why-devs-shouldnt-concatenate-translated-strings](https://ivylocalization.com/articles/why-devs-shouldnt-concatenate-translated-strings)

摘要：文章指出，主语、谓语、宾语、状语、修饰语等成分在不同语言中的排列顺序各不相同，甚至同一语言的同一含义也可有多种表达方式。很多代码把句子拆成片段再拼接，例如把"继续操作即表示您同意我们的"与"隐私政策"分成两个语言键，在模板中用代码串起来。这种做法虽然出于工程考虑（键可复用、链接地址可灵活替换），却强制所有内容沿用英语结构，译者面对残缺片段无法准确翻译。正确做法是：凡呈现给用户的完整句子，就作为一个完整句子翻译，把变量以占位符（如 Laravel 的 :url）嵌入句中，并对变量做转义输出。这样既保留链接灵活性，又让译者能按目标语言的语序自由重组成分，从而真正实现跨语言的准确本地化。

---

## 14. 拳击手们迅速跳跃（开源AI写作检测）

**原文标题**: The Five Boxing Wizards Jump Quickly (open source AI writing detection)

**原文链接**: [https://www.argmin.net/p/the-five-boxing-wizards-jump-quickly](https://www.argmin.net/p/the-five-boxing-wizards-jump-quickly)

作者Ben Recht指出，人们既厌恶又喜爱AI写作，使AI文本检测争议不休。他拆解商业检测器Pangram的原理：先收集2022年11月前的人类文本，再据其元数据编写提示生成对应AI文本，最后训练二分类器。他花约36.71美元调用Together AI的开源权重模型，用75万份文档构建约7万个样本，微调1.5亿参数的BERT，推出开源检测器Wizard Boxer。在2026年闭源模型上误报率0.110%、召回率96%–99%；若把阈值调至0.01%误报率，召回降至92%–96%。附带的词袋逻辑回归模型仅39MB，CPU上秒级运行，误报0.324%、召回89%–96%。他公开代码与数据，一是方便他人检视批评、讨论公平性问题（如是否不公平地针对全球南方写作者），二是借此探讨检测为何争议不断，三是质疑高校向Pangram支付每月65美元的高价合同。他欢迎他人改进、补充非英文文本和闭源模型样本，并称无需5000万美元的风投资金。

---

## 15. 关于Blacklight调查结果的声明

**原文标题**: Statement on Blacklight Findings

**原文链接**: [https://www.ipd.uw.edu/2026/12/statement-on-this-weeks-blacklight-findings/](https://www.ipd.uw.edu/2026/12/statement-on-this-weeks-blacklight-findings/)

摘要：2026年12月12日，David Baker发表声明，对某篇论文中电子显微镜粒径分布与共聚焦成像荧光强度数据出现的异常表示高度关切，称正在彻底调查，将在评估完成后提交详细报告说明错误成因，并就数据质量问题向读者和期刊致歉，同时感谢Blacklight指出这些问题。12月14日的更新称，仍在追查NumPy生成的数值如何被引入论文的过程；同时针对图2D的数据作出更新：研究团队从67张电子显微图中对各纳米颗粒设计的粒径分布进行了人工重新测量，标注后的显微图已公开供独立复核与再分析。图1展示了用ImageJ从nsEM显微图人工测量的颗粒直径分布，以字母值箱线图形式按锥角（8°至40°）绘制，中线为中位数，向外各级箱体分别代表中间50%、75%、87.5%和93.75%的数据，40、20、13、10、8°目标锥角对应的样本量分别为857、223、439、428和422，离群值以菱形标出。完整报告及荧光强度数据的独立调查仍在进行中。

---

## 16. Sprites 2 简介

**原文标题**: Sprites 2

**原文链接**: [https://docs.fly.io/sprites/sprites-2/overview](https://docs.fly.io/sprites/sprites-2/overview)

Sprites 2 是基于新基础设施重构的版本，Sprite 仍是空闲时休眠、有任务即唤醒的持久化 Linux 环境。新增能力：各服务独立公网/私有 URL、需逐项授权的内网互通、从检查点分叉（仅复制磁盘，不含内存与进程）、自定义容器镜像（含运行 systemd 的 NixOS）、持久与临时磁盘、常驻 Sprite、定时自动化、SSH 控制平面、scoped 令牌与严格出站策略。与 Sprites 1 的差异：API 不同，须携带 Sprites-Api-Version: 2026-12-01 头，fs/read、fs/list、services/signal 不可用；无 /proxy 端点，应改用服务 URL 或 ssh -L；SDK 通用但部分方法失效；内存计费方式不同；仅一块根磁盘；仅限弗吉尼亚（iad）区域；无自动迁移工具。开通：暂未纳入 SOC 2 与 EU 数据处理条款；新组织默认使用 Sprites 2，老组织需管理员在设置中开启，或另建独立组织；新令牌前缀改为 fm2_。限额：默认 8 vCPU/8GB/100GB，最高 16 vCPU/32GB，根盘 1TB，超限返回 429。计费按秒，CPU、内存与热存储仅在唤醒时计费，冷存储长期计费，出站免费；可运行 ssh my-org@sprites.dev pricing 查价，ssh docs@sprites.dev 获取完整参考。

---

## 17. 循环工程的原则

**原文标题**: Principles of Loop Engineering

**原文链接**: [https://jonathannen.com/principles-of-loop-engineering/](https://jonathannen.com/principles-of-loop-engineering/)

循环工程旨在让 AI 自主工作、评估结果并反复修正。前提是目标明确且可测量，同时能容忍一定程度的回退，并具备测试、控制与回滚能力。作者提出九条原则：1）背压——为每个循环设开放 PR 上限 L，队列满即暂停；吞吐量 T=C/(1−A)，提高自动合并比例 A 比增加评审量更有效；2）避免循环——每个循环独占其产出，形成有向无环图，以合并冲突数作预警；3）闭环——用使用量、bug 等可信反馈追踪上线效果；4）单一目的——避免“巨型循环”，文档等由独立循环负责；5）代码库即评测框架（harness），提示词、规则与工具随代码同仓演进，改一次指令即对后续所有改动复利生效；6）循环要能删代码、重构、清理陈旧积压与过时钩子；7）反馈越慢越不稳定，应尽早度量（写文件后即触发的钩子、缩短构建、对 PR 做“冷读”评分）；8）循环不能改写自己的指令，须由上级循环或人来改，评审者与作者分离且使用不同模型；9）设置可量化的停止阈值与人工“拉闸”式急停开关，并保持部署廉价、回滚容易。

---

## 18. 为什么科学家无法复制斯特拉迪瓦里小提琴的声音

**原文标题**: Why scientists can't recreate the sound of Stradivarius violins

**原文链接**: [https://www.openculture.com/2026/12/why-scientists-cant-recreate-the-sound-of-stradivarius-violins-the-mystery-of-their-inimitable-sound.html](https://www.openculture.com/2026/12/why-scientists-cant-recreate-the-sound-of-stradivarius-violins-the-mystery-of-their-inimitable-sound.html)

摘要：文章从本雅明1936年提出的“灵光”概念谈起——艺术品在时间与空间中的独特在场无法被复制。作者姑且承认乐器也有“灵光”，即其声音本身。简介指出，数百年来音乐家、制作者与科学家一直在设法理解并复制“斯特拉迪瓦里音色”，从材料到工艺层层调查，神秘感依然存在。斯特拉迪瓦里17世纪起在意大利克雷莫纳制琴，与两个儿子共同制作了约1000件乐器，现存约650件，其中约500件为小提琴，价值从数百万到无法估量。汉克·格林在SciShow视频中梳理了相关研究与物理、化学分析，指出研究者发现时间与地域因素远比原先设想的更重要：所用阿尔卑斯云杉生长在“蒙德极小期”（小冰期最寒冷阶段），约70年的异常低温使树木生长缓慢、木质更为均匀；一项对284把小提琴的年轮研究把大部分云杉追溯到意大利北部瓦尔迪菲埃梅的高山森林。生物化学教授约瑟夫·纳格瓦里等人还发现，斯特拉迪瓦里与瓜尔内里曾用硼砂、盐水浸泡琴身以防治17世纪意大利的虫蛀，这些化学处理意外造就了难以复制的独特音色。此外，制琴过程从未被记录下来，因此研究者难以确知其所以然。

---

## 19. OpenAI 已解决 Beal 猜想（PDF）

**原文标题**: Beal's Conjecture has been solved by OpenAI [pdf]

**原文链接**: [https://raw.githubusercontent.com/openai/math/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf](https://raw.githubusercontent.com/openai/math/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf)

摘要：该帖标题声称 OpenAI 已解决 Beal 猜想，并附上一份 PDF 文件。但从给出的文件内容看，各对象（obj）均使用 FlateDecode 压缩，提取出的仅为乱码二进制数据，无法解析出任何文字、公式或证明步骤，因此帖中所称的成果无从核验。需要指出的是，Beal 猜想是数论中的著名未解难题：若 x^a + y^b = z^c 且指数 a、b、c 均大于 2，则 x、y、z 必有公共质因数；发起者 Andrew Beal 悬赏 100 万美元征求证明或反例，该问题至今未获数学界公认解决。对于此类"重大突破"消息，建议以正式论文、同行评议成果或权威机构声明加以核实，不应仅凭标题即予采信。

---

## 20. 头号嫌疑人落网后，波士顿郊外猫头鹰袭击事件仍在继续

**原文标题**: Owl attacks persist outside Boston, despite capture of top suspect

**原文链接**: [https://www.nytimes.com/2026/12/10/us/owl-attacks-brookline-massachusetts.html](https://www.nytimes.com/2026/12/10/us/owl-attacks-brookline-massachusetts.html)

无法访问该文章链接。（说明：我无法联网浏览网页，也无法核实该URL内容的真伪；此标题所涉事件的真实性无法确认。若需摘要，请直接将文章正文粘贴给我。）

---

## 21. 这个权重并不令人心动

**原文标题**: This Weight Does Not Spark Joy

**原文链接**: [https://ianbarber.blog/2026/11/18/this-weight-does-not-spark-joy/](https://ianbarber.blog/2026/11/18/this-weight-does-not-spark-joy/)

文章介绍 Lu 等人的“删除调参”：在后训练中不再更新全部参数，而是只屏蔽部分门控线性单元中的权重。相比全量微调和 LoRA，掩码极小、保存成本低，且更能保留原模型能力。作者用 LFM3-1.7B 微调 Wordle 验证，效果接近甚至超过全量微调；但高学习率仍会损害通用能力，且不同随机种子的掩码重合度低，说明关键在屏蔽区域而非具体权重。

---

## 22. 据信为全球最年长的野生鸟类“ Wisdom（智慧）”现身夏威夷岛屿

**原文标题**: Wisdom, believed to be the oldest wild bird, spotted on Hawaiian island

**原文链接**: [https://apnews.com/article/albatross-oldest-bird-hawaiian-islands-646731ead82f0d3abb03ade0481284b4](https://apnews.com/article/albatross-oldest-bird-hawaiian-islands-646731ead82f0d3abb03ade0481284b4)

无法访问该文章链接

---

## 23. Windows 正在测试两个新子系统：NtBasic（基础进程）与 TrustedApp

**原文标题**: Windows testing 2 new sub system NtBasic and TrustedApp

**原文链接**: [https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp/](https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp/)

摘要：微软在 Windows 11 预览版（29716.1001，Experimental 频道）的 System32\BasicProcess 中被发现 ben.dll 与 bpdll.dll，对应新子系统 Basic Process 与 TrustedApp。作者称其为“29 个系统调用”的沙箱：Basic 线程使用内核中独立的 KiBasicServiceTable，仅含 0–28 号 NtBp 系列服务，涵盖等待、信号、内存及文件的读、写、刷新、关闭等，但没有按路径打开文件、注册表、启动进程或绘图窗口的调用。作者指出，29 只表示“可请求的种类”，不限制调用次数。由于无法自行打开文件，文件需由受信任的中间人（broker）打开后以句柄传递，DLL 也由父进程以映像节形式预先准备好；继承句柄时若启用 blanket inheritance 会返回错误 87。作者强调，进程能否使用该系统表由内核决定，而实际安全性还取决于 broker 授予的访问权限。作者与 HeeChan Kim、pwn2nice 等人的发现相关，Chromium 提案已描述此类沙箱（其 .def 文件列出 165 个 API，与 29 个系统调用并非同一概念）。在 Hyper-V 虚拟机测试中，作者未发现逃逸，并验证了 AppContainer、低完整性级别、CFG 与动态代码策略仍然生效。Win32k 与 VBS/TrustedApp 的关联尚不明确，Basic Process 也未列入微软官方安全边界清单。

---

## 24. Agent API 中的浏览器

**原文标题**: Browser in the Agent API

**原文链接**: [https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)

无法访问该文章链接

---

## 25. HarnessKG：面向大语言模型上下文工程的演化超图记忆

**原文标题**: HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

**原文链接**: [https://arxiv.org/abs/2612.19018](https://arxiv.org/abs/2612.19018)

摘要：大语言模型能力强大，但存在结构性缺陷：无法持续学习、缺乏持久记忆，推理过程有限且难以审计。系统性能不仅取决于模型权重，还取决于"夹具（harness）"——即决定信息如何存储、检索与呈现给模型的机制集合。上下文工程旨在推理时优化这些输入，但夹具设计仍高度依赖人工决策。本文提出 HarnessKG，通过演化外部记忆（以知识超图形式组织）来提升大模型性能。系统采用演化循环：对记忆候选进行修改，由模型自身在验证数据上评估，仅在有实证表明改动确能提升性能时才予以采纳，从而使记忆的结构与内容本身成为搜索与优化的对象。在医学、化学与法律类基准测试中，HarnessKG 的准确率均优于无记忆的冻结模型提示，在所评估的检索方法中取得各基准上的最高准确率，并在统一协议下成为平均准确率最高的夹具优化方法。所选出的知识超图无需修改即可迁移，提升第二个冻结模型的平均准确率。结果表明，通过经验获得的领域知识可被检查并在不同模型间复用。本文为 AAAI-27 录用论文的扩展版。

---

## 26. Show HN：Ocelot——支持 FSP 建模的编译型编程语言

**原文标题**: Show HN: Ocelot – Compiled programming language for modelling programs with FSP

**原文链接**: [https://github.com/ocelotlang/ocelot](https://github.com/ocelotlang/ocelot)

Ocelot 是一门静态类型、编译型且注重编写体验的编程语言，试图同时解决三类问题：多数语言缺乏编译期的数据竞争与并发安全检测、核心原语缺少便利的线程与并发 API，以及 Nelua、Crystal 等无括号、类 Python 风格的系统级语言缺少函数式人体工学。它内置高度优化的 Immix 垃圾回收器，无需手动管理内存；编译器完全用 Ocelot 自身编写，C 代码由自定义中间表示（OIR）生成。并发方面提供有界类型化通道：send 在队列满时阻塞形成背压，通道关闭后 recv 返回空值，spawn 返回 future，join 等待完成，并支持 par for 并行循环。其特色是 FSP（有限状态进程）建模：用 group 在多个进程状态机间隐式连接通道，并在编译期进行模型检查，检测死锁、向已停止接收者发送消息，以及 :fsp.terminates()、:fsp.reachable() 等性质是否被破坏。项目提供形式化规范、标准库文档与指南；可通过源码安装（install_canary.sh）以覆盖非 GitHub Actions 支持的 POSIX 平台，Windows 可用发布版二进制或由 ocelot_win.c 引导编译。采用 GPL-3.0-only 许可，作者为 Navid Momtahen。

---

## 27. Kyber：Postgres 实时查询（live query）的开源库内响应式引擎

**原文标题**: Kyber – An OSS in-database reactivity engine for live queries in Postgres

**原文链接**: [https://kybersql.com/whitepaper](https://kybersql.com/whitepaper)

Kyber 是装入未修改 Postgres（14+）的 C 扩展，可把任意确定性 SELECT（含 join、聚合、CTE、窗口函数）变为实时查询，无需外部同步或 IVM 服务。每个数据库一个后台 worker：借 ExecutorStart 钩子在执行期记录扫描区间、返回行键与依赖对象；提交时进程内解码 WAL，用等值哈希表、优先级搜索树和行键字典筛出受影响查询，仅重跑相关者，再经动态共享内存以 added/changed/removed 推送增量，全程不写 WAL，并遵循订阅者角色与 RLS。语义是状态型而非提交日志：多次提交可合并为一次跃迁，快照为 REPEATABLE READ，支持 read-your-writes 等待与异常后全量重同步。单行更新走 delta 路径（注入主键过滤、复用原生执行器），worker CPU 省约 10.7 倍，不满足条件则回退全量重跑。适合服务端订阅扇出，不适合浏览器离线存储或无限 CDC。

---

## 28. 计算模二的幂的逆元

**原文标题**: Computing an inverse modulo a power of two

**原文链接**: [https://www.jeremykun.com/2026/12/15/computing-an-inverse-modulo-a-power-of-two/](https://www.jeremykun.com/2026/12/15/computing-an-inverse-modulo-a-power-of-two/)

摘要：本文讨论如何求奇数 a 在模 2^k 下的乘法逆元。给出的 Python 实现先做掩码取模，再取 x=1 作为初始值（1 位正确），随后反复执行 x ← x(2 − a·x) 并将位数 m 加倍，直到 m ≥ k。正确性可用循环不变量证明：若 x_i·a ≡ 1 (mod 2^(2^i))，写 1 − a·x_i = t_i·2^(2^i)，则 1 − a·x_{i+1} = (1 − a·x_i)² = t_i²·2^(2^(i+1))，精度每步翻倍。与扩展欧几里得算法不同，该方法完全不需要除法。其形式与求解 f(x)=1−ax 的牛顿迭代（f′=−a）一致，本质上源于 Hensel 提升引理：模素数 p 的单根可唯一提升到 p 的任意幂次。Hensel 也是 p-adic 数的创立者（高斯亦有未发表笔记）；他当年更类似用 Weierstrass 级数，后人才与牛顿法联系起来。该方法广泛用于符号计算（LLL、Gröbner 基）及模机器字长幂的快速运算（如 Montgomery 乘法）。推荐 James Propp 的相关文章。

---

## 29. Show HN：AMDA——无需 ROCm 即可在 AMD GPU 上运行 CUDA 程序（10 MB，纯 Rust）

**原文标题**: Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)

**原文链接**: [https://github.com/cleett/amda](https://github.com/cleett/amda)

摘要：AMDA 是一个仅使用 Rust 标准库、体积约 10.04 MiB 的 GPU 运行时，直接通过 Linux /dev/kfd 提交 HSA AQL 队列并利用 xGMI/PCIe 点对点传输，替代臃肿的 HIP→CLR→ROCr（10–25 GB）技术栈。它提供 CUDA 12/13.5 驱动与运行时、cuBLAS/cuBLASLt、NCCL（libnccl.so.2）及 NVML 的替换 so，支持 CDNA（MI300X/MI325X/950）与 RDNA2/3/4 多代 GPU，无机型白名单。实测在未修改的 llama.cpp CUDA 二进制上超过原生 ROCm：Qwen2.5-0.5B 解码达 1007.3 tok/s（1.28×），7B 约 1.12–1.19×；MI325X BF16 GEMM 834.1 TFLOP/s、FP8 1488.5 TFLOP/s，与 hipBLASLt 基本持平；GQA FlashAttention-2 精度零错误。核心含 42 个 LZ4 压缩 AOT HSACO、纯 Rust Tier 0 原生 ISA JIT（比 LLVM 快百倍）、amda-nvcc 前端（Clang 直出 AMDGPU ELF）、NCCL xGMI4 集合通信与跨内核融合。代码按 crate 划分，Apache-2.0 开放核心模式，与 NVIDIA、AMD 无隶属关系。

---

## 30. Show HN：二维码" torture "实验室——112 项二维码模拟压力测试

**原文标题**: Show HN: QR Torture Lab – 112 simulated QR code stress tests

**原文链接**: [https://threedollarqrcode.com/qr-print-lab/](https://threedollarqrcode.com/qr-print-lab/)

摘要：这是一个纯浏览器端运行的二维码压力测试工具：上传或粘贴二维码图片后，图片只在本地处理，不会上传服务器。用户可对同一张图同时比较两个解码引擎 jsQR 1.4.0 与 ZXing JS 0.21.3，结果分为"两者都识别""仅 jsQR""仅 ZXing""都失败"四类，并可导出 CSV。工具提供 112 项测试：10 种损伤效果（透视变形、折痕阴影、白色斜向划痕、中心方块遮挡、反光眩光、低照度加可重复噪声、两次盒式模糊等）× 16 个强度档（6.25% 到 100% 等距），每项效果单独施加，滑块旁会显示各自的首次失败档位（J、Z、—），也可组合滑块实时查看。测量方法为把图像适配到 384×384 白底方块，两引擎读取相同灰度像素，以原解码文本或已知链接为基准，要求文本完全一致才算通过；若两者对上传原图判定不一致则中止，基线即失败的解码器会被标记。作者同时提醒：这只是模拟扫描，即便 112 项全部通过也不能保证实际可扫；建议印制时使用短链接、保留干净白边，并用多台手机试扫纸质样张。另提供免费静态二维码及后续 3 美元修改目标地址的服务。

---

