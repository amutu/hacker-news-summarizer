# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-23.md)

*最后自动更新时间: 2026-12-23 06:42:18*
## 1. 星舰成功“捕获”回收

**原文标题**: Starship Caught

**原文链接**: [https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt)

摘要：12月22日，SpaceX在得州星舰基地（Starbase）用发射塔机械臂“筷子”成功接住星舰上面级Ship 43，此前一天（提前于计划）发射的超重型助推器已被同一套机械臂捕获，从而完成人类首次轨道火箭整体回收，被称为“火箭学的圣杯”。第16次试飞历时22.5小时，飞行14圈后实施10秒单台猛禽发动机离轨制动，再入速度约2.6万公里/小时，隔热瓦近1.9万片仅损失2片。任务中星舰部署了24颗星链V3卫星，其中3颗携带相机记录热盾状态。飞行中曾在7小时和20小时节点进行状态检查，因系统正常而放弃提前溅落太平洋的备选方案。马斯克称“今日是轨道火箭首次整体回收”，强调可复用性是实现多行星生存的根本突破，两飞行器状态良好将复飞；NASA局长艾萨克曼也发文祝贺，并称其已在现场见证发射与回收。团队表示将继续直播跟进并结束本次报道。（约350字）

---

## 2. OpenRouter 推出“已验证零数据保留”（Verified ZDR）

**原文标题**: OpenRouter Introduces "Verified ZDR"

