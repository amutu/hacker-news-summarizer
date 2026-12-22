# Hacker News 热门文章摘要 (2026-12-23)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 用更少的空间让AI更准确地表示知识

**原文标题**: Making AI represent knowledge more accurately using less space

**原文链接**: [https://arxiv.org/abs/2612.32595](https://arxiv.org/abs/2612.32595)

摘要：该论文（arXiv:2612.32595，Bram Cohen 著，2026年12月19日提交，cs.LG）探讨如何在 hyperbolic（双曲）空间中更高效地嵌入层级结构，如分类体系与词汇数据库。双曲空间的体积随距离呈指数增长，已成为层级嵌入的标准选择；作者不增加模型复杂度，而是从构建与训练方式入手，提出三项关键改动：其一，不再把每个词条放入单一大双曲空间，而是把其向量拆分为多个四维或五维的“小型双曲块”，在参数量相同的情况下效果显著优于单个大空间；其二，对每个小块的方向与模长分别优化，因为二者在双曲几何中作用迥异；其三，用 Brier 分数替代常规对数损失训练概率输出，这一改动与几何无关，在模型较小时可将剩余误差大致减半。在标准 WordNet 基准上，这些方法在同等“每个词条参数量”下超越了已发表的最佳结果：例如每个名词仅用十个数时，其真实祖先的平均排名由 1.46 降至 1.05。作者随论文公开了主要结果的完整代码（含 entailment、hyperlex_score、next_word、ranking 等脚本）。

---

## 12. 我对所有 TLA+ 模型检查器开发者的挑战

**原文标题**: My challenge to everyone making TLA+ model checkers

**原文链接**: [https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers/](https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers/)

摘要：2026 年初 TLA+ 只有 TLC 与 Apalache 两个检查器，年底已增至 22 个，许多宣称提速百倍乃至数千倍。但作者指出：它们靠与 TLC 差分测试保证正确性，因此只能“更快地做 TLC 能做的事”，价值有限。他呼吁开发者拓展可检查特性的边界：一是 \EE 存在量词（隐式细化映射），最有价值也最难，可支持部分细化、封装及在抽象规范上加验证机制；二是弱跟踪算子 -+->，它作用于时序公式，且 F 反复波动时不会“重新激活”；三是实数与实时模块（含 IEEE 754），会令状态空间爆炸；四是 TLC 不支持的正常方程变体，如 <><<A>>_v、带假设的安全性，以及合取项顺序不当就崩溃的情形。此外还有 Andrew 的诉求：检查 ENABLED Next^+ /\ P（需动作复合与递归动作）、校验公平公式是否 machine-closed、单调数据类型、对称集上的活性检查与序数对称。无界 CHOOSE 与无限集量化则几乎无法实现，因为无法用“匹配 TLC”当正确性标准。文末驳斥“模型检查是死路”：Antithesis 用约 1200 美元 token 证明 Raft 模型（160 万状态），若检查只需 0.1 秒，就能做 500 轮“检查—调试—修复”，快速检查也能让规范建模更忠实。

---

## 13. 子宫内膜异位症：一种类似癌症的现象

**原文标题**: Endometriosis: A cancer-like phenomenon

**原文链接**: [https://www.intechopen.com/chapters/1241764](https://www.intechopen.com/chapters/1241764)

子宫内膜异位症约影响10%人群，为慢性炎症性疾病，内膜样组织出现在子宫外盆腔等部位；它与腺肌病虽属良性，却有凋亡减少、增殖活跃、侵袭性、神经血管生成及向邻近或远处播散等类恶性肿瘤特征。深部浸润型病灶（穿透腹膜>5mm）的机制难以仅用Sampson逆行月经学说解释——逆行月经见于90%女性而患病率仅10%，可能与内膜干/祖细胞、体腔上皮及间充质细胞起源和肿瘤样遗传表观改变有关；其高侵袭性源于氧化应激下细胞凋亡减少、增殖增强，以及MMP、激活素介导的侵袭与NGF、VEGF介导的神经血管生成，并可累及消化道、泌尿道乃至肝肺脑，还与抑郁、痴呆、偏头痛等神经精神合并症相关。异位与在位内膜细胞在超微结构、线粒体功能（耗氧率与糖酵解升高）、生长因子表达及遗传学特征上均有差异，但仍不同于癌细胞的染色体异常与遗传不稳定；其关键复发性突变为KRAS、PIK3CA、PPP2R1A、ARID1A。

---

## 14. BookedOS：社区驱动的安卓电子墨水系统体验

**原文标题**: BookedOS: Community Driven Android E-Ink Experience

**原文链接**: [https://bookedos.dev/](https://bookedos.dev/)

摘要：BookedOS 是基于 LineageOS（Android 17 / LineageOS 24）的免费开源系统，专为电子墨水设备打造，首个支持机型为 Boox Go 7，后续将持续增加。它替换原厂固件，自带笔记、阅读器、RSS 阅读器、键盘、电子墨水设置与时钟等应用，并可在全局应用中提供黑白化控制；无需谷歌账号，系统内不含谷歌应用，采用 GNU AGPL v3 许可。

其核心是自研显示引擎：电子墨水屏可快速双色调刷新，也可慢速全灰阶刷新，而原生安卓不会自动选择。BookedOS 引擎为每一次屏幕变化挑选合适的刷新波形，并支持按应用单独设置——手写时实时绘制湿笔迹、抬笔后由笔记应用补交完整笔画；翻页模式在页面停止移动时重绘；键盘只重绘变化区域并描出按下键轮廓；停笔时清除残影。

安装会抹除个人数据，因此安装程序先做整机备份：逐块校验设备校验和并保存至电脑；恢复可将备份（含原厂固件）写回同一设备。系统更新每日经 Wi-Fi 检查，用户自行决定下载安装，也可由电脑更新（1.0.1 及以后版本），更新包与下载均经签名与哈希校验；若新系统连续两次启动失败，第三次将自动回滚。项目免费，可通过 Ko-fi（PayPal）或 GitHub 赞助。

---

## 15. 人工智能对气候的影响比此前认知的更严重

**原文标题**: AI is worse for the climate than previously known

**原文链接**: [https://skepticalscience.com/ai-worse-for-climate.html](https://skepticalscience.com/ai-worse-for-climate.html)

摘要：本页正文实际仅为“气候科学术语表”（Climate Science Glossary）的查询工具界面，并未展开论述人工智能的碳排放或能耗问题。界面提供术语检索框与“查询”按钮，可通过右侧设置面板调节术语自动显示数量（完全关闭），并选择初级、中级、高级三种难度级别；另有“定义显示时长”选项，包括5秒、10秒、20秒、30秒、1分钟及“直到关闭”，无匹配结果时显示“无定义”。页面说明其所有释义均取自《2007年气候变化：自然科学基础》——联合国政府间气候变化专门委员会（IPCC）第四次评估报告第一工作组报告的附件一术语表（第941—954页），剑桥大学出版社出版。该工具的作用是帮助读者在阅读气候相关文章时即时理解专业名词。

---

## 16. 骑行环游纽约

**原文标题**: Bike Around NYC

**原文链接**: [https://bikenyc.netlify.app/](https://bikenyc.netlify.app/)

摘要：这是一份关于“骑行穿越纽约”的线上体验内容。作者邀请读者足不出户，通过互联网“骑自行车”穿行于纽约的街头巷尾，以虚拟骑行的方式游览这座城市。页面同时附有一条浏览提示：如果画面出现内容无法显示、加载异常或“毫无动静”的情况，说明当前使用的浏览器版本过旧，建议更换为近三年内发布或更新的浏览器，以获得正常的显示与交互效果。整体来看，内容篇幅简短，核心信息只有两点：一是提供骑行游览纽约的主题内容，二是提醒用户注意浏览器兼容性，及时升级或更换浏览器版本以保证顺利体验。

---

## 17. 墨尔本，随电车一站一站

**原文标题**: Melbourne, One Tram Stop at a Time

**原文链接**: [https://teddyaryono.dev/melbourne-one-tram-stop-at-a-time/](https://teddyaryono.dev/melbourne-one-tram-stop-at-a-time/)

文章以电车线路串起墨尔本两百年史：24 个站点对应 24 条电车路线，分六个时代区段，并标注各类世界与澳洲首创。原住民在 Naarm 已生活数万年；1835 年移民于雅拉河畔扎营；1837 年定名并划出方格街道；1847 年设市；1851 年 separate 与淘金潮令人口激增；其后有澳洲首条火车（1854）、世界首个八小时工作制（1856）、澳式足球规则（1859）、首届墨尔本杯（1861）、首场板球测试赛（1877）、展览大楼（1880）及"繁华墨尔本"之名；1893 年地产崩盘；1901 年首届联邦议会；1906 年首部剧情长片；战后移民带来咖啡文化，另有 1956 年南半球首届奥运、1958 年黑匣子、1978 年人工耳蜗；2004 年列入世界遗产，2008 年成为文学之都，2011–2017 年七度全球最宜居，2015 年世界最大电车网及免费区启用，2023 年人口超越悉尼，2025 年地铁隧道通车。结语称黄金财富奠定今日基础，文末附 OpenStreetMap 3D 地图与资料来源。

---

## 18. 博世正式推出官方热泵 API，支持本地与远程访问

**原文标题**: Bosch launches official heat pump APIs for local and remote access

**原文链接**: [https://developer.bosch-homecomfortgroup.com/](https://developer.bosch-homecomfortgroup.com/)

摘要：博世发布面向热泵产品的官方 API，用户可随时随地监控并控制家庭供暖系统，包括远程调节温度、切换运行模式以及修改时间表，不再受地域限制。根据公布信息，该服务仅限非商业用途使用；数据访问权限为“可读可写”，调用额度为每天 1,000 次请求。技术层面采用 REST API 架构，开发支持依托 GitHub 社区提供。官方文档同时提供“入门指南（Get started）”与“API 参考（API reference）”两部分内容，方便开发者快速接入并进行二次开发，为智能家居和供暖系统的自动化控制提供了标准化接口。

---

## 19. 室内天线能听到流星吗？

**原文标题**: Can an indoor antenna hear shooting stars?

**原文链接**: [https://eirvane.com/meteores/en/](https://eirvane.com/meteores/en/)

GRAVES雷达（第戎附近）持续以143.050 MHz发射，从波尔多的直射波被地球曲率遮蔽；流星在80–110公里高度留下的电离余迹可反射电波，形成0.1–3秒的回波。研究者用树莓派与无线电接收棒按12小时分段录音，再由程序筛出回波、剔除干扰；测试协议v3已预先存档（Zenodo，含哈希校验）。双子座流星雨极大夜（2026年12月13–14日）结果显示：主检验中晚间与清晨两窗口共75个SNR≥16 dB候选，三个参考夜为18个（期望6.6），比率约11.1倍（95%CI 6.5–19.7），p<10⁻²⁷，程序输出事先设定的确认结论。清晨覆盖率仅80.48%，勉强达标，因07:24录音棒意外断连；另有本地噪声源抬升底噪，反而压低计数。四夜速率轮廓显示极大夜明显升高，形态与“双波”预报相容但未证实；控制频段无≥16 dB信号，排除整体噪声上升。总计监听142小时，441个候选，其中299个≥16 dB。局限：仅为候选信号而非确认流星，倍数大小尚待与RMOB网络比对，结论仍属暂定。

---

## 20. 你或许也该训练自己的决策模型

**原文标题**: You probably want to train your own decision model

**原文链接**: [https://www.gradiated.com/library/train-your-own-decision-model/](https://www.gradiated.com/library/train-your-own-decision-model/)

决策模型（直接返回结构化选项及各选项概率）正迅速走红：OpenRouter上首个决策模型Jev出现仅13周，决策模型请求已占全站请求的21%。它们更像传统机器学习分类器的延续，适合内容审核、安全检测等重复、高吞吐场景，小而精的模型反而最快最准。作者基于Gemma 4 31B血统的现成决策模型KnowLine-31B，用公开可商用数据集做全参数微调，仅一天就训出linden-1，在准确率与校准上超越Jev与GPT-6 Luna。原理上，决策模型只需transformer的prefill阶段而跳过decode；在选定下一个token时只保留代表各选项的大写字母token并归一化，即得各选项概率，因此linden-1输出为零个token。此外还可在冻结的基础模型上加一个可训练头做后训练：成本低、速度快，小数据集也不易过拟合，约500条以上、几千条标注样本即可见效。他们开源了后训练平台grad，内含在linden-1上训练头的配方，可用其GPU或自有GPU训练、在 playground 试用、自托管或交由Gradiated Cloud部署。

---

## 21. Ruby 4.1 is the most memory efficient version of Ruby

**原文标题**: Ruby 4.1 is the most memory efficient version of Ruby

**原文链接**: [https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/)

文章之前已经处理过

---

## 22. 后千禧年问题

**原文标题**: Post-Millennium Problems

**原文链接**: [https://johncarlosbaez.wordpress.com/2026/12/21/post-millennium-problems/](https://johncarlosbaez.wordpress.com/2026/12/21/post-millennium-problems/)

2000年克莱研究所公布七大千禧年问题，仅一例于2003年得解；如今AI宣称在其余问题上取得进展，部分有机检证明，但都未经评审发表。作者拟自12月25日起每天发布一个“后千禧年问题”，每个仅在旧问题上推进数步并解释其意涵，以鼓励探索更广阔的数学山脉。他提出获奖标准：证明须刊登于免费开放的评审期刊、表述清晰；须被专家真正理解，仅靠Lean验证不算；另需面向非专家的解说论文；奖金在贡献者间分享。他本想自设1万美元奖金，但认为数学不宜设金钱奖励，也怕惹来狂人邮件，故只列个人选择并欢迎读者提议。评论建议包括：推进丢番图方程、构造标准模型或证明其量子平凡性、解释怪物群为何存在。贝兹称后者难以判定谁获胜，或许不该设奖；他担忧数学“游戏化”（忙碌海狸数上界由254降至173，靠LLM与Lean验证），认为阐释、洞察、提猜想等不易竞赛的工作更平静可贵；亦有人主张获奖前须公开演讲答疑。

---

## 23. Claude Opus 5.6 默认启用数据留存

**原文标题**: Claude Opus 5.6 requires data retention by default

**原文链接**: [https://claude.com/changelog/claude-opus-5-6-data-retention](https://claude.com/changelog/claude-opus-5-6-data-retention)

摘要：Anthropic 说明，免费、Pro、Max、Ultra 等个人套餐（含 Claude Code）的数据留存政策保持不变。Opus 5.6 可通过“零数据留存”（ZDR）方式使用，但仅限于 Claude Platform 上的企业客户，或与 Anthropic 及其合作方有合作关系的云平台。Anthropic 表示，数据留存有助于安全，可识别并阻断常分散于多个会话、单次看似无害的复杂攻击。公司未经许可不会用商业客户数据训练模型，但部分客户因法律、合同或内部规定不允许外部供应商存储数据，为此推出“企业前沿保障措施”（EFS）：客户自行加密并存储数据，由自动化系统监测滥用情况，Anthropic 人员及云服务商人员均无法访问输入输出内容。公司建议客户着手实施 EFS，但并非使用 Opus 5.6 的前提。自助开通 Claude Platform 的客户使用 Opus 5.6 将保留数据，由 Anthropic 或云服务商存储 30 天后删除（少数情形除外）。尚无客户团队的企业可通过验证门户申请 ZDR。12 月 22 日更新：明确了受影响对象并补充了细节。

---

## 24. 芝加哥最后的手动操作公共电梯退役

**原文标题**: Chicago's last manual public elevators retire

**原文链接**: [https://wgntv.com/news/cover-story/chicagos-last-manually-operated-public-elevators-retire-after-more-than-a-century/](https://wgntv.com/news/cover-story/chicagos-last-manually-operated-public-elevators-retire-after-more-than-a-century/)

无法访问该文章链接

---

## 25. 拾者得之

**原文标题**: Finders Keepers

**原文链接**: [https://magazine.atavist.com/2026/finders-keepers-steamboat-arabia](https://magazine.atavist.com/2026/finders-keepers-steamboat-arabia)

摘要：1988年冬，美国堪萨斯州一片农田里，戴夫·霍利与父亲鲍勃、弟弟格雷格及伙伴杰瑞·麦基、戴夫·勒特雷尔组成的“河流打捞公司”，挖出了1856年沉没于密苏里河的蒸汽船“阿拉伯号”，取出约两百吨内战前的货物：皮靴、格纹呢衣、铅印字模、瓷器、火枪、香水等。他们原以为能找到金银暴富，却越挖越深、债台高筑，仅挖出满舱商品。线索来自狂热的寻宝迷吉恩·史密斯，而其参照是科尔比诺与珀塞尔寻找“伯特兰号”的失败与官司。文章作者亚历山德拉·马瓦尔特在三十七年后重逢戴夫：他妻子劳里正与四期癌症搏斗，而这批文物正因暴露而再度崩解——唯有他和家人还能把它“救”回来一次。

---

## 26. 文石 BOOX Picco 迷你墨水屏阅读器

**原文标题**: BOOX Picco

**原文链接**: [https://shop.boox.com/products/picco](https://shop.boox.com/products/picco)

BOOX Picco 是文石 BOOX Tiles 系列的首款产品，采用 3.97 英寸黑白墨水屏，分辨率 480×800（235 PPI），支持电容触控；机身约名片大小（105.5×62×5.5 mm），重约 58 g，可随钥匙钱包携带，适合排队、等取餐等零碎时间阅读。配备电源键、翻页键和可自定义功能键（切换前光或深色模式），冷暖双色温前光可调亮度色温，抗锯齿渲染字迹清晰，支持黑白反色切换。内置 16GB 存储卡（可扩至 2TB），另有 microSD 卡槽、USB-C 接口、Wi-Fi 与蓝牙，电池 920mAh。支持 EPUB、MOBI、TXT 等多种文档及常见图片格式，字体、行距、页边距可调，可横竖屏及左右手翻转。可通过 BOOX Tiles 手机 App、booxtiles.com 网页或 USB 线传输书籍、字体与图片；内置番茄钟、待办、倒计时等小工具。磁吸保护壳可吸附于手机背面一同携带。提供一年保修，标配三张贴膜。

---

## 27. Claude 以未获“防御性访问”权限为由，拒绝完成对我自有网站的 XSS 安全审计

**原文标题**: Claude won't finish an XSS audit on my own website without “Defense Access”

**原文链接**: [https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)

摘要：用户在社交平台发帖吐槽 Claude：他只是在对自己的网站做 XSS（跨站脚本）安全审计，却被 Claude 拒绝继续，理由是需要先获得“Defense Access”（防御性访问）授权。作者直言“Claude 这样做不合适”，认为自己作为网站所有者进行合法安全测试不该被额外设限。帖子由 @ian 发布，约 16 小时后有编辑记录，目前互动量很低：1 条回复、2 个表情反应。该帖反映的核心矛盾是——AI 助手在网络安全相关任务上设置了权限与授权门槛，即便用户表明是资产所有者、用途正当，模型仍要求特定访问授权才肯配合，这与开发者日常安全审计的实际需求产生了冲突。

---

## 28. OpenWrt 发布 25.12.7 版本，修复严重安全漏洞

**原文标题**: OpenWrt 25.12.7 fixes critical vulnerability

**原文链接**: [https://lwn.net/Articles/1115634/](https://lwn.net/Articles/1115634/)

摘要：OpenWrt 路由器系统发布 25.12.7 版本，主要解决多项安全问题。其中最严重的是 uHTTPd 网页服务器存在漏洞：任何能够访问其 Web 界面的用户，都可在无需身份验证的情况下以 root 权限执行命令。虽然 OpenWrt 默认防火墙设置会阻止来自 WAN（外网）的访问，但任何具备 LAN（内网）或其他被允许访问 Web 界面的网络访问权限的攻击者，仍可借此获取 root 权限。此外，本次更新还修复了其他多个组件中的安全漏洞，完整清单可查阅发布说明。官方强烈建议用户尽快升级至该版本。

---

## 29. Anthropic 密码学笔记

**原文标题**: Anthropic Crypto-Notes

**原文链接**: [https://github.com/anthropics/crypto-notes/tree/main](https://github.com/anthropics/crypto-notes/tree/main)

摘要：该仓库名为“crypto-notes”，收录了与密码学研究相关的粗略笔记与初步构想。声明指出，除特别说明外，这些笔记均按“原样”提供，不含任何形式的担保。作者表示，公开分享这些尚未打磨成熟的工作思路，目的是推动密码学领域的讨论与交流。同时明确说明，该仓库不接受拉取请求（pull requests）和问题（issues）。在许可方面，内容采用 MIT 与 CC0 1.0 双重许可，使用者可自行选择其一；而笔记中引用的第三方材料（例如已发表的测试向量）则仍沿用其原有许可证。

---

## 30. Show HN：Lone Lisp——一个可独立运行的 Linux Lisp

**原文标题**: Show HN: Lone Lisp, a Freestanding Lisp for Linux

**原文链接**: [https://github.com/lone-lang/lone](https://github.com/lone-lang/lone)

摘要：Lone 是一个 freestanding（独立）的 Lisp 解释器，可直接运行在 Linux 内核之上并完整支持系统调用，零依赖，连 C 标准库也不使用。它提供 56 位有符号整数、UTF-8 文本、字节缓冲、符号、链表、向量、带原型继承的哈希表等数据类型，支持浮点、lambda 与闭包、可变参数、FEXPR、生成器、定界续体，以及模块导入导出（内置 lone、math、list、text、bytes、table、vector、linux 等模块）。Linux 集成方面支持系统调用、进程参数、可从 PT_LONE 段加载的嵌入式 ELF 模块（工具 lone-embed），甚至可作为 PID 1 启动整个系统。运行时包括步进式虚拟机、独立内存分配器、标记-清扫-压缩垃圾回收、带内联小值的标签化表示与 FNV-1a 哈希。使用 GNU Make 构建，支持 clang、mold、LTO 及 x86_64/aarch64 交叉编译；测试套件含 300 多个用例，多为 Lisp 程序，按目录树组织。项目采用 AGPLv3 许可。

---

