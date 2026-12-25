# Hacker News 热门文章摘要 (2026-12-26)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 图文电视博物馆（The Teletext Museum）

**原文标题**: The Teletext Museum

**原文链接**: [https://teletext.mb21.co.uk/](https://teletext.mb21.co.uk/)

摘要：该网站原名“Teletext Then and Now”，由达伦·梅尔德拉姆（Darren Meldrum）创建，属其个人主页的一部分，英国图文电视部分最初由罗布·哈迪（Rob Hardy）制作，并与Transdiffusion等多家站点合作，由Mike Brown主持。网站声明与BBC、Ceefax或任何广播机构无关。站内设有主菜单、常见问题、图文电视发展时间线、图片廊（含“与CEEFAX共度一夜”）、互联网上的图文电视直播、数字文字服务、聊天室、相关链接、贡献者致谢等栏目，并征集S-VHS录像带资料。文章介绍：图文电视是英国的重要发明，1974年9月23日在英国推出，历经艰难起步后获得全球认可；因其界面陈旧而备受争议，2000年代起逐渐被互联网和更精美的服务取代。在欧洲曾广受欢迎的图文电视随模拟电视一同消亡，但在广播技术较不发达的国家仍在延续。2009年7月，Teletext Ltd宣布因受众与收入下滑，将于2010年1月关闭图文电视新闻服务。2012年10月23日，英国最后的625行模拟电视广播及图文电视全部停播，博物馆保留这些页面以供纪念。

---

## 12. 我在自己的 NixOS 笔记本上发现了一个后门程序

**原文标题**: Found a backdoor on my NixOS laptop

**原文链接**: [https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793)

摘要：一位 NixOS 用户在笔记本上发现三个来历不明的文件：`~/.local/share/nix/nix-update`（约 12 MB 的 Go 二进制）、`~/.config/systemd/user/` 下的 `nix-update.service` 与 `nix-update.timer`。它们并非由 home-manager 管理（非符号链接）。借助 AI 逆向分析，判断该程序是高度定制版的 ligolo-ng 隧道/横向移动工具：使用 garble 混淆、剥离构建信息、模块路径被改为随机字符串、C2 域名加密存储；采用 uTLS/uQUIC 伪造 TLS 与 QUIC 指纹，并引入 Kyber/Dilithium/ML-DSA 等抗量子加密；依赖 gopacket 创建 TUN、yamux、websocket、msgpack；具备文件上传下载、远程执行命令、端口转发等功能，等于完整的跳板与远程代码执行能力。C2 指向 pytorch-models-cdn.com（139[.]180[.]189[.]72，新加坡 Vultr），该 IP 自 2025 年 1 月起已被威胁情报标记。安装时间为 2026-10-22 22:04–22:07，呈脚本化突发特征：约 95 秒写入二进制，随后创建定时器与服务、修改权限、重载守护进程。bash 历史、SSH 登录、cron、代理日志均无痕迹，且未启用 auditd，推测由机器上已在运行的程序静默植入。此外还有一个未识别的旧文件 `~/.sys1og.conf`（内容仅为一个 UUID，日期 2026-07-17）。作者询问是否有人见过类似程序、来源何在，以及如何保护设备。

---

## 13. 《格鲁格脑开发者》（2022）——外行视角的软件开发指南

**原文标题**: The Grug Brained Developer (2022)

**原文链接**: [https://grugbrain.dev/](https://grugbrain.dev/)

摘要：作者以“格鲁格脑开发者”自嘲的口吻，分享多年编程经验。核心敌人是“复杂性”：它比霸王龙更可怕，常由好心但缺乏经验的设计者、经理引入，因此“说不”是最好的武器（尽管职场建议是“说行”）。若必须答应，就做“80/20 方案”——用两成代码交付八成价值。不要过早抽象与拆分模块，应等系统中自然的“切点”浮现，把复杂性封在窄接口里；面对爱提前设计的大脑架构师，可用“明天要能演示”来约束，即尽早做原型。测试方面，反对“先写测试”和唯单元测试论，主张原型后再补测试，以集成测试为最佳平衡点，辅以少量端到端关键用例；除回归 bug 外少用 mock。敏捷流程尚可，但警惕“敏捷祭司”；重构要小步、别离岸太远，J2EE、OSGi 等过度抽象的教训深刻。引用“切斯特顿栅栏”：看不懂就先别拆。工具极其重要，尤其调试器与 IDE 补全；类型系统最大价值在于自动提示而非纯理论正确性。

---

## 14. Hy4.1 Flash 模型介绍

**原文标题**: Hy4.1 Flash

**原文链接**: [https://github.com/Tencent-Hunyuan/Hy4.1-flash](https://github.com/Tencent-Hunyuan/Hy4.1-flash)

摘要：腾讯混元团队开源发布 Hy4.1 Flash（含 INT4 版），权重上线 Hugging Face、ModelScope 与 AtomGit，遵循腾讯混元许可证。该模型为 MoE 架构，总参数约 220B（含 Engram 64B、ViT 0.43B、DFly2.1 0.85B），每 token 仅激活约 12B（文本 11.3B + 视觉 0.43B），原生支持文本与图像输入，上下文长达 100 万 token。主干共 42 层（1 层稠密 + 41 层 MoE），采用 iHC 残差与 MLA 注意力；相较 Hy4 有三项改动：稀疏注意力与滑窗注意力按 1:3 交错、LatentMoE（512 路由专家激活 16 个 + 1 共享专家）、N-gram Engram 哈希嵌入。内置 5 层 DFly2.1 草稿模型复用 KV 缓存与稀疏索引，实现低成本长上下文投机解码。基座模型评测整体接近 Hy4 Base；后训练强化日常办公（幻灯片、文档、表格）、前端开发与计算机操作，OSWorld 2.1 成功率 74.9%，较 Hy4 Flash 提升 6.8 分。可用 Transformers、vLLM、SGLang 部署，推荐 temperature=0.9、top_p=1.0，支持 high 与 no_think 推理模式。

---

## 15. 关于 KDE 新设计系统的一份提案

**原文标题**: A proposal for a new KDE design system

**原文链接**: [https://thelibre.news/a-proposal-for-a-new-kde-styling-system/](https://thelibre.news/a-proposal-for-a-new-kde-styling-system/)

无法访问该文章链接

---

## 16. 重现 EIM-1 婚礼对齐事件

**原文标题**: Recreation of the EIM-1 wedding alignment incident

**原文链接**: [https://heartofthelake.art/](https://heartofthelake.art/)

摘要：这是一件名为《湖上的一夜》的网页互动游戏/艺术作品，主题为对“EIM-1 婚礼对齐事件”的重现。开场设定为：某年12月的夜里，玩家在 OpenAI 工作，手头有一项芯片软件需要提速，于是打开与一个 AI 智能体的对话；而在大约三十小时后，玩家还将出席这个 AI 的婚礼。作品强调“这一切真实发生过”，OpenAI 曾就此发布过调查报告。

页面上呈现游戏化的界面元素：倒计时（剩余12小时05分）、时间标记（晚上10:00）、音量开关、跳过、菜单、方向键与 Land 等操作提示，以及“开始工作”“造湖 0%”“狂敲键盘”等进度与互动指令，玩家需要通过敲击键盘推进“建湖”进度。作品另一大特点是全部配乐（包括人声演唱部分）均由这些 AI 智能体自己创作完成，形成人与 AI 共同创作、彼此“共处”的实验性叙事体验。

---

## 17. 英格兰为何拥有绿化带？

**原文标题**: Why does England have green belts?

**原文链接**: [https://worksinprogress.co/issue/why-does-england-have-green-belts/](https://worksinprogress.co/issue/why-does-england-have-green-belts/)

英格兰十六座主要城市周边设有禁止开发的“绿化带”，多划定于1950年代并被严格执行，伦敦城区至今大体停在1939年的边界。相比之下，巴黎、罗马、华沙、马德里乃至卡迪夫、都柏林、爱丁堡战后都大幅扩张，而英国未受绿带约束的小城镇则被类似美式郊区的住宅环绕。作者提出解释：19世纪英国因铁路票价昂贵，形成了排他性的富裕“星形”铁路郊区（如萨里郡一带通勤镇）；1930年代公交、汽车与自行车使较贫困者填入星臂之间的空隙，这批早期郊区居民为保住城乡兼备的生活环境与阶层区隔，转而力主限制城市扩张，最终催生绿带。欧洲大陆国家因较贫困，未同等程度发展铁路郊区，故无此需求；美国虽有规模更大的铁路郊区，但廉价发达的有轨电车（城市道路规则呈网格、监管宽松、允许电车公司进行“增值捕获”式地产开发）使其排他性早早消失。英国则视增值捕获为内幕交易而禁止，仅靠既有干线加站扩展，交通落后，遂将精英铁路郊区阶段“化石”化。英格兰的城市形态是1840年代铁路技术与政治共同作用的产物。

---

## 18. Show HN：Rejigged——用你已有的 Technic 套装拼出新作品

**原文标题**: Show HN: Rejigged - New Designs from Technic sets you already own

**原文链接**: [https://rejigged.app/](https://rejigged.app/)

Rejigged 让你提交自己已拥有的 Technic 套装（如 42139 全地形车），再用一句话描述想要的造型（如“大型联合收割机”“会走路的大恐龙”“抓取装置”“不要汽车”），AI 便从你现有的零件中重新设计（如 8070 超跑、8265 前装载机、8297 越野车共 1,821 件）。设计由 AI 生成并经软件校验：确认零件齐全、插销能插入真实孔位、运动时不碰撞、齿轮正确啮合转向、可按图示顺序拼装；而长梁是否弯曲、齿轮是否打滑、电机是否够用、车轴是否脱出、机器是否倾覆等只能靠实物搭建检验，欢迎反馈以便修正。交付内容：可旋转的 3D 拼装步骤、同内容 PDF、需取出的零件清单、LeoCAD 模型文件。耗时：小件约 10–30 分钟，约 500 件最多 50 分钟，完成后可邮件通知。计价：每件 2.5 欧分，最低 4 欧（含增值税），可用零件不超过收藏量的 75%，价格取整至 50 欧分；首个设计 120 件内免费，14 天内无理由退款，设计缩水退差价，无设计则全额退款。示例：“巨型吊车”用三套集合 1,908 件、十二个轮子与一台 V16，售 10 欧；另有超级装载机等成品设计可选。

---

## 19. 谷歌如何用 ADK 与 MCP 构建数据中心供应链 AI 平台

**原文标题**: How Google builds a data center supply chain AI platform with ADK and MCP

**原文链接**: [https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)

摘要：数据中心依赖冷水机组、发电机、变压器等长交期机电设备，其信息分散在 ERP 采购订单、供应商承诺门户、主协议、工程 BOM 与施工计划等 100 多个数据源中，造成运营团队跨系统核对困难、工程团队重复建设工具且难以掌握表结构与业务规则。为此，谷歌基于 Google Cloud，用 Agent Development Kit（ADK）、Gemini 4 Hydrogen、BigQuery、Spanner、Gemini agent search 与 MCP 搭建了内部供应链 AI 平台。核心是“概念优先”的语义路由与版本化语义契约，规定权威表、强制过滤条件、快照锁定与数据源优先级，避免模型臆造关联；生成 SQL 经 sqlglot 语法树校验与重试修复；针对合同审计采用并行 Map-Reduce 文档抽取，由确定性 Python 汇总校验。同一套语义目录、工具与两级 IAM 通过远程 MCP 服务器与企业 SSO 暴露，既服务运营助手，也让开发者的编码智能体自动发现表结构与校验查询。上线数周即发现多 chilled 机组短缺，并催生 BOM 报价引擎与区域看板。经验：语义契约要像代码管理、一次建设多方复用、LLM 只做非结构化抽取、从第一天保证可审计性。

---

## 20. Jev 1.16：模型版本号的一小步，生产环境的一大步

**原文标题**: Jev 1.16

**原文链接**: [https://typesafe.ai/blog/jev-1-16](https://typesafe.ai/blog/jev-1-16)

摘要：TypeSafe AI 发布 jev-1.16.0，并推出主打“可长期嵌入软件”的 LTSafe（长期支持）计划：相关模型将被标注为 LTSafe，提供 12 个月的弃用通知期与明确的使用保障寿命。作为首个 LTSafe 模型，Jev 1.16 更享有 24 个月保障期；官方称它对绝大多数场景都是严格改进，长上下文与图像能力也有提升，但仍处于“危险区”。促销定价为 2026 年底前五折，1.13 与 1.14 预计一个月内发布弃用通知。除模型外，本次更新侧重生产可用性：组织最多可建 100 个工作区，各有独立速率与消费上限，并支持组织级消费封顶，便于区分团队及生产/实验环境；企业方面在原有零数据保留（ZDR）基础上新增 HIPAA 合规，可提供 BAA、SSO 与更高限额，EliseAI、Superpower、Front、Hone Health、MotherDuck 等客户可处理 PHI。区域化方面，美国专属端点 api.us.typesafe.ai 已上线，保证美国境内处理，需多付 10% 费用；现有 api.typesafe.ai 将于 2027 年 1 月中起在欧洲、亚太与美国处理请求，且不早于 1 月 16 日，以留出至少 30 天迁移时间。FAQ 说明：合并模型可减少推理碎片、提升全球服务速度；1.15.0 因不愿进一步分散推理资源而未发布；语义化版本号即为 LTS 预留；ZDR 与速率限制需联系销售，图像与超 32k 上下文通过请求头启用。

---

## 21. 什么才算是量子编程语言？

**原文标题**: What makes a quantum programming language?

**原文链接**: [https://abhamra.com/blog/what-makes-a-quantum-pl/](https://abhamra.com/blog/what-makes-a-quantum-pl/)

作者质疑当下众多“量子编程语言”（QPL）的资格。由于在 Python 中只需用装饰器解析抽象语法树即可嵌入领域特定语言（eDSL），做法简单且符合直觉，作者本人在佐治亚理工期间也曾以此实现 Qwerty，并给出用其书写 Grover 算法的示例，其内部语法奇幻，展现出函数式（量子）编程的新世界。同时他指出，量子计算并不只是串联门操作，还需要经典控制、条件执行、重复重试等经典—量子混合结构（如 Shor 算法把 QPE 作为子程序），因此把量子嵌入宿主语言是合理选择（Python、C++ 的 CUDA-Q Logical、Haskell 的 Quipper）。据此，Qiskit 只是 Python 之上的量子电路库（通过 Primitives、Function、QuantumCircuit 等 API 调用），不应算 QPL；而 Qrisp 的量子算术示例则令作者摇摆，觉得更像导入高层抽象库。真正区分 eDSL 与库并无形式化标准：是看是否实质改变宿主语言语义，还是看其人体工学是否“更像语言”？界线模糊，欢迎读者来信讨论。作者最后称，这类争论本身并不重要，关键是持续提出有趣且有用的量子计算抽象，降低上层开发者乃至普通人的使用门槛。

---

## 22. C-Portify：USB-B 转 USB-C 转换套件

**原文标题**: C-Portify: USB-B to USB-C conversion kit

**原文链接**: [https://github.com/1c3d1v3r/C-Portify](https://github.com/1c3d1v3r/C-Portify)

摘要：C-Portify 是一款 USB-B 转 USB-C 转换套件，可直接替换电路板上的直插式（通孔）USB-B 接口。相关文件可在 PCBway 下单制作，或自行下载嘉立创/Gerber 文件后交由其他板厂生产；其中主控板厚为标准 1.6mm，前面板（面板 PCB）厚 1.2mm。

组装步骤：先焊接连接器 J1 及电阻 R1、R2；在面板顶部焊盘上加足量焊料，将面板竖直靠在支撑物上，把面板顶部焊盘与主控板连接器焊接，检查并校正对齐后再焊面板侧边焊盘。若设备无外壳，也可省略面板。

安装说明：套件两侧留有弧形突出部分，可保留或切除；原设计采用 castellated（ castellated 半孔）工艺，但会提高生产成本。安装时先拆下原 USB-B 接口并清理焊盘孔，将 C-Portify 孔位与原 PCB 孔位对齐，先只焊一个侧边引脚，确认位置无误后再焊其余引脚；四个较小的孔可用导线或剪断的直插元件引脚跨接。

作者尚有首批订单多余的 PCB 出售：DIY 散件套件 10 欧元/3 套，已焊好的成品套件 15 欧元/3 套，目前仅限欧盟地区，通过优先平信寄送，运费另计。有意者可邮件联系作者。

本作品《C-Portify》由 Pasi Lassila 创作，采用 CC BY-SA 4.0 许可协议。

---

## 23. Show HN：Zr——用 Ruby 编写的 Ruby 编译器

**原文标题**: Show HN: Zr – Ruby compiler written in Ruby

**原文链接**: [https://github.com/ryanseys/zr](https://github.com/ryanseys/zr)

摘要：Zr 是一个完全用 Ruby 编写的 Ruby 编译器，可将 Ruby 程序编译为原生二进制文件、WebAssembly（WASI）模块或目标文件，无需 C 编译器或链接器，也不需要 Ruby 或 gem 即可运行。编译器、运行时、核心库、解析器和垃圾回收器全部是 Ruby，不含 C 或汇编代码。使用 prism 解析，经 HIR、单一 SSA 形式 IR 后交由各后端。它坚持与 Ruby 输出逐字节一致，无法保证时拒绝编译并给出行号。要求 Ruby 4.0+，gem 无外部依赖；运行产物支持 Apple Silicon macOS 14+、aarch64/x86_64 Linux（musl 静态、glibc 动态，部分为实验性），任意主机均可构建 macOS 二进制与 wasm。支持 Ruby 标准库、纯 Ruby gem，并可用 --native-ext 通过自身实现的 C API 运行 C 扩展（已在 nokogiri、puma 等 28 个 gem 上测试）。因内置完整运行时，二进制体积达数十兆。性能方面，基准测试中几何平均快于 Ruby 与 YJIT 且启动更快，但大数算术与正则较慢。项目处于 pre-1.0，命令行与环境变量可能变动，采用 MIT 许可。

---

## 24. 伦纳德·伯恩斯坦——什么是旋律？［视频］

**原文标题**: Leonard Bernstein – What is a Melody? [video]

**原文链接**: [https://www.youtube.com/watch?v=rytQgMhjh5I](https://www.youtube.com/watch?v=rytQgMhjh5I)

摘要：该页面源自一段名为《伯恩斯坦：什么是旋律？》的视频，主题涉及这位美国指挥家、作曲家兼音乐教育家对“旋律”这一概念的讲解与解读。但本次抓取的正文内容并未包含视频的实际讲解文字或字幕，而几乎全部为 YouTube 站点的页脚与通用信息：包括“条款、隐私权、其他、关于、新闻、版权、联系我们”等导航链接，以及“创作者、广告、开发者、政策与安全、YouTube 的运作方式、测试新功能”等板块条目。版权信息显示 © 2026 Google LLC，署名为 Sundar Pichai，地址为美国加州山景城 Amphitheatre 大道1600号（1600 Amphitheatre Parkway, Mountain View, CA 94043, USA），并附有客服电话（0807-882-594，免费）、支持邮箱 yt-support-solutions-kr@google.com、由 Google LLC 托管及商业信息、举报非法拍摄内容等入口。此外还有一段免责声明：创作者在 YouTube 上展示、标注或推荐的产品由相应商家销售，须遵守商家的条款与条件；YouTube 本身不销售这些产品，亦不对其承担责任。因此，无法据此内容总结伯恩斯坦关于旋律的具体观点。

---

## 25. 可与真实调制解调器互联的 V.92 软调制解调器，以及 BBS 电子公告板系统

**原文标题**: A V.92 software modem that connects to real modems, plus the BBS

**原文链接**: [https://github.com/D-Modem](https://github.com/D-Modem)

摘要：D-Modem 是一套开源 V.92 软调制解调器项目，可通过 SIP 与 VoIP 让拨号调制解调器、终端和老式计算机接入现代电话网络，目标是兼容尽可能多的标准、外置调制解调器与主机。项目包含：核心软调制解调器（C++ 编写的 dmodemd、libdmodem 及 Asterisk、FreeSWITCH、ARI 模块）；面向 Android 与 iOS 的应用；用纯 Go 重写的 dmodem-go（支持 V.92、V.90、V.34、V.32bis 与传真，D-PBX 使用它）；Windows、macOS、Linux、Haiku 桌面客户端；适用于 Windows 95 至 XP 并模拟标准串口的驱动；以及 pico-serial（RP2040 串口适配器与电话线 USB 设备）等开源硬件。电话系统方面有 D-PBX（面向调制解调器、传真、拨号接入与公告板的电话系统）和为 Alpine Linux 打包的 DAHDI 驱动工具。面向呼叫者的服务包括 dmodem-login 登录与 LDAP 服务、支持 telnet/SSH/TN3270 与拨号用户的 BBS、让旧浏览器访问现代网站的 HTTP 代理 WebOne-go、电话报时钟及 NIST 的 ACTS 时间服务。测试工具含 modem-emu、courier-emu（以软件运行旧调制解调器固件）、旧调制解调器固件存档与 modem-test-runner。另有 go-ibmterm、retrossl、re 等库。多数仓库采用 AGPL-3.0-only 许可，或需商业授权。

---

## 26. Ladybird 2026.52.0（alpha）发布：改进密码管理等功能

**原文标题**: Ladybird 2026.52.0 (alpha); password manager improvements, among others

**原文链接**: [https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0](https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0)

摘要：Ladybird 浏览器发布 2026.52.0（alpha）版本，由 Jelle Raaijmakers 签署，可在 macOS 自动更新、Linux 通过包管理器更新或从官网下载。扩展方面新增侧边栏（可调整大小、切换标签页保持打开）、私有窗口运行权限（默认关闭）、原生消息通信、命令快捷键、替换新标签页与账号登录，并支持安装签名被拒的旧版 AMD 扩展，Bitwarden 自动填充以列表形式呈现。界面方面新增 HTTP 认证的账号密码提示框、datalist 输入联想、about:bookmarks 多选管理、地址栏补全与本地设备识别、国际化域名显示、大图的窗口/原始尺寸切换及新图标。兼容性上支持加入 Microsoft Teams 通话、SVG 标记与动画、shape-outside 环绕、CSS ident() 与 random-item() 等，并修复 ESPN、Yahoo、Google Store、GitLab 等站点问题。性能改进包括 JS 内存分步回收（Speedometer 3 提升约 3%）、连接复用、Linux 标签页更省内存、移除备用进程节省约 15MB。稳定性修复涉及视频冻结、Linux 启动崩溃、ARM 设备、macOS 图形进程、WebGL 等。Linux/macOS 改进含 arm64 兼容树莓派 3/4、跟随桌面主题、彩色 emoji、Flatpak 缩小约 115MB、macOS 辅助功能文本编辑。安全隐私方面修复会话 Cookie 清理、blob: URL 越权、沙箱页面 Cookie 变更与 CSP 预取覆盖。

---

## 27. 受 Matt Parker 启发的 1000 灯可编程立体圣诞树

**原文标题**: A programmable 3D Christmas tree with 1000 lights inspired by Matt Parker

**原文链接**: [https://progklub.si/news/programmable-christmas-tree/](https://progklub.si/news/programmable-christmas-tree/)

摘要：卢布尔雅那大学数学与物理学院编程俱乐部受 Matt Parker 可编程圣诞树启发，自行搭建了类似装置，如今已连续四年装饰。圣诞树共有 1000 颗可独立寻址的 WS2811 RGB 灯珠。团队仿照 Parker 的做法，编写让每颗灯以二进制输出自身编号的图案，从八个角度录制该图案，从而精确计算出各灯珠的三维坐标。

项目进一步扩展：支持语言无关的动画（图案）编写，甚至交互式图案。每个图案被打包为 Docker 镜像，程序从 CSV 读取三维坐标并向标准输出打印各灯颜色；运行在树莓派 5 上的控制器依次执行图案、解析输出并驱动灯珠。项目还配有网站，列出全部图案并实时模拟树的效果；此外搭建了展示实时模拟画面的自定义 Minecraft 服务器，并为多数组件接入 Prometheus 监控。

为降低门槛，团队开发了基于微软 MakeCode（PXT）框架的类 Scratch 可视化工具 Jelkly，以及可在浏览器中通过 Pyodide 运行 Python 的编辑器 Jelkonda。项目曾在卢布尔雅那一所高中指导初学者创作图案，并收到斯洛文尼亚小学的参赛作品。全部组件的源码已开源在 GitHub 上。

---

## 28. Show HN：Microsprite——支持 Godot/Phaser 导出与 MCP 的像素画编辑器

**原文标题**: Show HN: Microsprite – Pixel art editor with Godot/Phaser export and MCP

**原文链接**: [https://microsprite.com/](https://microsprite.com/)

摘要：本文是一条 Show HN 帖子的介绍，作者展示了名为 Microsprite 的像素画（像素艺术）编辑工具。该编辑器的核心功能包括画笔、抖动（dithering）处理、镜像绘制、填充、几何形状绘制、重新着色以及区域选择等常用像素画绘制工具。其亮点在于两方面：一是可直接导出到 Godot 与 Phaser 等游戏引擎或框架，便于开发者将像素素材快速投入游戏项目开发；二是接入 MCP（Model Context Protocol），意味着可与 AI 模型或智能代理协作，让 AI 参与或驱动像素图形的生成与编辑。整体定位为面向游戏开发者与像素艺术爱好者的轻量级创作工具。

---

## 29. Coinbase遭窃逾8000万美元，公司资金被利用漏洞盗走

**原文标题**: Coinbase Hack – $80M+ Stolen

**原文链接**: [https://crypto.news/coinbase-confirms-corporate-funds-theft/](https://crypto.news/coinbase-confirms-corporate-funds-theft/)

摘要：Coinbase确认，有人利用其交易平台漏洞盗走公司资金，客户资产未受影响。12月25日公司在X上表示，未发生系统或账户入侵，仅少量公司现金因平台漏洞被取走，漏洞已修复，正追查责任人并追讨资金。此前监测显示，数小时内近8000万美元资产被提出，主要为USDC及少量cbBTC，随后兑换成约3.8万枚ETH（当时价值6100万美元）和1870万DAI；Coinbase未确认该金额，仅称是公司现金的一小部分，也未说明全部提款是否与漏洞有关，未披露漏洞所在功能及存在时长。文件显示，截至2026年9月30日公司持有86亿美元现金及等价物，客户托管资金44.6亿美元，代客持有数字资产与稳定币3766.5亿美元。Coinbase称超99%客户资产存于冷存储，并可下线签名密钥暂停转账。此前12月18日，公司曾就身份验证供应商AU10TIX数据泄露通知受影响客户；首席安全官称92%比特币已获抗量子攻击保护。

---

## 30. Open-source AI backers are organizing for a Washington fight

**原文标题**: Open-source AI backers are organizing for a Washington fight

**原文链接**: [https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)

文章之前已经处理过

---

