# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-03.md)

*最后自动更新时间: 2026-12-03 04:54:45*
## 1. NSA建议立即过渡至后量子密码学

**原文标题**: NSA advises immediate transition to post-quantum cryptography

**原文链接**: [https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

无法访问该文章链接

---

## 2. 琥珀之眼：接近顶级水平的杀戮尖塔AI引擎

**原文标题**: Amber Eye: a Slay the Spire engine approaching top-level play

**原文链接**: [https://8e9f.github.io/amber_eye/](https://8e9f.github.io/amber_eye/)

摘要：Amber Eye是一款采用AlphaZero式训练方法的《杀戮尖塔》AI引擎，专攻铁甲战士A20H难度。神经网络几乎不预设游戏知识，仅通过自我对弈和结果反馈学习，在台式机上训练约一个月、共进行1380万局。在100局评测中，AI胜90局并创下19连胜，接近人类顶尖玩家水平。其搜索预算为每步约26.2万个局面（每局耗时30–60分钟），且不使用种子或随机数状态，仅接收可见信息。AI的宏观策略突出，偏好以Exhaust为核心的循环卡组（如锤击、嘲讽、怒击），灵活运用Havoc、Sever Soul等卡牌，敢于在前期贪心拿取Dark Embrace或The Abacus等高风险选项；但微观操作较差，常浪费药水或血量。文章还公布了基于约4.3万局自对弈数据生成的卡牌、遗物、药水及商店物品评级：三本之书和Pocketwatch价值最高，Pyramid为全局最高价值选择，Boss交换整体偏负面；Fairy Potion因AI不善管理可饮用药水而被评为最佳药水。作者认为其打法虽细节违和，但核心思路与人类高手一致，值得进一步研究。

---

## 3. NSA后量子密码紧急建议解读

**原文标题**: What to Make of the NSA Advisory

**原文链接**: [https://words.filippo.io/nsa-advisory/](https://words.filippo.io/nsa-advisory/)

2026年12月，美国国家安全局（NSA）发布紧急通告，要求立即加速向量子安全密码（PQC）过渡，远超原定时间表。文章核心要点：256位椭圆曲线（P-256、X25519/Ed25519等）很可能已被攻破或远弱于预期；RSA-3072和P-384可作临时替代，但仅为权宜之计；ML-DSA与ML-KEM安全可用，应尽快全面部署。威胁源自前沿AI公司向美国政府披露的经典算法攻击，并非量子计算突破，但"先收集、后解密"威胁已迫在眉睫，密钥交换与身份认证环节均受波及。具体行动建议：立即将TLS连接迁移至X25519MLKEM768混合密钥交换；私有PKI根证书升级至ML-DSA，若暂不可行则用RSA-3072或P-384；同步更新WebPKI证书及ACME栈；升级OpenSSH至10.6并轮换至ssh-mldsa44-ed25519密钥。文章强调，尽管当前攻击尚需大量算力、暂未大规模爆发，但威胁窗口正在收窄，安全从业者应将后量子迁移列为加密领域最高优先级。

---

## 4. 苹果官网首页致敬沃伦·巴菲特

**原文标题**: Apple honors Warren Buffett on their homepage

**原文链接**: [https://www.apple.com](https://www.apple.com)

苹果在其官网首页设立了纪念页面，向著名投资家沃伦·巴菲特致敬。页面标注其生卒年份为1930至2026年，并配有一段巴菲特的经典语录："当你以任何数千种方式帮助别人时，你就是在帮助世界。善良毫不费力，却无价无比。"这段话语集中体现了巴菲特一生倡导的善良、利他与回馈社会的价值观。作为全球最具影响力的投资者之一，巴菲特不仅以"奥马哈先知"的 investment 智慧闻名，更以巨额慈善捐赠和朴实的人生哲学深受尊敬。苹果选择在其标志性的官网首页展示这一纪念内容，既是科技界对这位传奇人物的致敬，也折射出巴菲特离世后社会各界广泛而深切的悼念之情。整个页面设计简洁庄重，以名言传递其精神遗产，彰显了超越商业领域的人文关怀。

---

## 5. 自由职业网页开发的终结

**原文标题**: The end of freelance web development

**原文链接**: [https://marcarea.com/weblog/2026/11/04/ai-and-me](https://marcarea.com/weblog/2026/11/04/ai-and-me)

摘要：一位拥有17年经验的自由职业开发者宣布将关闭网页开发业务。在LLM时代，客户以极低成本即可通过AI获得更优结果，传统开发服务已难以为继；当下所谓"管理编码代理"实为逐行审查AI产出的微观管理，在编码问题被真正解决之前，懂编程仍是校验AI输出的关键优势。作者正面临职业转型，却也前所未有地享受用AI创造的乐趣：借助LLM加速日语学习，涵盖语法解析、写作润色与翻译；仅用数天便通过Claude Code完成日语-法语macOS词典及经典法语文库《Le Petit Robert》2011版的移植，包括二进制文件逆向工程与音频发音恢复，效率远超以往数周的工作量；还搭建了从日语视频中分离人声、生成字幕并翻译为法语的完整工作流。尽管前途未卜，作者却感到从未如此享受技术探索与创造的过程。

---

## 6. Truss：面向 AI 代理编程的编程语言

**原文标题**: Truss: A programming language optimized for agent-written software

**原文链接**: [https://github.com/finiteloop/truss](https://github.com/finiteloop/truss)

Truss 是由 Bret Taylor 发起的一种原型编程语言，专为 AI 代理编写软件而设计。其核心理念将优化方向从"人类编写便利"转向"人类验证与程序正确性"，以一次性 token 开销换取软件持久的可靠性、安全性与性能。Truss 的原子单元是"合同（contract）"，声明数据结构、函数及其经形式化验证的行为；"提供者（provider）"实现合同并附带证明（proof），编译器在链接时复用包作者已生成的证明，无需重复验证，使形式化验证可随大型代码库扩展。文章以替换数组元素为例，演示了合同声明、提供者实现与证明生成的完整流程；标准库涵盖排序、SHA-256、HTTP 解析、ZIP 解包、JSON 字符串、CRC-32 等合同示例。编译器 truss 提供 lock、build、proof、test、format 等命令，支持类型检查、原生编译、证明生成与回放。Taylor 认为 AI 时代将重写大部分现有软件，Truss 正是迈向"可证明正确、可验证安全、极致性能"愿景的起点。

---

## 7. Zig 语言改进浮点数解析器/格式化器

**原文标题**: Zig gets improved float parser/formatter

**原文链接**: [https://codeberg.org/ziglang/zig/pulls/37793](https://codeberg.org/ziglang/zig/pulls/37793)

无法访问该文章链接

---

## 8. 亚分钟级持续集成

**原文标题**: Subminute CI

**原文链接**: [https://engineering.moab.com/posts/subminute-ci/](https://engineering.moab.com/posts/subminute-ci/)

Moab 为设备行业企业提供 ERP 系统，代码库含数百万行。某周末，团队将代码迁移至 monorepo，将 CI 中位时间压至一分钟以内，同时测试量显著增加——此前在 GitHub Actions 上运行同一套测试曾超时三小时。

文章围绕并行化、缓存、硬件、消除四大主题展开。并行化：冻结应用后 fork 进程匹配 vCPU 数，按历史执行时间分配测试，最小化 workflow 步骤间依赖。缓存：持久化存储卷保存 git 镜像、Docker 镜像与数据库快照，避免重复构建及 DDL 操作。硬件：选用 16 vCPU runner，启动仅 8–12 秒，实测优于单台 32 vCPU。消除：采用惰性导入、跳过无关检查、以 uv/ruff/bun 等极速工具替代旧工具、原生 fork 取代 xdist、清理操作移出关键路径、迁移压缩等。

团队借助 LLM 发现诸多优化点，但坚持每次运行全部单元测试，不做基于 PR 变更的增量筛选，以保障作为客户财务数据源的绝对正确性。作者认为，CI 时间是检验团队技术理解深度与协作对齐的最佳代理指标。

---

## 9. 英伟达联手SpaceX，将数据中心送上太空

**原文标题**: Nvidia Partners with SpaceX to Launch Datacenters into Space

**原文链接**: [https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)

摘要：原文正文仅显示"Are we human?"人机验证提示，未包含实际新闻内容，无法提取具体细节。依据标题推测，该报道涉及英伟达（Nvidia）与SpaceX就太空数据中心项目展开合作，背景可能是地面数据中心面临能源消耗、散热瓶颈及用地限制等挑战，双方拟借助SpaceX的火箭发射与太空基础设施能力，将高性能计算设备部署于近地轨道或更高轨道，以利用太空近乎无限的太阳能与真空散热环境。但因原文缺乏正文，合作的具体范围、技术路线、发射时间表及投资规模等关键信息均无法确认。

---

## 10. AI落地，本质是组织设计问题

**原文标题**: AI Adoption Is an Org Design Problem

**原文链接**: [https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem](https://cottageindustry.ai/p/ai-adoption-is-an-org-design-problem)

AI在企业中的落地常因强行推行而引发冲突——Proton CEO公开斥责AI怀疑者、Meta的AI用量排行榜反转、高盛禁用AI编码工具，折射出企业将AI融入现有体系的普遍困境。作者指出，失败根源并非技术本身，而是旧组织结构与AI所解锁的新能力之间的不匹配；在强调个人能动性的软件公司中，自上而下的强制合规必然遭遇抵触。作者以云计算转型为鉴：Netflix、Capital One历经数年才完成迁移，期间DevOps、SRE等新职能逐步涌现，组织结构随之重构，技术与组织共同演化。AI落地亦需如此。具体路径借鉴"绞杀榕"模式与Will Larson的系统性变革理论：先在局部团队试点AI原生工作模式，允许试错迭代，验证对交付的实际影响；再逐步扩展，同时持续评估瓶颈转移、团队拆分或合并等调整。激励应从"使用量"转向"业务产出"。鉴于AI能力迭代极快，组织设计不应追求终局，而应视为动态演化的有机体，保持灵活重组能力。AI落地归根结底是白板上画框连线、小步快跑的经典组织设计问题。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 2 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 3 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 4 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 5 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 6 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 7 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 8 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 9 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 10 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 11 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 12 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 13 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 14 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 15 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 16 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 17 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 18 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 19 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 20 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 21 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 22 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 23 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 24 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 25 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 26 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 27 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 28 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 29 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 30 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 31 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 32 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 33 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 34 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 35 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 36 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 37 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 38 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 39 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 40 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 41 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 42 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 43 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 44 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 45 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 46 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 47 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 48 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 49 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 50 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 51 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 52 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 53 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 54 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 55 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 56 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 57 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 58 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 59 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 60 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 61 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 62 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 63 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 64 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 65 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 66 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 67 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 68 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 69 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 70 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 71 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 72 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 73 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 74 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 75 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 76 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 77 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 78 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 79 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 80 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 81 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 82 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 83 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 84 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 85 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 86 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 87 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 88 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 89 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 90 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 91 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 92 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 93 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 94 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 95 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 96 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 97 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 98 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 99 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 100 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 101 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 102 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 103 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 104 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 105 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 106 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 107 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 108 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 109 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 110 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 111 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 112 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 113 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 114 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 115 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 116 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 117 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 118 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 119 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 120 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 121 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 122 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 123 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 124 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 125 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 126 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 127 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 128 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 129 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 130 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 131 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 132 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 133 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 134 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 135 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 136 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 137 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 138 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 139 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 140 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 141 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 142 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 143 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 144 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 145 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 146 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 147 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 148 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 149 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 150 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 151 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 152 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 153 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 154 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 155 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 156 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 157 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 158 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 159 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 160 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 161 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 162 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 163 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 164 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 165 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 166 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 167 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 168 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 169 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 170 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 171 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 172 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 173 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 174 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 175 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 176 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 177 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 178 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 179 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 180 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 181 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 182 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 183 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 184 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 185 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 186 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 187 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 188 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 189 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 190 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 191 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 192 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 193 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 194 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 195 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 196 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 197 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 198 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 199 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 200 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 201 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 202 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 203 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 204 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 205 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 206 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 207 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 208 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 209 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 210 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 211 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 212 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 213 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 214 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 215 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 216 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 217 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 218 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 219 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 220 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 221 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 222 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 223 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 224 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 225 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 226 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 227 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 228 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 229 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 230 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 231 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 232 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 233 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 234 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 235 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 236 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 237 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 238 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 239 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 240 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 241 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 242 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 243 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 244 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 245 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 246 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 247 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 248 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 249 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 250 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 251 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 252 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 253 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 254 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 255 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 256 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 257 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 258 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 259 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 260 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 261 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 262 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 263 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 264 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 265 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 266 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 267 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 268 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 269 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 270 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 271 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 272 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 273 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 274 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 275 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 276 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 277 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 278 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 279 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 280 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 281 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 282 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 283 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 284 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 285 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 286 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 287 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 288 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 289 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 290 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 291 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 292 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 293 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 294 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 295 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 296 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 297 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 298 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 299 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 300 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 301 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 302 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 303 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 304 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 305 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 306 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 307 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 308 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 309 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 310 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 311 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 312 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 313 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 314 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 315 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 316 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 317 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 318 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 319 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 320 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 321 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 322 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 323 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 324 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 325 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 326 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 327 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 328 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 329 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 330 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 331 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 332 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 333 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 334 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 335 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 336 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 337 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 338 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 339 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 340 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 341 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 342 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 343 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 344 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 345 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 346 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 347 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 348 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 349 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 350 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 351 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 352 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 353 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 354 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 355 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 356 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 357 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 358 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 359 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 360 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 361 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 362 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 363 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 364 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 365 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 366 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 367 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 368 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 369 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 370 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 371 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 372 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 373 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 374 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 375 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 376 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 377 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 378 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 379 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 380 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 381 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 382 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 383 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 384 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 385 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 386 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 387 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 388 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 389 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 390 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 391 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 392 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 393 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 394 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 395 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 396 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 397 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 398 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 399 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 400 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 401 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 402 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 403 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 404 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 405 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 406 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 407 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 408 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 409 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 410 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 411 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 412 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 413 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 414 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 415 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 416 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 417 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 418 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 419 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 420 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 421 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 422 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 423 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 424 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 425 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 426 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 427 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 428 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 429 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 430 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 431 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 432 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 433 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 434 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 435 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 436 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 437 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 438 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 439 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 440 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 441 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 442 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 443 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 444 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 445 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 446 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 447 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 448 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 449 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 450 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 451 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 452 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 453 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 454 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 455 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 456 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 457 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 458 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 459 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 460 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 461 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 462 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 463 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 464 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 465 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 466 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 467 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 468 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 469 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 470 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 471 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 472 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 473 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 474 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 475 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 476 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 477 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 478 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 479 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 480 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 481 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 482 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 483 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 484 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 485 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 486 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 487 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 488 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 489 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 490 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 491 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 492 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 493 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 494 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 495 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 496 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 497 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 498 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 499 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 500 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 501 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 502 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 503 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 504 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 505 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 506 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 507 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 508 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 509 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 510 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 511 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 512 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 513 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 514 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 515 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 516 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 517 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 518 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 519 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 520 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 521 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 522 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 523 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 524 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 525 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 526 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 527 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 528 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 529 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 530 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 531 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 532 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 533 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 534 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 535 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 536 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 537 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 538 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 539 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 540 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 541 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 542 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 543 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 544 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 545 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 546 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 547 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 548 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 549 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 550 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 551 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 552 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 553 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 554 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 555 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 556 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 557 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 558 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 559 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 560 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 561 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 562 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 563 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 564 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 565 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 566 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 567 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 568 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 569 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 570 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 571 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 572 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 573 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 574 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 575 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 576 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 577 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 578 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 579 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 580 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 581 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 582 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 583 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 584 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 585 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 586 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 587 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 588 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 589 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 590 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 591 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 592 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 593 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 594 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 595 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 596 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 597 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 598 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 599 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 600 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 601 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 602 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 603 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 604 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 605 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 606 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 607 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 608 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 609 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 610 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 611 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 612 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 613 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 614 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 615 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 616 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 617 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 618 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 619 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