**原文链接**: [https://openrouter.ai/blog/announcements/verified-zdr/](https://openrouter.ai/blog/announcements/verified-zdr/)

OpenRouter 推出更高层级的“已验证 ZDR”，首日覆盖 127 个模型。标准 ZDR 仅凭供应商合同承诺，但请求经负载均衡、网关、代理、推理引擎与监控链路时，日志、调试模式、崩溃转储、缓存或镜像都可能意外留存数据。加入方式：按季度接受独立审计（Modal 为首家）；大型云与第一方实验室（如 Google Vertex、Amazon Bedrock、OpenAI）可通过 Stripe 供应商安全评估。所有入选者还须接受 OpenRouter 持续的 canary 与指纹测试并公开安全信息。审计规则：仅由 OpenRouter 认可的安全公司执行，供应商直接付费，报告同步直送 OpenRouter，审计方须披露 24 个月内其他付费关系，每季度复审；OpenRouter 不收费，身份不可购买。ZDR 定义要求数据不写入持久存储、日志与遥测，内存缓存仅限请求生命周期，不用于训练或人工审查，例外须注明留存期。审计通过源码审查、端到端数据流映射、配置与云环境核查及证据取证逐项评级。端点将显示徽章、审计日期与公开摘要，用户可在隐私设置开启“仅 Verified ZDR”，企业管理员可全局强制。

---

## 3. Mistral Discovery：让科学家掌握前沿AI

**原文标题**: Mistral Discovery: Frontier AI in the hands of scientists

**原文链接**: [https://mistral.ai/news/mistral-discovery/](https://mistral.ai/news/mistral-discovery/)

Mistral AI 宣布成立专注科学发现的 Mistral Discovery 团队，汇聚领域科学家、AI 研究员与工程师，以贝尔实验室精神攻关基础难题，主张“科学主权”，用开放可复现的前沿模型打破少数企业对科研工具的垄断；团队已运作数月、约十余人，未来将大幅扩张。其理念有三：一是打造超越简单自动化的“新计算仪器”，为量子物质、分子与材料构建物理感知的模拟方法，服务清洁能源、化学工程与药物发现；二是让前沿推理平民化，Mistral 5 Flash 与 Nano 在 CritPt、RiemannBench 等榜单领先开源模型并超越 Claude Fable 5.1，体积仅为 Kimi K3.1 的七分之一，Nano 在笔记本上花不到3美元解出四道 Erdős 问题，IMO 满分42分而成本不足1美元（Claude 为51美元），Putnam 12题答对11题；三是坚持开放，公开方法、数据集与思维链，并与 CNRS、INRIA 共建开放数学数据集。团队还与 CERN、ASML、三星及巴黎综合理工合作，涵盖 LHC 碰撞模拟、流场预测与汽车碰撞模型 Crashtral，现正招募各学科科学家与 AI 研究者。

---

## 4. Blood —— 一门编程语言

**原文标题**: Blood – Programming Language

**原文链接**: [https://github.com/anomalyco/blood](https://github.com/anomalyco/blood)

摘要：Blood 是一门自称"极快"的系统级编程语言，可编译为本地代码与 WebAssembly，主打增量检查、易测试、内存安全、结构化并发、编译期代码生成与丰富的内置库。其 blood check 可复用先前结果，blood test 会跳过结果未变的测试，在自身 360 万行代码中检查单行改动约需 0.2 秒。函数通过声明所用服务（如文件系统、时钟）便于测试替换，并支持属性测试（自动生成输入并缩小失败用例）、模型检查（verify 库）与确定性任务竞态测试（race）。内存安全由编译期所有权检查保证，无垃圾回收、无生命周期参数，但官方提醒其仍处早期 pre-alpha，所有权检查存在缺口、加密与 TLS 未经审计，1.0 前不保证兼容，勿用于生产环境。安装支持 macOS 15+（Apple Silicon）、Linux x86_64/arm64 及实验性 Windows，需 glibc 2.27+、Clang 16+ 等；可通过 install.sh 或 coding agent 配置。内置库涵盖原生 UI（64 行即可实现开关与按钮应用）、SQL（bsqlite、PostgreSQL）、HTTP 与 JSON（@derive 生成路由与客户端）、压缩归档、正则、图像音频等。仓库含示例、应用、标准库、自托管编译器与 Wasm 基准（比 Rust 版小 25%–27%）。采用 MIT 许可，接受 issue 但不接收外部 PR。

---

## 5. 纽约州州长否决威胁开放网络的对法案

**原文标题**: New York governor vetoes threat to the open web

**原文链接**: [https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web](https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web)

摘要：纽约州《隐蔽爬虫保护法》要求自动化工具在抓取公共网页信息时披露使用者身份与目的，该法案已被州长凯西·霍楚尔否决，电子前哨基金会（EFF）对此表示赞赏。EFF与另外17家民权组织曾联名致信州长，指出该法案威胁数字隐私、破坏互联网基础架构，并将扼杀其本欲保护的独立新闻业。所谓"隐蔽爬虫"即抓取公开信息的自动化工具，虽常被与人工智能挂钩，但研究者、记者、网络安全人员乃至EFF等隐私倡导者都依赖匿名爬虫开展公共利益工作。此类法案远超AI范畴，无法真正应对AI网页抓取的技术或潜在危害，却使出版方有权否决合法的公共访问，连安全专家、研究者、异见人士等一律封锁，损害开放自由的互联网。EFF感谢霍楚尔州长的决定，并将继续推动精准针对AI抓取危害、同时不损害言论自由与开放网络的解决方案。

---

## 6. 谷歌让Gemini重回前沿阵营

**原文标题**: Google got Gemini back to the frontier

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

摘要：谷歌DeepMind副总裁、负责Gemini后期训练（post-training）的Melvin Johnson在访谈中回顾了团队如何重回前沿。他坦言一年前虽Gemini 3表现强劲，但在智能体编码兴起时出现短板，团队因此重建编码与智能体数据、后训练配方与评测体系；通过Flash 3.5至3.8小模型快速迭代，并行推进迄今最大规模预训练，加上强化学习成果与十年自研TPU及服务优化，多条技术线同时收敛，带来Argon、Carbon、Hydrogen、Neon再到Titanium与Helium的密集发布，AI Ultra付费订阅翻倍、Gemini应用使用量创新高。团队把模型行为视为工程学科，从意图、执行、交互、交付衡量智能体，减少“服务不足”与“越界”，Neon较Carbon分别下降43%与13%。超10万名谷歌工程师转向智能体优先工作流，每日盲测反馈直接转化为训练任务。新模型Helium主打“每token智能”与智能体纪律：默认思考档位智能持平Hydrogen但输出token减少40%以上，内部编码测试成本降低20%—30%，开发者撤销其修改的频率减少40%，可作为Neon的并行子智能体，并已成为Gemini应用智能体默认模型。安全方面，Neon在智能体安全套件上错位行为率仅0.09%，诚实评测通过率99.2%；Helium错位行为低于千分之一，编码走捷径比例降至1.2%。配套措施包括沙箱与权限边界、实时拦截提示注入、错位监控，且不惩罚思维链内容、不针对监控优化，保持推理透明。关于递归自我改进，Johnson强调研发始终在人类监督下运行，并受前沿安全框架约束。

---

## 7. 我不同意受AI公司统治

**原文标题**: I do not consent to be governed by AI corporations

**原文链接**: [https://humanparadox.org/i-do-not-consent-to-be-governed-by-ai-corporations/](https://humanparadox.org/i-do-not-consent-to-be-governed-by-ai-corporations/)

作者公开声明：不同意由AI公司（Anthropic、OpenAI、Google等）来治理。他指出近期AI话题热度飙升，开源小模型大量涌现，但关于未来的叙事却把大多数人排除在外。Anthropic上市后的估值只有靠所有人依附其平台才能兑现；其目标是全面捕获价值，并由它决定谁被“赐福”。作者认为政府的权威只来自被治理者的同意；既然这些公司自称掌握超级智能与经济权力、实际上已取代政府，那就撤回同意。他以转基因为例：技术上足以终结饥饿，却因企业逐利与舆论两极化而失败，中间路线成了孤立的立场；如今AI正被刻意推入同样的对立。他判断实验室以“安全”为名的克制，实则是在为垄断资源与能力找借口。他承诺个人不再使用封闭的商业AI，但脱离主流生态将越来越难，因此主张在图书馆等公共场所部署本地开源模型算力（如DGX Spark集群），并呼吁建立类似FSF或EFF的开放AI组织，欢迎他人联系与提出建议。结尾强调：对方的权威来自你的同意，不要同意。

---

## 8. Apple Silicon M1–M6 上的 Linux

**原文标题**: Linux on Apple Silicon M1-M6

**原文链接**: [https://aurorasilicon.org/](https://aurorasilicon.org/)

摘要：Aurora 项目致力于把 Linux 带到 Apple Silicon 芯片的 Mac 上，为多个发行版制作安装器，并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 等硬件正常工作。2026 年 12 月 22 日，项目发布 Aurora Beta，支持从 M1 到 M6 的 Apple Silicon Mac 及 MacBook Neo。最新支持设备为 MacBook Neo（A18 Pro），安装器已通过测试，31 项功能可用、3 项部分可用，包括显示、GPU、Vulkan 1.4、Touch ID、音频、摄像头、Wi-Fi 和蓝牙。旗舰发行版为与官方合作打造的 Omarchy；同时 Aurora 安装器还支持 Fedora、Arch Linux ARM、Debian 和 NixOS，可搭配 KDE Plasma、GNOME 或极简 shell，另提供基于 Ubuntu 的版本（GNOME 或极简 shell）。此外，团队正在开发让 Windows 直接启动运行于 Apple Silicon Mac 所需驱动，相关功能即将推出。项目还提供社区渠道，供用户关注动态、参与交流。

---

## 9. 美国国家科学基金会希望加速博士培养

**原文标题**: The NSF wants to fast-track PhDs

**原文链接**: [https://cen.acs.org/education/graduate-education/nsf-fast-track-phd-stem/104/web/2026/12](https://cen.acs.org/education/graduate-education/nsf-fast-track-phd-stem/104/web/2026/12)

摘要：12月7日，美国国家科学基金会（NSF）宣布推出试点计划，大幅缩短科研人才培养时间。该“加速学士至博士”（AccelPhD）项目鼓励高校探索新的培养路径，使STEM（科学、技术、工程、数学）专业的学生在6年或更短时间内同时获得学士学位和博士学位。符合特朗普政府STEM研究优先方向的项目受到鼓励，重点领域包括生物技术、量子信息科学、先进制造和半导体技术。作为背景，2025年在美国完成化学博士学位的学生，从本科毕业到取得博士学位的中位时间为6.3年。文章由Ana Georgescu撰写，刊于化学相关媒体“新闻—研究生教育”栏目。

---

## 10. Anthropic 的密码学笔记

**原文标题**: Anthropic's Crypto-Notes

**原文链接**: [https://github.com/anthropics/crypto-notes](https://github.com/anthropics/crypto-notes)

摘要：该仓库收录了与密码学研究相关的粗略笔记和初步构想，属于未经打磨的工作记录。除非另有说明，这些笔记均按“原样”提供，不附带任何形式的担保。发布者表示，公开分享这些尚不成熟的思路，意在推动密码学领域的讨论与交流。仓库明确不接受拉取请求（Pull Request）与问题反馈（Issue），内容不参与协作编辑。在许可方面，仓库内容采用双重许可，使用者可在 MIT 许可证与 CC0 1.0 协议之间自由选择其一；但若某篇笔记中包含第三方材料，例如已发表的测试向量等，则这些第三方内容仍遵循其原有的许可条款，不受上述双重许可的约束。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 2 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 3 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 4 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 5 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 6 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 7 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 8 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 9 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 10 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 11 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 12 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 13 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 14 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 15 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 16 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 17 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 18 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 19 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 20 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 21 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 22 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 23 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 24 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 25 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 26 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 27 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 28 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 29 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 30 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 31 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 32 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 33 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 34 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 35 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 36 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 37 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 38 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 39 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 40 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 41 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 42 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 43 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 44 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 45 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 46 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 47 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 48 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 49 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 50 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 51 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 52 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 53 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 54 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 55 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 56 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 57 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 58 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 59 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 60 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 61 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 62 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 63 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 64 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 65 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 66 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 67 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 68 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 69 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 70 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 71 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 72 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 73 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 74 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 75 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 76 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 77 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 78 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 79 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 80 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 81 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 82 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 83 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 84 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 85 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 86 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 87 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 88 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 89 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 90 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 91 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 92 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 93 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 94 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 95 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 96 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 97 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 98 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 99 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 100 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 101 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 102 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 103 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 104 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 105 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 106 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 107 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 108 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 109 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 110 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 111 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 112 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 113 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 114 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 115 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 116 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 117 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 118 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 119 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 120 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 121 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 122 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 123 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 124 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 125 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 126 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 127 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 128 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 129 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 130 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 131 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 132 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 133 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 134 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 135 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 136 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 137 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 138 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 139 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 140 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 141 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 142 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 143 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 144 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 145 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 146 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 147 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 148 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 149 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 150 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 151 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 152 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 153 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 154 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 155 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 156 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 157 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 158 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 159 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 160 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 161 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 162 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 163 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 164 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 165 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 166 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 167 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 168 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 169 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 170 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 171 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 172 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 173 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 174 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 175 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 176 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 177 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 178 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 179 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 180 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 181 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 182 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 183 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 184 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 185 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 186 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 187 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 188 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 189 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 190 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 191 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 192 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 193 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 194 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 195 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 196 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 197 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 198 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 199 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 200 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 201 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 202 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 203 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 204 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 205 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 206 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 207 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 208 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 209 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 210 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 211 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 212 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 213 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 214 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 215 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 216 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 217 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 218 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 219 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 220 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 221 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 222 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 223 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 224 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 225 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 226 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 227 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 228 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 229 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 230 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 231 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 232 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 233 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 234 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 235 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 236 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 237 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 238 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 239 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 240 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 241 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 242 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 243 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 244 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 245 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 246 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 247 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 248 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 249 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 250 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 251 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 252 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 253 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 254 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 255 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 256 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 257 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 258 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 259 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 260 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 261 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 262 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 263 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 264 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 265 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 266 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 267 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 268 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 269 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 270 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 271 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 272 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 273 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 274 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 275 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 276 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 277 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 278 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 279 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 280 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 281 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 282 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 283 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 284 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 285 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 286 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 287 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 288 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 289 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 290 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 291 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 292 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 293 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 294 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 295 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 296 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 297 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 298 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 299 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 300 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 301 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 302 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 303 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 304 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 305 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 306 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 307 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 308 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 309 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 310 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 311 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 312 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 313 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 314 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 315 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 316 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 317 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 318 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 319 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 320 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 321 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 322 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 323 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 324 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 325 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 326 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 327 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 328 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 329 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 330 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 331 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 332 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 333 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 334 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 335 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 336 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 337 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 338 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 339 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 340 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 341 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 342 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 343 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 344 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 345 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 346 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 347 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 348 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 349 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 350 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 351 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 352 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 353 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 354 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 355 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 356 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 357 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 358 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 359 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 360 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 361 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 362 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 363 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 364 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 365 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 366 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 367 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 368 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 369 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 370 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 371 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 372 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 373 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 374 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 375 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 376 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 377 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 378 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 379 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 380 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 381 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 382 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 383 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 384 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 385 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 386 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 387 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 388 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 389 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 390 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 391 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 392 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 393 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 394 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 395 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 396 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 397 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 398 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 399 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 400 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 401 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 402 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 403 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 404 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 405 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 406 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 407 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 408 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 409 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 410 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 411 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 412 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 413 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 414 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 415 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 416 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 417 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 418 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 419 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 420 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 421 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 422 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 423 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 424 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 425 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 426 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 427 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 428 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 429 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 430 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 431 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 432 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 433 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 434 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 435 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 436 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 437 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 438 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 439 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 440 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 441 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 442 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 443 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 444 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 445 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 446 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 447 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 448 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 449 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 450 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 451 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 452 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 453 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 454 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 455 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 456 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 457 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 458 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 459 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 460 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 461 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 462 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 463 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 464 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 465 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 466 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 467 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 468 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 469 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 470 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 471 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 472 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 473 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 474 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 475 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 476 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 477 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 478 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 479 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 480 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 481 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 482 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 483 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 484 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 485 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 486 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 487 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 488 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 489 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 490 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 491 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 492 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 493 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 494 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 495 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 496 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 497 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 498 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 499 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 500 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 501 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 502 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 503 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 504 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 505 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 506 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 507 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 508 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 509 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 510 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 511 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 512 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 513 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 514 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 515 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 516 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 517 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 518 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 519 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 520 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 521 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 522 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 523 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 524 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 525 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 526 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 527 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 528 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 529 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 530 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 531 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 532 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 533 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 534 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 535 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 536 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 537 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 538 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 539 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 540 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 541 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 542 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 543 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 544 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 545 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 546 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 547 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 548 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 549 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 550 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 551 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 552 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 553 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 554 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 555 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 556 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 557 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 558 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 559 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 560 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 561 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 562 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 563 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 564 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 565 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 566 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 567 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 568 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 569 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 570 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 571 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 572 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 573 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 574 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 575 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 576 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 577 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 578 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 579 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 580 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 581 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 582 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 583 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 584 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 585 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 586 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 587 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 588 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 589 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 590 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 591 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 592 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 593 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 594 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 595 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 596 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 597 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 598 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 599 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 600 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 601 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 602 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 603 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 604 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 605 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 606 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 607 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 608 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 609 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 610 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 611 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 612 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 613 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 614 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 615 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 616 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 617 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 618 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 619 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 620 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 621 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 622 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 623 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 624 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 625 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 626 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 627 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 628 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 629 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 630 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 631 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 632 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 633 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 634 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 635 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 636 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 637 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 638 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 639 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
