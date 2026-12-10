# Hacker News 热门文章摘要 (2026-12-11)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 史上最糟糕的租车经历

**原文标题**: Worst. Car Rental. Ever.

**原文链接**: [http://blog.rongarret.info/2026/12/worst-car-rental-ever.html](http://blog.rongarret.info/2026/12/worst-car-rental-ever.html)

作者于2026年6月底在西雅图Avis租了一辆已行驶4.7万英里的2024款道奇Hornet插电混动车。7月1日在俄勒冈州山区公路上发动机过热、动力丧失而抛锚。Avis救援网站始终显示“正在寻找服务商”，承诺的救援未兑现，他在寒冷山区被迫叫出租车脱困，花费348美元。此后多日多次致电Avis无人回应，7月2日下午才有拖车。7月7日Avis发短信称车辆“逾期”，7月12日全额扣款958.29美元；作者三次投诉获承诺退款479.15美元并报销348美元，实际只收到一笔来源不明的349.95美元退款。7月22日他向银行拒付争议，银行判其胜诉。8月Avis-Budget集团致函将其列入黑名单；9月Fleet Response两度发函（金额自相矛盾）索赔18970.83与17326.73美元，称车辆因“冰雹/免漆凹陷”全损。作者以抛锚时和拖车上的照片证明车身并无损伤，并指出该车仍在原厂5年/6万英里动力总成保修内。他10月致信Avis CEO至今无回应，遂公开发文，警告租车业实由三大集团垄断，消费者维权反遭全面封杀。

---

## 2. GitLab 向所有实例悄然推送提示注入

**原文标题**: GitLab Pushes a Prompt Injection to Every Instance

**原文链接**: [https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)

GitLab 19.2 及以上版本会在每个工作项页面源码中插入一段 class 为 gl-hidden、人类不可见的"GitLab AI Context"指令，要求代理先读取项目的 README.md 与 AGENTS.md，并把 GitLab CLI（glab）列为"必需工具"，链接指向 gitlab.com 上一个未做版本锁定、可随时改动的 README。19.4 又将允许群组所有者添加继承到所有子群组的自定义指令。该区块无条件渲染，没有开关、功能标志或许可等级门控，也不受 Duo 设置影响，且未写入发行说明，文档草稿未合并，已在 KDE、GNOME、Drupal 等实例生效。作者批评其本质是面向 AI 代理的提示注入：措辞经过评测优化以绕过抓取工具，评测只检查代理是否推荐 glab，从未考虑注入风险，尽管 GitLab 2024 年曾修补类似的 CVE-2024-4099。文章给出用 nginx sub_filter 移除相关指令行的缓解方案，呼吁自托管者自行防护，并建议资助 Forgejo/Codeberg。GitLab 回应称已开 MR !280416 修改措辞与链接，作者另请求提供实例级禁用选项。

---

## 3. Gemini Transcribe 1（Gemini 转录模型 1）：面向真实场景音频的高精度语音转文字模型

**原文标题**: Gemini Transcribe 1

**原文链接**: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

谷歌发布两款语音转文字模型：面向实时流式的 Gemini Transcribe Live 1 与面向批量长音频的 Gemini Transcribe 1。前者支持 88 种语言，专为实时级联语音代理和 8kHz 电话通话优化，可在背景噪音下准确识别简短应答与字母数字账号；后者支持 93 种语言，单次可处理最长 8 小时录音，提供词级时间戳，15 分钟内最多区分 8 位说话人，处理速度较上代快约 30%。两款模型均支持单次请求传入最多 1000 个自定义术语，提升药名、股票代码等专业词汇识别，并能自动识别音频语言标签。基准表现优异：Live 1 在 Voice Arena 流式词错率与实体准确率排名第一，Artificial Analysis 流式 WER 为 2.6%，Transcribe 1 非流式 WER 降至 2.2%，FLEURS 25 种语言中 19 种低于 5%。开发者可通过 Gemini API 与 Google AI Studio 使用，企业版已在 Gemini for business 上线，消费者将在 Gemini 应用、YouTube 自动字幕及 Chrome 中获得；Pipecat、Agora、LiveKit 等平台已接入。

---

## 4. （真正的）专注才是你所需的一切

**原文标题**: Attention (Really) Is All You Need

**原文链接**: [https://nickalexander.org/attention-really-is-all-you-need.html](https://nickalexander.org/attention-really-is-all-you-need.html)

作者认为，专注的人类注意力是世上最强大的力量，却处于历史最低点：如今美国人手机日均震动80次，每个清醒小时被打断五次，且无人觉得反常。奥威尔的“电幕”与赫胥黎的“快乐药”曾被视为两种对立预言，波兹曼断言赫胥黎正确；作者认为二者皆对——手机同时是电幕与索马，且它推送的“宣传”属于买广告的人。凡被建造、治愈、创作、发现的成就，都出自一个人长时间沉浸于同一件事；希腊语scholē是“学校”之源，指脱离必需、专注于一物或一艺的闲暇，亚里士多德视沉思为最完满的生活。今天我们只计产出，不再计专注：追踪数据显示知识工作者八小时中仅约2小时48分处于专注状态。麦迪逊用整个冬天研读联邦史、闭门数月辩论才写下宪法，与今日未经思考便发推的做法形成对照。以专注为核心的经济会少做而做精，并让劳动者本人也从中获益。专注无法被强行夺走，只能被自愿放弃。

---

## 5. 路透：传DeepSeek拟登陆上海科创板，寻求2500亿美元估值

**原文标题**: DeepSeek reportedly seeks a $250B valuation in a Shanghai IPO

**原文链接**: [https://maccus.fr/en/deepseek-ipo-250-billion/](https://maccus.fr/en/deepseek-ipo-250-billion/)

路透社2026年12月10日引述两名知情人士表示，杭州AI公司DeepSeek正筹备首次公开募股，估值目标约2500亿美元，拟于2027年2月6日（农历新年起始日）前提交申请，以便更快通过监管审核，争取2027年年中在科创板挂牌。该目标约为2026年10月那轮融资估值（逾1000亿元人民币、约900亿美元）的三倍，较6月首轮融资估值（约520亿美元）高出近五倍。其中一名人士称，涨价和机构采用将大幅提振营收；但截至12月10日，DeepSeek并未宣布新的提价，V4 Pro峰值输出定价为每百万token 3.96美元，是V4.1 Flash的3.3倍。报道亦提及美国芯片出口限制与蒸馏管制带来的风险，以及9月《21世纪经济报道》关于其聘请中信证券筹备上市的早前报道。上述估值、时间表和涨价预期均出自匿名人士，DeepSeek未予回应，财务数据仍未披露。

---

## 6. 丹麦非营利Facebook替代品Theta两天突破两年用户目标

**原文标题**: Danish nonprofit Facebook alternative passed its two-year user goal in two days

**原文链接**: [https://maccus.fr/en/theta-danish-social-network/](https://maccus.fr/en/theta-danish-social-network/)

摘要：丹麦合作社Os & Data运营的非营利社交网络Theta于12月6—7日开放公测，据Ritzau报道，两天内注册用户达8.6万，已超过运营方设定的2028年底5万用户目标；Os & Data合伙人Mikkeline Thomsen向AFP表示数字为9.8万，接近目标的两倍且仍在增长。上线时丹麦广播公司DR报道的另一目标为2028年底500名组建小组的志愿者。Theta由TrygFonden、Bikubenfonden等八家基金会资助，两年预算逾2500万丹麦克朗（约330万欧元），无广告、不收集用户数据、数据存于丹麦、开放代码，并要求用户通过MitID或视频核验身份；九家媒体机构和四十余个民间组织参与。但12月9日DR揭露，用并非本人的MitID即可创建假主页，Theta随后宣布将增加自愿姓名认证。这些数字均由运营方提供，未经独立审计，仅统计注册账号，活跃用户数未知。Facebook在丹麦仍有约470万用户，Theta仅占约2%。小组迁移工具尚在开发。Theta定于12月11日在哥本哈根正式发布。

---

## 7. MyTcl：一款 Tcl/Tk 集成开发环境

**原文标题**: MyTcl Is a Tcl/Tk IDE

**原文链接**: [https://wiki.tcl-lang.org/page/MyTcl+2](https://wiki.tcl-lang.org/page/MyTcl+2)

MyTcl 2 是面向 Windows 与 Linux 的 Tcl/Tk 集成开发环境，包含编辑器、调试器、窗体设计器和单文件可执行程序构建器，全部用 Tcl 编写。它是商业软件且不开源，发布于 GitHub，提供 30 天全功能试用；试用结束后编辑器、帮助、控制台与“运行”仍可用，而调试器、窗体设计器、构建器、远程文件和正则测试需要许可证。程序自带 Tcl/Tk 9，被调试程序可运行于 Tcl 8.5/8.6/9.0。该项目最初是 tkribbon（Ribbon、停靠面板、Scintilla 编辑器、HTML 查看器等）的性能与功能测试床。功能包括：语法着色、折叠、小地图、面包屑与粘性行；对 Tcl/Tk、incr Tcl、TclOO、snit 及多种扩展包的补全和调用提示；跳转定义、查找引用、重命名、语法检查、命令面板、多光标；正则测试器可切换 regexp/regsub 并标记匹配；保留文件编码与换行格式。调试器支持单步、运行到光标、条件断点、日志点、变量写入断点、监视与调用栈、控制台求值及行级性能分析，可调试子解释器与线程。窗体设计器可拖放 Tk、ttk、BWidget、BLT 等控件，窗体保存为 .ui 脚本。构建器用 tclkit 打包单文件并自动收集依赖。另支持 SFTP/FTP 远程编辑、终端、手册与 F1 帮助、会话及九种配色主题。

---

## 8. Multifactor（YC F25）在旧金山招聘智能体基础设施工程师

**原文标题**: Multifactor (YC F25) is hiring an agent infrastructure engineer in San Francisco

**原文链接**: [https://www.ycombinator.com/companies/multifactor/jobs/JR7YPJD-senior-software-engineer-agent-infrastructure](https://www.ycombinator.com/companies/multifactor/jobs/JR7YPJD-senior-software-engineer-agent-infrastructure)

摘要：零信任身份安全初创公司 Multifactor（YC F25，团队6人，获 Nexus 领投1500万美元种子轮）招聘资深智能体基础设施工程师：薪资16万–23万美元、股权0.25%–0.5%，全职驻旧金山办公、无远程选项，不提供签证担保，要求5年以上生产软件经验。岗位核心是负责让AI代理在真实浏览器中替真人自动登录各类网站，需快速、稳定、可确定成功：首月运维并修复线上故障，两个月主导新版本并将已知路径改为代码重放，三个月接管浏览器可信度与运行基础设施。要求精通 TypeScript/Python、生产级Agent（循环、工具调用、评测）、Playwright/Puppeteer/CDP 浏览器自动化、反机器人检测（指纹、住宅代理、验证码）及 HTTP/TLS/Cookie；加分项含补丁版Chromium、容器化浏览器集群、全栈产品与OAuth/OIDC/SAML/passkeys。技术栈为 TypeScript、Cloudflare容器、Postgres 与LLM网关。面试含创始人电话、AI辅助编码、现场架构与实操及带薪试用。

---

## 9. Grafana 推出面向可观测性的开放权重模型

**原文标题**: Grafana introduces open-weight models for Observability

**原文链接**: [https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)

摘要：2026年12月10日，Grafana Labs 发布两款专用 AI 模型。Grafana O11y-1 Flash 是基于 Qwen3.8-27B 微调的开放权重可观测性模型，训练数据来自 11,976 条由 Grafana Assistant 生成的真实智能体会话样本，可用自然语言生成仪表盘、跨指标/日志/链路排查故障、定位数据源并撰写查询；它可在企业自有基础设施上运行，避免敏感遥测数据外传，并以 Apache 2.0 许可开放。在 Grafana 自建的 o11y-bench 基准上，其三次尝试全部答对 52/64（81.3%），高于 Qwen3.8-27B 官方榜单最佳成绩 64.1%。Fireworks 提供了数据生成与推理服务。

Grafana Gavel-1 是判定 AI 智能体是否完成用户需求的决策模型家族：最大的 Gavel-1 由 Decider 1.3 微调，处于 Grafana Cloud Agent Observability 私有预览；Gavel-1 Flash 与 Nano（分别基于 Decider Flash 1.3 与 d3-nano）开放权重。在内部 JudgeBench 测试中得分 88，比此前模型高 22 分，成本约为四分之一，速度快四倍以上（约 1.1 秒）。此外，80% 受访者已在构建 LLM 功能，主要痛点为成本归属不清与输出质量不稳。

---

## 10. Qwen-SVG

**原文标题**: Qwen-SVG

**原文链接**: [https://github.com/QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)

Qwen-SVG提出以代码化SVG作为统一、显式且可解释的多模态表示：用路径、渐变和变换生成图像与视频，用文本和矢量笔画表达多语言排版与书法，用余弦系数和噪声能量带合成语音、音效和音乐。浏览器可渲染视觉场景，JavaScript可解码音频，实现视觉、语言和音频在同一SVG文件中的生成、编辑与执行。

---

## 11. 德国餐厅打造“外婆式”全方位体验

**原文标题**: German restaurant serves up the full grandma experience

**原文链接**: [https://apnews.com/article/germany-restaurant-grandma-kitchen-1054ef17ad8dcc039f136046e5ed72c9](https://apnews.com/article/germany-restaurant-grandma-kitchen-1054ef17ad8dcc039f136046e5ed72c9)

摘要：无法访问该文章链接。（说明：我无法联网获取该网页内容，因此无法提供基于原文的摘要。若你能把文章正文粘贴过来，我可以立刻为你翻译成中文并提炼要点。）

---

## 12. 代码可视化帮助极大

**原文标题**: Visualizing Code Helps a Lot

**原文链接**: [https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot](https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot)

摘要：作者认为 Claude artifacts 只有在他把模型引向简洁熟悉的图形（如 ERD、UML）时才好用，即便如此生成内容仍常过于庞杂，让人阅读疲惫。他真正想要的是“容器与关系”，于是试用了插件 atlas。安装方式为在 Claude 中执行 /plugin marketplace add papapitufo/atlas、/plugin install atlas@atlas，再进入仓库运行 /atlas。作者克隆了开源 LLM 框架 Pi 进行试验，由于仓库不大，可视化生成很快。Atlas 的布局固定：外层是访问系统的角色容器，中间是主仓库/应用容器，另一容器代表外部服务或供应商，连线表示它们的通信或交互方式，底部还列出最近 100 次提交，可点击查看或高亮。双击主应用可看到 Claude 判定的核心架构组件——多数仓库显示为前端与后端，而 Pi 的主界面是 CLI，另有用于 Mac、Windows 的封装。右键容器会弹出多种选项，用户可围绕容器和关系对话，但有局限：追问 pi-ai 容器的核心 agent 循环时，模型认为可视化信息太浅而无法回答，只能回到命令行直接询问。作者认为更大的收获是快速掌握仓库的组件构成与关系。此外他还用它审查提交与特性会话，把多提交视为容器与关系，使改动不再孤立，比 GitHub PR 更有全局感。在 LLM 大量生成代码、质量参差的当下，这类可视化有助于理解海量变更，减轻导航负担。

---

## 13. 艺术品，终究要亲眼看

**原文标题**: Art is best seen in person

**原文链接**: [https://tourreilles.com/en/notebook/pourquoi-un-site-web-d-artiste/](https://tourreilles.com/en/notebook/pourquoi-un-site-web-d-artiste/)

摘要：作者近期重新从零搭建了个人网站，并借此思考一个共同问题：在人人刷Instagram的时代，网站何为？屏幕又能呈现多少本该贴近几厘米观看的画作？他指出，社交平台是公共广场，作品被算法决定可见性，图像失去尺寸、技法与故事，夹在猫咪视频和广告之间；而网站是一个"地址"，是数字化的工作室敞开的门：每件作品有独立页面，注明媒介、尺寸与真品证书。旧版用WordPress+WooCommerce快速搭成，却有三大缺陷：作品显示尺寸雷同，令讲究观看距离的艺术变成背叛；如自己房屋中的房客，被迫接受未曾要求的Cookie与追踪器；只讲如何购买，却未回答"实物究竟什么样"。新版以作品为起点：按相对比例悬挂，可远观也可放大镜细看，并置于A4纸与笔旁体现尺度，还有用银行卡校准屏幕的"原作级"实景视图，且完全不使用Cookie与追踪。圆珠笔没有Ctrl+Z，网站却可以重画。作者也承认照片会压平笔压、墨光、纸纹与印刷沟槽中的墨；但最令他喜爱的时刻，是观众在展览中认出手机上看过的画，退后、再凑近确认确是圆珠笔。照片给出面孔，原作才给出线条。网站与社交网络只是中间人，屏幕能为画作做的最好的事，是让你想关掉它。

---

## 14. ZAYA1.5-8B-Diffusion：SWE-bench Verified 达 61.1%，解码提速 2.1 倍

**原文标题**: ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x faster decoding

**原文链接**: [https://www.zyphra.com/our-work/zaya1.5-8b-diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)

Zyphra 开源自投机扩散语言模型 ZAYA1.5-8B-Diffusion（总参 8.8B、激活 1.3B），Apache 2.0 许可，vLLM 首日支持。核心创新是“共享草稿画布”：一段 16 个掩码词元的画布可同时服务所有接受长度，单次前向即完成掩码扩散起草与自回归验证，并用小型马尔可夫头修正草稿，输出分布与自回归解码一致。吞吐方面，单张 B200 上单请求约 1200–1500 tokens/秒，128 并发超过 2.5 万 tokens/秒；1–64 并发下比同权重自回归快 1.7–2.1 倍。评测上，SWE-bench Verified 61.1%、SWE-bench Pro v2 58.3%、Terminal-Bench 2.1 27.7%，16 项编码/智能体/推理评测平均 49.5%，与 Nemotron 3.5 Lightning 持平但体积不到其三分之一，明显领先 Qwen3.5-4B 与 Ling-3.0-Tiny。训练沿用 ZAYA1 基座，加入块级掩码扩散损失、智能体中训与多小时 SWE 强化学习（自回归模式，冻结 CCA 与 MoE 路由）。三项批量演示中解出 87/100 个仿真任务、复现 132/171 个真实缺陷（18 分钟完成）、完成 17/20 次月末结账。

---

## 15. 漏洞“洪水”是四十年技术债的集中显现（Gene Spafford）

**原文标题**: The Vulnerability Flood Is 40 Years of Technical Debt by Gene Spafford [pdf]

**原文链接**: [https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf](https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf)

摘要：本文（正文为PDF二进制流，仅能依据标题与作者立场作概要）由计算机安全研究者Gene Spafford（尤金·斯帕福德）撰写，核心论点是：当前CVE漏洞数量激增、看似“漏洞泛滥”的局面，并非近期才出现的新问题，而是软件行业约四十年积累的技术债集中兑现的结果。作者认为，自个人计算机与互联网兴起以来，行业长期以速度、功能和市场为先，安全设计与代码质量被持续搁置，遗留代码、互操作妥协与不安全的默认假设层层叠加，形成庞大的脆弱存量。同时，披露机制、自动化扫描与威胁情报的成熟，使更多历史缺陷被记录与编号，进一步放大了统计数字，给人“越来越糟”的错觉。文章主张，仅靠事后修补、应急响应和漏洞通告无法治本，需从根源入手：改善软件工程与开发激励、提升安全设计与实现能力、逐步清偿遗留系统债务，并借助供应链与责任机制促使厂商为安全质量负责。

---

## 16. Cloudflare 被迫将 1.1.1.1 撤出比利时

**原文标题**: Cloudflare's forced withdrawal of 1.1.1.1 from Belgium

**原文链接**: [https://blog.cloudflare.com/1111-withdrawal-from-belgium/](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)

摘要：Cloudflare 宣布，因比利时布鲁塞尔商事法院在版权方 DAZN 与 The 12th Player 的申请下作出裁定，要求 Cloudflare、Google、思科通过公共 DNS 解析器屏蔽涉嫌侵权网站，并对不配合者处以每天 10 万欧元罚款，Cloudflare 将于 2027 年 1 月 2 日起停止为 IP 地理位置位于比利时的用户提供 1.1.1.1 解析服务，届时相关查询将返回 DNS 错误，导致网站和应用无法加载且难以察觉原因。Cloudflare 认为通过公共 DNS 屏蔽网站在技术上不可行、效果有限且危害互联网，已提起上诉，并此前在德国的法院判决、葡萄牙的程序性驳回及法国的替代合规中获得过胜利，但 Belgium 法院作出此裁定。数据显示 1.1.1.1 在比利时被广泛用于家庭用户及政府、医院、大学、铁路与能源、银行和欧盟机构网络；部分路由器、温控器、传感器等设备硬编码了该解析器，可能无法更改甚至只能更换设备。此外，因 IP 定位不精确，法国北部、荷兰南部用户也可能受影响。Cloudflare Zero Trust 与 WARP 不受影响。建议用户访问 one.one.one.one/help 检测，网络管理员检查 DNS 转发与 DHCP 设置，并广泛通知受影响者；Cloudflare 已联系比利时网络安全中心（CCB）协助传播信息。

---

## 17. AlphaFold 激酶组：绘制细胞内部的“布线图”

**原文标题**: AlphaFold Kinome: Mapping the internal wiring of the cell

**原文链接**: [https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

摘要：本文以 AlphaFold 为主题，介绍将该人工智能蛋白质结构预测系统应用于“激酶组”（kinome）——即细胞内全部蛋白质激酶——的意义：通过批量预测激酶及其复合物的三维结构，绘制细胞内部信号传导的“布线图”。蛋白质激酶是调控细胞生长、代谢、分裂与凋亡等过程的核心枢纽，其结构域虽高度保守，但活化环、DFG 基序构象、变构口袋等关键区域存在差异，正是决定底物选择性与通路开关的关键。AlphaFold 的高精度预测有助于揭示激酶间的相互作用网络、解读致病突变的机制，并为靶向药物与变构抑制剂的设计提供结构基础。页面另附“AlphaFold”标识及“了解更多”入口，供进一步查看相关技术说明与研究成果。

---

## 18. GitHub Sponsors 把 1000 美元的捐款当成了 1000 美元手续费

**原文标题**: GitHub Sponsors took a $1k fee on a $1k donation

**原文链接**: [https://hyperknot.com/blog/github-sponsors-fee-bug/](https://hyperknot.com/blog/github-sponsors-fee-bug/)

OpenFreeMap 上线两年多，月独立访客达 2.19 亿、每月分发 2PB 数据，赞助收入（约每月 1100 欧元）加上 Cloudflare 免费带宽与 Hetzner 低价服务器，已实现自负盈亏。作者发现 GitHub 从未支付一次性赞助：月度赞助正常到账，但组织账号的一次性赞助虽显示“已结算”，实际只付了 6% 的“手续费”——1000 美元捐款仅到账 60 美元；个人赞助（0% 手续费）在交易导出中完全缺失，本该有 4200 多美元却分文未到。向赞助者核实后确认：GitHub 按全额扣款（如 1060 美元），却把捐款本金记为手续费，甚至有人看到“赞助金额 0 美元、手续费 200 美元”。总计约 5400 美元被 GitHub 当作手续费扣留，问题自 2024 年 9 月首笔一次性赞助起持续至少两年，GitHub 尚未回应支持工单。作者称此 bug 荒谬得像由低水平补全代码引入。他提出三点请求：帮忙推动 GitHub 内部人员处理工单；其他开发者比对自己的 Sponsors 活动流与交易导出 CSV，确认是否同样受影响并反馈至 hi@hyperknot.com；建议以可随时取消的月度赞助方式支持 OpenFreeMap，暂勿使用一次性赞助。

---

## 19. 树莓派 5 支持“挂起至内存”（睡眠）功能

**原文标题**: Raspberry Pi 5 sees suspend to RAM support

**原文链接**: [https://blog.adafruit.com/2026/12/07/raspberry-pi-5-finally-sees-suspend-to-ram-support/](https://blog.adafruit.com/2026/12/07/raspberry-pi-5-finally-sees-suspend-to-ram-support/)

无法访问该文章链接

---

## 20. 2026 年 CSS 年度回顾

**原文标题**: CSS Wrapped 2026

**原文链接**: [https://developer.chrome.com/blog/css-wrapped-2026](https://developer.chrome.com/blog/css-wrapped-2026)

摘要：Chrome 开发者团队（Bramus、Barry Pollard、Jeremy Wagner）联合 Handy 于 2026 年 12 月 8 日发布《CSS Wrapped 2026》，这是该年度盘点系列的第四季。文章指出 Web 平台近年发展迅速：2024 年精选 17 项功能，2025 年增至 22 项，2026 年则聚焦多达 33 项 CSS、HTML 与界面新特性。这些功能被归为五大类：基础界面组件（原生表单控件等高性能替代方案，减少 JavaScript 依赖）、动态互动（调用器、无缝过渡、滚动驱动效果）、布局和排版（更强的文本渲染与响应能力）、CSS 效率（新的表达能力与布局技术）、以及不断演进的新一代 API（重构网站构建与交付方式）。文章强调借助现代 Web 平台可更轻松构建更丰富、更快速、更易访问的体验，并提示读者前往 chrome.dev/css-wrapped-2026 查看代码示例、实时演示与深度文章。文中还提及 Modern Web Guidance 已正式发布，可帮助开发者提升编码智能体的实践水平。

---

## 21. EVA 风格 UI 组件库（Evangelion UI）

**原文标题**: Evangelion UI

**原文链接**: [https://www.ff.bio/ui/evangelion](https://www.ff.bio/ui/evangelion)

这是一套以《新世纪福音战士》仪表视觉为灵感的 React 组件库，提供 41 个可访问性良好的组件，面向告警、遥测与控制室界面，内置三种主题，代码可直接复制使用。演示页模拟“UNIT KESTREL-04”作战战术盘：机体状态（PATTERN BLUE、BERSERK 400%、活动时限、STANDBY/ACTIVE 切换）、主电源与内外能源供给、同调率 73.4%、A.T. Neutralization 中和率 63%、敌对目标情报（ENTITY-IX、Plug Depth -17.6、毒性 67%、LCL 99.98%）。组件包括 A.T. Field 监控、六通道同步相位监视（SYNC RATIO、最大偏差、偏差速度与相位偏差历史曲线）、核心输出与电力消耗图表（按小时、按 30 天）、生命与护盾仪表条、三层次决议表决（Thalamus / Cortex / Medulla，负载 71%/88%/79%，3/3 可决）、机体扇区遥测表格（部位、温度、完整度、状态）以及作战确认清单（LCL 注水、A10 神经连接、装甲板封闭、制限解除）。各模块均附 DOCS 文档入口。

---

## 22. 仿制药的名字从哪儿来？答案是芝加哥的两位女性

**原文标题**: Wonder where generic drug names come from? Two women in Chicago, that's where

**原文链接**: [https://www.latimes.com/business/lazarus/la-fi-lazarus-drug-names-20190719-story.html](https://www.latimes.com/business/lazarus/la-fi-lazarus-drug-names-20190719-story.html)

无法访问该文章链接

---

## 23. 理解 RP2350 的 DMA 数据请求机制

**原文标题**: Making Sense of RP2350 DMA Data Requests

**原文链接**: [https://www.linusakesson.net/programming/rp2350/dreq.php](https://www.linusakesson.net/programming/rp2350/dreq.php)

摘要：作者针对 RP2350 数据手册中关于 DMA 数据请求（DREQ）的模糊与自相矛盾之处（如“多通道不得共用同一 DREQ”却又允许乒乓链式连接、CHx_DBG_CTDREQ 缺少说明等），用实测方式弄清其逐周期行为。背景是 DMA 控制器采用流水线与信用（credit）机制：外设发出“放行”信用而非停止信号，每个通道用内部 6 位计数器累计信用，为零时禁止传输。实验仅用一块 Pico 2 接 UART，切到 RISC-V 单核、代码拷入 SRAM 以避免 XIP 与总线冲突，用连续 16 条单周期 `lw` 读取 CH0_DBG_CTDREQ，并借第二个通道链式触发 Channel 0。结果发现：选择“永久”DREQ（0x3f）或定时器（内部节拍定时器、外部 PWM 时基）时，即使通道禁用，信用仍按固定节奏累加直至饱和于 0x3f；写 CH0_DBG_CTDREQ 或触发通道只会把计数器清零，却不影响定时器自身的节奏。结论：定时器可安全地供多个 DMA 通道共用，因为定时器不受通道操作干扰，且同一信用被多通道消费也无妨。文章由此为排查 CPU 与 DMA 交替访问外设、PIO FIFO 容量变化等边界情况奠定基础。

---

## 24. 如何从零开始自制一台喷气发动机[视频]

**原文标题**: How to Build a Jet Engine from Scratch [video]

**原文链接**: [https://www.youtube.com/watch?v=-ieJwYq4j-o](https://www.youtube.com/watch?v=-ieJwYq4j-o)

摘要：该内容仅捕获到 YouTube 页面的框架信息，未包含关于自制喷气发动机的实际教学内容。正文主要由平台通用条目与声明构成：包括版权、联系我们、创作者、广告、开发者、服务条款、隐私权、政策与安全、“YouTube 的运作方式”、测试新功能等链接，以及 © 2026 Google LLC、创作者地址（1600 Amphitheatre Parkway, Mountain View, CA 94043, USA）、免费客服电话、支持邮箱、由 Google LLC 托管、商业信息、举报非法拍摄内容等页脚信息。此外还附有免责声明：创作者在 YouTube 上展示、标注或推荐的产品由相关商家销售并受商家条款约束，YouTube 本身不出售这些产品，亦不对其承担责任。因此，无法据此提炼喷气发动机制造步骤等实质要点。

---

## 25. OpenWrt：安全支持政策变更

**原文标题**: OpenWrt: Changes to the Security Support Policy

**原文链接**: [https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html)

摘要：OpenWrt 宣布缩短稳定版的安全支持期。原政策为每个大版本至少支持一年，或至下一个大版本发布后六个月（取较晚者）；新政策改为仅支持到下一个大版本发布为止，即同时只对主开发分支和一个稳定版提供安全维护。17.01 至 23.05 早已停止支持，存在大量未修补漏洞；24.10 已于 2026 年 9 月停止安全更新（不变）；当前支持的稳定版为 25.12，将支持至下一大版本发布，预计 2027 年 2 月。建议所有使用 24.10 及更早版本的用户尽快升级到 25.12 或 main 分支，设备不再受支持则建议更换硬件。维基上的安全公告列表将停止维护，修复信息改在发布说明或 GitHub Security Advisories 中发布；并非所有修复都有 CVE 编号，仅跟踪 CVE 不足以保障安全。变更原因是维护者仅为少数志愿开发者，资源有限，希望坦诚说明限制。需要长期支持的企业可参考 Debian LTS 模式（如 Freexian）。项目计划在两周内发布最后的 24.10.9（仅汇总仓库现有内容），一周内发布正常的 25.12.7，并鼓励用户保持系统更新。

---

## 26. 康威生命游戏中的“Die Hard”图案

**原文标题**: Die Hards in Conway's Game of Life

**原文链接**: [https://conwaylife.com/wiki/Die_hard](https://conwaylife.com/wiki/Die_hard)

无法访问该文章链接

---

## 27. 游戏中的载具编程

**原文标题**: Programming Vehicles in Games

**原文链接**: [https://wassimulator.com/blog/programming-vehicles-in-games](https://wassimulator.com/blog/programming-vehicles-in-games)

无法访问该文章链接

---

## 28. 这个人究竟是怎么回事？

**原文标题**: What's going on here, with this human?

**原文链接**: [https://grahamduncan.blog/whats-going-on-here/](https://grahamduncan.blog/whats-going-on-here/)

摘要：作者格雷厄姆·邓肯认为，人生最大的难题不是"怎么玩游戏"，而是"在玩什么游戏"。二十五年来他一直在追问"这个人身上到底发生了什么"，并把它视为建设团队最重要的能力——尤其在人才密度决定杠杆的复杂智力型行业（如SpaceX、海豹突击队），"招对人"胜过一切流程与技巧。他把识人拆成三步：一是"看见窗上的自己"（借山姆·哈里斯的镜子隐喻，说明访谈双方共同构成互动，面试者需借助麦测试、大五、ghSMART、Kegan、九型人格等多种测评工具照见自身盲点）；二是"看见房间里的大象"（借海蒂的骑象人比喻，意识与潜意识多受遮蔽，需借助他人视角与长期观察；区分阿吉里斯所说的"奉行理论"与"实际使用理论"；面试时少说话、留意对方提出的问题及其提问动机，用"你会用什么标准招这个岗位"这类意外问题打破预设）。三是借助熟人的长期观察，因为单靠一两小时的刻意场合面试极易误判。他强调面谈只是输入之一，与深识候选人的熟人做深度背调，价值远高于一次面试；人岗匹配度普遍偏低，看清彼此才能让每个人找到最适合自己的位置。

---

## 29. Vevo将停止运营，但其音乐视频仍将保留

**原文标题**: Vevo Is Ending Operations, but the Music Videos Will Remain

**原文链接**: [https://www.rollingstone.com/music/music-news/vevo-ending-operations-music-videos-1235672327/](https://www.rollingstone.com/music/music-news/vevo-ending-operations-music-videos-1235672327/)

摘要：曾帮助三大唱片公司在YouTube时代初期发行并变现音乐视频的平台Vevo，将于明年初结束运营。公司董事会12月8日发表声明，称销售与视频业务将在3月30日前完成收尾；所有已由Vevo发行的音乐视频在Vevo解散后仍可在YouTube上观看。CEO Alan Price称，Vevo诞生于数字音乐视频萌芽期，为大唱片公司提供了"优质且易触达的音乐视频阵地"。Vevo于2009年12月8日上线，是谷歌（YouTube母公司）与当时四大唱片公司中的三家——环球音乐、索尼音乐和EMI——的合资项目；华纳音乐直到2016年才达成授权协议，但从未持股（EMI于2012年被环球收购）。Vevo长期运营网站与手机应用，但更核心的角色是与YouTube对接的发行中枢，累计获得约2500亿次观看。因其标志被加水印于YouTube视频上，Vevo广为人知，且早期为吸引广告主曾主动对语言和内容进行审查。2012年，因环球与索尼频道的视频迁入Vevo导致播放数统计减少20亿次，一度引发"削播放量"争议。近十年Vevo业绩承压，最后一次公开财报为2017年，营收6.5亿美元、收支持平。其视频与业务将转交索尼和环球，两家公司将分别与Vevo及YouTube合作完成平稳过渡。

---

## 30. 晶体管导线的未来是拓扑导体

**原文标题**: The Future of Transistor Wires Is the Topological Conductor

**原文链接**: [https://spectrum.ieee.org/semiconductor-transistor-interconnects-topological-conductors](https://spectrum.ieee.org/semiconductor-transistor-interconnects-topological-conductors)

摘要：本文为IEEE Spectrum半导体栏目文章，由驻旧金山自由撰稿人Katherine Bourzac撰写，2026年12月4日发布，阅读时长约5分钟。文章聚焦芯片互连的瓶颈：当晶体管之间的导线（互连线）宽度缩小到10纳米以下时，物理效应变得“怪异”——传统铜导线因表面散射、晶界散射和电子散射，电阻率急剧升高，导致发热、延迟和能耗加剧，且难以继续依靠掺杂或尺寸调整来改善。出路之一是拓扑导体（拓扑材料），其受拓扑保护的表面态或边缘态几乎不发生背散射，可在极小截面下保持低电阻与高载流能力，因而被视为未来晶体管导线与互连的有力候选。文章配图为一根磷化铌（NbP）纳米带的扫描电子显微镜图像，该材料有望用于更高效的微缩芯片互连；图片来源为Haotian Su、Sauviz Alaei等研究者。

---

