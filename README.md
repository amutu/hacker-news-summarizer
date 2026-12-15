# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-16.md)

*最后自动更新时间: 2026-12-16 06:42:21*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 2 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 3 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 4 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 5 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 6 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 7 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 8 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 9 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 10 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 11 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 12 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 13 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 14 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 15 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 16 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 17 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 18 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 19 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 20 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 21 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 22 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 23 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 24 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 25 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 26 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 27 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 28 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 29 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 30 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 31 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 32 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 33 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 34 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 35 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 36 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 37 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 38 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 39 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 40 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 41 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 42 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 43 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 44 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 45 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 46 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 47 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 48 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 49 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 50 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 51 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 52 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 53 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 54 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 55 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 56 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 57 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 58 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 59 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 60 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 61 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 62 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 63 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 64 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 65 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 66 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 67 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 68 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 69 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 70 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 71 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 72 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 73 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 74 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 75 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 76 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 77 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 78 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 79 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 80 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 81 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 82 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 83 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 84 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 85 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 86 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 87 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 88 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 89 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 90 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 91 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 92 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 93 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 94 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 95 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 96 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 97 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 98 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 99 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 100 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 101 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 102 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 103 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 104 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 105 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 106 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 107 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 108 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 109 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 110 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 111 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 112 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 113 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 114 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 115 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 116 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 117 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 118 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 119 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 120 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 121 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 122 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 123 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 124 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 125 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 126 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 127 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 128 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 129 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 130 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 131 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 132 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 133 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 134 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 135 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 136 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 137 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 138 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 139 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 140 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 141 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 142 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 143 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 144 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 145 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 146 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 147 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 148 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 149 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 150 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 151 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 152 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 153 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 154 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 155 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 156 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 157 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 158 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 159 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 160 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 161 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 162 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 163 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 164 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 165 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 166 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 167 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 168 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 169 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 170 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 171 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 172 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 173 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 174 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 175 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 176 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 177 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 178 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 179 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 180 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 181 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 182 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 183 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 184 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 185 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 186 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 187 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 188 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 189 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 190 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 191 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 192 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 193 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 194 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 195 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 196 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 197 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 198 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 199 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 200 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 201 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 202 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 203 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 204 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 205 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 206 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 207 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 208 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 209 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 210 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 211 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 212 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 213 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 214 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 215 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 216 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 217 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 218 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 219 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 220 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 221 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 222 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 223 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 224 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 225 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 226 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 227 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 228 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 229 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 230 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 231 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 232 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 233 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 234 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 235 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 236 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 237 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 238 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 239 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 240 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 241 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 242 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 243 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 244 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 245 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 246 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 247 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 248 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 249 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 250 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 251 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 252 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 253 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 254 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 255 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 256 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 257 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 258 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 259 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 260 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 261 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 262 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 263 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 264 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 265 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 266 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 267 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 268 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 269 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 270 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 271 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 272 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 273 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 274 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 275 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 276 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 277 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 278 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 279 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 280 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 281 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 282 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 283 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 284 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 285 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 286 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 287 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 288 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 289 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 290 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 291 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 292 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 293 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 294 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 295 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 296 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 297 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 298 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 299 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 300 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 301 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 302 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 303 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 304 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 305 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 306 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 307 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 308 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 309 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 310 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 311 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 312 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 313 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 314 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 315 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 316 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 317 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 318 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 319 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 320 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 321 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 322 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 323 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 324 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 325 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 326 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 327 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 328 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 329 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 330 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 331 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 332 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 333 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 334 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 335 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 336 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 337 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 338 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 339 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 340 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 341 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 342 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 343 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 344 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 345 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 346 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 347 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 348 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 349 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 350 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 351 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 352 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 353 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 354 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 355 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 356 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 357 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 358 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 359 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 360 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 361 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 362 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 363 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 364 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 365 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 366 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 367 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 368 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 369 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 370 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 371 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 372 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 373 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 374 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 375 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 376 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 377 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 378 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 379 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 380 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 381 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 382 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 383 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 384 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 385 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 386 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 387 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 388 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 389 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 390 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 391 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 392 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 393 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 394 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 395 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 396 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 397 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 398 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 399 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 400 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 401 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 402 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 403 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 404 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 405 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 406 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 407 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 408 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 409 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 410 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 411 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 412 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 413 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 414 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 415 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 416 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 417 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 418 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 419 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 420 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 421 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 422 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 423 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 424 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 425 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 426 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 427 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 428 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 429 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 430 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 431 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 432 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 433 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 434 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 435 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 436 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 437 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 438 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 439 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 440 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 441 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 442 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 443 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 444 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 445 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 446 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 447 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 448 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 449 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 450 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 451 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 452 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 453 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 454 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 455 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 456 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 457 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 458 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 459 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 460 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 461 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 462 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 463 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 464 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 465 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 466 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 467 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 468 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 469 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 470 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 471 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 472 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 473 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 474 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 475 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 476 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 477 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 478 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 479 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 480 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 481 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 482 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 483 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 484 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 485 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 486 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 487 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 488 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 489 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 490 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 491 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 492 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 493 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 494 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 495 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 496 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 497 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 498 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 499 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 500 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 501 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 502 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 503 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 504 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 505 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 506 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 507 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 508 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 509 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 510 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 511 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 512 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 513 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 514 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 515 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 516 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 517 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 518 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 519 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 520 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 521 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 522 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 523 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 524 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 525 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 526 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 527 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 528 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 529 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 530 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 531 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 532 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 533 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 534 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 535 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 536 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 537 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 538 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 539 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 540 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 541 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 542 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 543 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 544 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 545 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 546 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 547 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 548 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 549 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 550 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 551 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 552 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 553 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 554 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 555 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 556 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 557 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 558 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 559 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 560 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 561 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 562 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 563 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 564 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 565 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 566 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 567 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 568 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 569 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 570 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 571 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 572 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 573 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 574 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 575 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 576 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 577 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 578 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 579 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 580 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 581 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 582 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 583 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 584 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 585 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 586 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 587 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 588 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 589 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 590 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 591 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 592 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 593 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 594 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 595 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 596 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 597 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 598 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 599 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 600 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 601 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 602 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 603 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 604 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 605 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 606 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 607 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 608 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 609 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 610 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 611 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 612 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 613 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 614 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 615 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 616 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 617 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 618 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 619 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 620 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 621 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 622 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 623 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 624 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 625 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 626 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 627 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 628 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 629 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 630 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 631 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 632 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
