# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-26.md)

*最后自动更新时间: 2026-12-26 06:42:08*
## 1. Freenet 1.0 正式发布

**原文标题**: Freenet 1.0

**原文链接**: [https://freenet.org/about/news/freenet-1-0/](https://freenet.org/about/news/freenet-1-0/)

摘要：2026年12月25日，创始人 Ian Clarke 宣布发布 Freenet 1.0。Freenet 是去中心化的万维网替代方案：每个应用都无需服务器，也不赋予任何个人（包括开发者）对其用户的固有控制权。用户通过浏览器或调用 API 的原生应用访问；每台运行节点的电脑贡献少量带宽、存储与算力，共同承载全网应用，使用者越多、容量越大。目前已有聊天（River）、论坛与图版（Fora）、FreeChess、3D 像素世界 VoxRedux、协作画布 FreePlace、加密传输 FreeHole、微博 Freebird、搜索 clover-search 及众多博客，可在发现目录 Atlas 上浏览 180 多个站点。网络已运行一年，团队持续修 bug、优化性能并观察真实路由与同步表现。作者承认它仍属实验性质、存在未知问题，但认为已可面向更大用户群，并需要更多人使用来暴露问题。1.0 意味着对应用向后兼容的承诺：合约与代理接口会继续改进，但保持与已部署应用的兼容。用户可通过官方网关试用或自建节点，也可加入 River 交流。

---

## 2. 我编写了一个 Ruby 编译器

**原文标题**: I Built a Ruby Compiler

**原文链接**: [https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/](https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/)

摘要：作者回顾了自己六年来的 Ruby 预编译（AOT）编译器项目 Natalie。项目始于 2019 年，最初只是“为了好玩”，受 SerenityOS 启发而坚持下来，并吸引了近 50 位贡献者，成为他最具协作性的项目。2025 年底团队开始使用 Claude 后，作者感受到强烈冲击，一度停更转投摄影。后来他意识到：若无人使用，精心手写的代码也毫无意义，于是让 Codex（GPT-6）用 Rust 重写项目，修掉了大量 C++ 中的正确性与性能缺陷。如今 Natalie 已能加载 RubyGems、Bundler、Rack、Sinatra、ActiveSupport、Nokogiri 等 gem，编译出的二进制启动快于 CRuby，多线程 CPU 密集型负载下也快于 CRuby+YJIT（因无全局解释锁、拥有真正的 OS 线程），但递归 fib 等场景仍落后。作者也坦承仍有 bug、编译时间偏长，并指出部署优势：可将 Ruby 应用编译为二进制、容器内无需 Ruby 运行时。文章未使用 AI 撰写文字。

---

## 3. 推理合作社

**原文标题**: Inference Cooperative

**原文链接**: [https://docs.inference.coop/](https://docs.inference.coop/)

Inference Cooperative 是一个由成员共同治理的项目，旨在提供更符合伦理的 AI 推理服务。成员按滑动标准缴纳会费，获得共享基础设施上的 AI 聊天与 API 访问；项目由非营利组织 Metagov 财政支持，并通过 Open Collective 资金运作。文档涵盖加入与治理、模型目录、数据处理、API、定价、Matrix 社区聊天、基础设施、支持与功能请求，以及章程、服务条款和隐私政策等关键链接。

---

## 4. 宇航员平安夜进行太空行走，维修国际空间站

**原文标题**: Astronauts conduct Christmas Eve spacewalk to repair ISS

**原文链接**: [https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/](https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/)

无法访问该文章链接

---

## 5. Daedlock/hyperbox：极速邮件客户端，支持 Linux、macOS 与 Windows

**原文标题**: Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows

**原文链接**: [https://github.com/daedlock/hyperbox](https://github.com/daedlock/hyperbox)

Hyperbox 是开发者 Daedlock 独立维护的开源邮件客户端（GPL v3），支持 Linux、macOS 和 Windows，提供脚本、AUR、Nix、AppImage、Homebrew、Scoop 及源码安装。它主打本地优先与极速：邮件存于本机，可离线收发搜索，点击到打开邮件仅 17 毫秒；不用 Chromium/WebKit/Electron，而用 litehtml 解析 HTML 邮件并由 GPU 绘制。支持 Gmail、Outlook、iCloud、Proton 及任意 IMAP/JMAP 账户，多账户合一窗口，内置日历与预约链接、MCP 服务供 Claude Code、Cursor 等 AI 代理调用，快捷键与命令面板齐全。隐私上屏蔽远程图片与脚本、令牌入系统密钥夹、遥测匿名可关闭。因 Google CASA 审计未完成，Gmail 暂用应用密码登录。

---

## 6. 每个程序员都值得尝试的进阶项目（2019）

**原文标题**: Challenging projects every programmer should try (2019)

**原文链接**: [https://austinhenley.com/blog/challengingprojects.html](https://austinhenley.com/blog/challengingprojects.html)

摘要：作者奥斯汀·亨利（Austin Z. Henley）针对“想做起side project却不知做什么”的学生与开发者，分享了自己获益良多、可反复重做以学习新知识的几个练手项目：文本编辑器（学习rope、gap buffer、piece table等文本存储结构，光标列记忆行为，命令/备忘录模式实现撤销重做，以及视觉与逻辑分离的换行）；2D游戏“太空侵略者”（用SDL、SFML等轻量库而非大引擎，掌握画面绘制、游戏循环、输入处理、工厂模式管理动态对象、状态机AI、音效着色器与联机）；Tiny BASIC编译器（词法、语法分析、递归下降、语法树、语义检查、代码生成、优化与错误提示）；迷你操作系统（交叉编译、引导加载、中断、x86模式、内存分页、调度、FAT文件系统）；以及更难的两个：电子表格（结合编辑器与编译器难点，涉及有向无环图与响应式编程）和游戏机模拟器（建议从CHIP-8入手，再挑战NES、GBA、PICO-8）。文末汇总了社区补充的建议，如从零实现数据库、光线追踪器、画图与矢量图编辑器、图像解码器、聊天室、终端工具、FTP客户端等，并预告其相关电子书正在预售。

---

## 7. 世界最大望远镜穹顶完成首次半周旋转

**原文标题**: World's largest telescope dome perform its first half-turn

**原文链接**: [https://nautil.us/check-out-the-worlds-largest-telescope-dome-perform-its-first-ever-half-turn-1287912](https://nautil.us/check-out-the-worlds-largest-telescope-dome-perform-its-first-ever-half-turn-1287912)

摘要：位于智利阿塔卡马沙漠的欧洲南方天文台（ESO）正在建造“极大型望远镜”（ELT），虽要到2029年才正式启用，但已达成一项里程碑：工程人员用电动马达驱动整座穹顶完成180度旋转。该穹顶高约80米（262英尺）、直径约93米（305英尺）、重达1.3万吨以上（逾1300万磅），是 world 最大的望远镜穹顶；穹顶与镜体分离转动，以减少震动、提升成像清晰度，而建成后的ELT将成为全球最大的光学望远镜。穹顶采用类似“倒置小铁路”的装置：底部36台台车承载与穹顶相连的轨道，靠轮子滚动实现转动。此次旋转时速仅0.03度/秒，耗时约100分钟，便于工程师逐步检查；正式运行后同样半周只需约90秒。ELT的主要任务是搜寻类地行星及地外生命迹象，并探测宇宙早期星系的踪迹，ESO认为其某些重大发现或将超出人类现有想象。结构预计明年完工，随后约12个月安装镜面，再需两年多校准与对齐。

---

## 8. /visualize（把万物可视化的开源技能）

**原文标题**: /visualize (open-source skill to visualize anything)

**原文链接**: [https://aaryan1524.github.io/Visualize/](https://aaryan1524.github.io/Visualize/)

Visualize 是面向 Claude Code、Codex 与 Antigravity 的开源 Agent 技能：一句话提问，智能体就生成一个可交互的单文件 HTML 课程——可旋转缩放的 3D 剖面（Three.js）或 2D 导轨示意、5 至 7 个分步讲解、离线本地语音（Kokoro）朗读、随模型变化的实时读数，以及参数调节与自测挑战。所有数值由唯一纯函数 simModel 计算，动画、读数与挑战共用同一模型，避免不一致。质量流程包括无头 Chrome 自动检查，再由两位“无记忆”评审并行审核（概念/物理审计员看代码与脚本，视觉设计总监只看截图），结论用 SHA-256 哈希封存。一次实测：耗时 13 分 30 秒、107 次模型调用、约 1429 万 token、成本约 8.3 美元。安装方式为克隆仓库到智能体技能目录（需 Node 24+ 与 Chrome），git pull 更新，MIT 许可；产物 3–19MB，脚本与语音内置可离线。局限：优先桌面端（1280×800 以上）、3D 需 WebGL、数值仅为经审校量级的简化教学模型、2D 概念受固定词汇限制，部分沙箱会阻止检查。

---

## 9. 后千禧年问题一

**原文标题**: Post-Millennium Problem 1

**原文链接**: [https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/)

摘要：约翰·贝尔斯提出“后千禧年问题”，即对克雷数学研究所七大千禧年难题的升级版，逐日发表。第一问把黎曼猜想升级为“朗兰兹互易律＋广义黎曼猜想”的合体：对有理数域上光滑射影簇$X$的$m$次上同调中出现的每个不可约动机$L$，其$L$函数应等于某组$\mathrm{GL}_n$上的尖自守表示的$L$函数；且对每个尖自守表示，其完备化$L$函数的全部零点都落在临界线$\mathrm{Re}(s)=1/2$上。文中介绍动机构想（格罗滕迪克）、簇的扎塔函数（塞雷关于整数环上有限型概型的定义）、动机$L$函数与扎塔函数的乘积关系等背景。若二者得证，可推出韦伊猜想 analogue、$X$的完备扎塔函数零极点位置、椭圆曲线之外的abelian概型与曲线的模性（蕴含费马大定理）、阿廷猜想及朗兰兹函子性。文中还提到所谓Lean形式化证明与OpenAI宣称的成果，但作者认为未经审稿的长篇Lean证明不算真正解决该问题。评论区有读者质疑此举是在为AI公司造势。

---

## 10. Show HN：Rogue——不用拒绝向量编辑开源权重语言模型

**原文标题**: Show HN: Rogue – Edit open-weight language models without using a refusal vector

**原文链接**: [https://github.com/italianconcerto/roguelm](https://github.com/italianconcerto/roguelm)

摘要：Rogue 是一个 Apache-2.0 开源工具，可在不微调、不用梯度和“拒绝方向”的情况下改写开源权重模型。流程为：用 vLLM 生成有害与无害提示的回复，交给开启思考的 LLM 裁判分为 H/S/D/V/M/N 六类；再打分找出“拒绝时大量写入、普通生成时安静”的 MLP 神经元，与范数匹配的未选中伙伴神经元做 90° 吉文斯旋转（旋转 down_proj 的两列），矩阵全部奇异值保持不变。作者强调：翻转符号会催出“反向作答”，旋转只移除拒绝倾向而不植入其对立面。循环迭代并设漂移预算（无害回复损失增幅不超过 0.32 nats/token）以保护能力，提供 auto/fast 两种预设。支持 Qwen3/Qwen4 MoE、Gemma 4 MoE 及标准 down_proj 稠密模型（bf16，需特定 vLLM 版本）。实测拒绝率从约 96% 降至 8% 左右，MMLU-Pro 仅小幅下降，优于 Heretic 基线；但作者提醒需人工校准裁判，分数不可直接套用于新运行或 GGUF 转换。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 2 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 3 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 4 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 5 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 6 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 7 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 8 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 9 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 10 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 11 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 12 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 13 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 14 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 15 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 16 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 17 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 18 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 19 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 20 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 21 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 22 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 23 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 24 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 25 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 26 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 27 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 28 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 29 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 30 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 31 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 32 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 33 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 34 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 35 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 36 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 37 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 38 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 39 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 40 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 41 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 42 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 43 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 44 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 45 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 46 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 47 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 48 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 49 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 50 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 51 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 52 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 53 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 54 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 55 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 56 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 57 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 58 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 59 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 60 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 61 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 62 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 63 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 64 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 65 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 66 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 67 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 68 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 69 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 70 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 71 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 72 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 73 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 74 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 75 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 76 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 77 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 78 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 79 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 80 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 81 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 82 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 83 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 84 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 85 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 86 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 87 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 88 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 89 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 90 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 91 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 92 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 93 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 94 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 95 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 96 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 97 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 98 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 99 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 100 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 101 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 102 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 103 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 104 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 105 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 106 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 107 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 108 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 109 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 110 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 111 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 112 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 113 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 114 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 115 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 116 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 117 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 118 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 119 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 120 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 121 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 122 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 123 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 124 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 125 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 126 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 127 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 128 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 129 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 130 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 131 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 132 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 133 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 134 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 135 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 136 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 137 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 138 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 139 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 140 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 141 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 142 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 143 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 144 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 145 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 146 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 147 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 148 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 149 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 150 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 151 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 152 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 153 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 154 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 155 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 156 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 157 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 158 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 159 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 160 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 161 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 162 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 163 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 164 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 165 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 166 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 167 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 168 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 169 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 170 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 171 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 172 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 173 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 174 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 175 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 176 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 177 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 178 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 179 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 180 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 181 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 182 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 183 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 184 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 185 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 186 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 187 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 188 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 189 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 190 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 191 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 192 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 193 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 194 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 195 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 196 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 197 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 198 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 199 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 200 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 201 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 202 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 203 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 204 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 205 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 206 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 207 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 208 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 209 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 210 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 211 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 212 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 213 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 214 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 215 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 216 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 217 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 218 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 219 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 220 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 221 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 222 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 223 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 224 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 225 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 226 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 227 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 228 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 229 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 230 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 231 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 232 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 233 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 234 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 235 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 236 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 237 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 238 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 239 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 240 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 241 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 242 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 243 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 244 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 245 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 246 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 247 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 248 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 249 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 250 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 251 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 252 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 253 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 254 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 255 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 256 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 257 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 258 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 259 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 260 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 261 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 262 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 263 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 264 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 265 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 266 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 267 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 268 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 269 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 270 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 271 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 272 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 273 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 274 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 275 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 276 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 277 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 278 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 279 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 280 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 281 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 282 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 283 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 284 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 285 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 286 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 287 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 288 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 289 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 290 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 291 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 292 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 293 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 294 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 295 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 296 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 297 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 298 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 299 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 300 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 301 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 302 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 303 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 304 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 305 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 306 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 307 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 308 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 309 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 310 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 311 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 312 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 313 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 314 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 315 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 316 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 317 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 318 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 319 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 320 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 321 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 322 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 323 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 324 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 325 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 326 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 327 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 328 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 329 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 330 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 331 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 332 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 333 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 334 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 335 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 336 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 337 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 338 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 339 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 340 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 341 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 342 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 343 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 344 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 345 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 346 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 347 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 348 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 349 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 350 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 351 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 352 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 353 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 354 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 355 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 356 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 357 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 358 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 359 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 360 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 361 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 362 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 363 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 364 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 365 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 366 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 367 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 368 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 369 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 370 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 371 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 372 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 373 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 374 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 375 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 376 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 377 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 378 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 379 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 380 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 381 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 382 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 383 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 384 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 385 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 386 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 387 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 388 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 389 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 390 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 391 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 392 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 393 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 394 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 395 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 396 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 397 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 398 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 399 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 400 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 401 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 402 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 403 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 404 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 405 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 406 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 407 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 408 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 409 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 410 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 411 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 412 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 413 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 414 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 415 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 416 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 417 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 418 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 419 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 420 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 421 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 422 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 423 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 424 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 425 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 426 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 427 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 428 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 429 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 430 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 431 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 432 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 433 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 434 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 435 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 436 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 437 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 438 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 439 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 440 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 441 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 442 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 443 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 444 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 445 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 446 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 447 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 448 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 449 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 450 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 451 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 452 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 453 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 454 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 455 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 456 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 457 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 458 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 459 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 460 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 461 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 462 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 463 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 464 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 465 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 466 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 467 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 468 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 469 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 470 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 471 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 472 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 473 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 474 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 475 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 476 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 477 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 478 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 479 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 480 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 481 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 482 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 483 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 484 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 485 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 486 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 487 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 488 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 489 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 490 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 491 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 492 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 493 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 494 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 495 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 496 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 497 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 498 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 499 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 500 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 501 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 502 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 503 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 504 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 505 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 506 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 507 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 508 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 509 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 510 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 511 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 512 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 513 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 514 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 515 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 516 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 517 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 518 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 519 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 520 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 521 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 522 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 523 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 524 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 525 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 526 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 527 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 528 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 529 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 530 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 531 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 532 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 533 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 534 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 535 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 536 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 537 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 538 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 539 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 540 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 541 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 542 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 543 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 544 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 545 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 546 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 547 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 548 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 549 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 550 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 551 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 552 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 553 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 554 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 555 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 556 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 557 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 558 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 559 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 560 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 561 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 562 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 563 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 564 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 565 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 566 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 567 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 568 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 569 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 570 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 571 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 572 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 573 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 574 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 575 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 576 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 577 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 578 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 579 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 580 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 581 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 582 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 583 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 584 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 585 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 586 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 587 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 588 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 589 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 590 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 591 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 592 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 593 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 594 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 595 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 596 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 597 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 598 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 599 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 600 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 601 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 602 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 603 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 604 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 605 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 606 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 607 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 608 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 609 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 610 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 611 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 612 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 613 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 614 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 615 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 616 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 617 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 618 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 619 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 620 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 621 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 622 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 623 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 624 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 625 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 626 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 627 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 628 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 629 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 630 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 631 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 632 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 633 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 634 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 635 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 636 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 637 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 638 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 639 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 640 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 641 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 642 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
