# Hacker News 热门文章摘要 (2026-12-15)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Skydive——用思维的速度操控电脑

**原文标题**: Skydive

**原文链接**: [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)

OpenAI于2026年12月14日发布Skydive，集成于macOS版ChatGPT桌面应用，用语音或文字即可实时操控电脑：它能看见屏幕并执行点击、输入与导航，默认档响应速度比现有电脑操作功能快17倍，最快档快26倍。它可在屏幕上叠加文字、图形与标注，边做边教；用户可随时打断或夺回鼠标（用户输入优先），发送消息、永久删除文件等敏感操作会先暂停确认。技术上重写了推理与控制系统，向模型持续传输实时视频与音频流，画面与录音不予存储；安全系统可实时拦截风险行为，仅在标记异常时保留文字记录。基于GPT-6系列模型，在OSWorld 2.1基准上准确率相当，但每任务约2分钟（此前为11分钟，人类中位数为1.6小时）。目前已面向欧洲经济区、英国、瑞士以外的Pro用户及全球Business Premium用户开放，Windows版稍后推出；各计划每周可用额度从2.7小时到25小时不等。

---

## 2. DeepSeek-V4.1-Flash-1214 模型更新日志

**原文标题**: DeepSeek-v4.1-Flash-1214

**原文链接**: [https://api-docs.deepseek.com/zh-cn/updates/](https://api-docs.deepseek.com/zh-cn/updates/)

本文汇总 DeepSeek API 更新日志。2026年12月14日发布 DeepSeek-V4.1-Flash-1214，由英伟达 GPU 与昇腾 950DT 联合训练，仍以 deepseek-flash 调用且价格不变；其 Terminal Bench 4.1 达 61.1、THU-ResearchMath 65.7，借助并行工具调用大幅缩短端到端耗时，并强化自动电脑操作（可在 DeepSeek Harness、Codex、Claude Code 等框架调用）、从零构建项目与自我改进能力。2026年11月13日开放“全家桶”应用 API：deepseek-flash 在 Messages、Responses、Chat Completions 下支持联网搜索、深度思考搜索、文件输入、阅读链接与安全校验，并提供 Search、Fetch、OCR、ASR、TTS 独立接口及开源演示客户端。日志还记录自研搜索 API、V4.1-Flash-1017、原生多模态 V4.1-Flash 发布与降价，以及 V4-Pro、Responses API、三档思考强度、峰谷定价和 V3.2、V3.1、R1 等更早版本演进。

---

## 3. MacBook能“感受”你敲的字：用内置运动传感器读取键盘输入

**原文标题**: MacBooks can feel what you type: read keystrokes from the built-in motion sensor

**原文链接**: [https://github.com/ds-kimi/keytremor](https://github.com/ds-kimi/keytremor)

摘要：keytremor是一个开源项目，表明Apple Silicon MacBook内置的加速度计与陀螺仪（800Hz）在macOS 26上可被任意App无提示、无root读取。每次敲键都会使机身产生极微小的振动与扭转，不同键位扭转各异；用小型残差神经网络训练几分钟（推荐15分钟），即可从每次按键约130毫秒的振动中猜出按键，再由语言模型还原成词。在一台MacBook Air M5上采集17458个标注按键、12次会话并做留一交叉评测：双传感器首轮猜对67.9%、前三命中88.3%，经语言模型后字符恢复87.9%；仅用加速度计为38.4%，盲猜仅3.2%。陀螺仪带来的增益经错位与打乱审计确认为真实。数据全部本地保存、不上传；工具还提供record/eval/live等命令、检测占用传感器进程的防御功能，以及用触控板触觉马达干扰的实验性方案。攻击需同一人同一台机器的标注打字，跨人效果未知；该攻击源自BRUTUS论文的独立开源复现，仅限在自己的电脑上研究使用。

---

## 4. 没有家

**原文标题**: No home

**原文链接**: [https://ethanmarcotte.com/wrote/no-home/](https://ethanmarcotte.com/wrote/no-home/)

摘要：作者在做客户网站的界面设计时，屏幕上突然弹出一个此前从未出现的模态窗口，其中亮起蓝色的麦克风图标，令他一时不知所措。他先是本能地排查操作失误，随后涌起不满与恐慌：音频存在哪里？谁能访问？是否被用于模型训练？为何设计软件在录音？他索性合上电脑出门散步。回来后确认那只是权限请求，并未真正录音，虚惊一场。但他由此感慨：每个产品功能都是组织优先级与取舍的故事，值得追问团队中是否有人质疑过“监控用户”的设计。他更厌倦了长期以来的“三重博弈”——读许可协议、为关闭AI而谎称居住地、不断被索取相机、定位、局域网等权限。他说，过去几十年用电脑就像有人擅自往自己家里搬家具，现在还得检查每把椅子有没有藏麦克风。他并不只想避免一次录音，而是希望整个行业根本不会考虑这种选项。

---

## 5. Gemini 智能体

**原文标题**: Gemini Agent

**原文链接**: [https://gemini.google/overview/agent/](https://gemini.google/overview/agent/)

摘要：谷歌推出全新 Gemini 智能体（Agent），主打“个人化、主动式、强大”，将所有互动整合进一段连续对话中。用户可用语音或文字倾诉需求，通过摄像头或屏幕分享内容，并把任务交给它在后台完成，随后即可离开。快速提问、长期计划与后台任务集中在同一个聊天界面，可同时推进多件事；Gemini 会主动推送晨间简报，汇总日程及 Gmail、日历重点，并在出现日程冲突、未付账单或紧急邮件时及时提醒。它能跨应用与网页代劳：从邮件提取信息加入日历、在 Gmail 起草回复、比价找优惠。全程透明可控，用户可随时查看进度、介入或中断，发送消息、修改日历、预订或付款前均需确认。该功能免费，支持 Android、iOS、网页、macOS 和 Windows，移动端覆盖 70 多种语言；目前面向美国、加拿大、澳大利亚和韩国 18 岁以上个人谷歌账户逐步开放。原生连接 Gmail、日历、云端硬盘，在部分国家还能致电本地商家，美国可用 Google Pay 结账。原有独立对话与 Notebook 均保留，可在左侧菜单点击“Agent”启用。

---

## 6. Oxide 的技术评审

**原文标题**: Technical Review at Oxide

**原文链接**: [https://rfd.shared.oxide.computer/rfd/0801](https://rfd.shared.oxide.computer/rfd/0801)

Oxide 认为“要走得远，须一起走”，评审贯穿早期想法、RFD、架构框图、原理图到逐行代码。公司坚持“产物至上”：代码、原理图、布图、供应链都值得人亲自审视。产物形态多样，故不存在统一评审机制。价值观（按优先序）：责任（对客户与未来负责，始于自我评审）、协作（分担认知负荷、共同拥有成果、传播工程规范）、严谨（发现缺陷、边缘性能、遗漏的同类问题、过度复杂）、同理心（产物须可被读懂，最终由负责工程师决定改法）、跨领域的好奇与广博。考量因素：复杂性（区分本质与偶发，LLM 常不削减复杂性）、可理解性（避免依赖 LLM 理解自身系统、防止复杂度失控）、风险（含可逆性与失效模式）、健壮性、可验证性（警惕“表演式严谨”）。机制：自我评审（最重要，必须有人亲自读过）、RFD 评审（早期定方向）、结对评审（须注明）、异步评审（最常见）、同步走查评审（适合高风险场景如原理图评审）。反模式：直接粘贴 LLM 生成的评审意见、代码注释或回复（属个人写作），以及评审规模失当。

---

## 7. 我把《GTA Online》的加载时间缩短了 70%（2021）

**原文标题**: I cut GTA Online loading times by 70% (2021)

**原文链接**: [https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/)

作者重装《GTA Online》后发现，在线模式仍需约 6 分钟加载，而故事模式仅 1 分 10 秒，远超其他玩家反馈。在其老旧的 FX-8350 平台上测量，加载时有单个 CPU 核心被占满约 4 分钟，磁盘、网络、显卡和内存占用却几乎为零，说明瓶颈在单线程 CPU。他先用 Luke Stackwalker 做栈采样定位两处热点，再用反汇编并 dump 内存绕过代码混淆，查出原因：启动时要解析约 10MB、含 6.3 万条目的“网络商店目录”JSON，解析用的 sscanf 内部会反复调用 strlen；同时每插入一条记录都会线性遍历整个数组做哈希去重，产生近 20 亿次无意义比较。于是他编写 DLL 注入游戏，钩取 strlen（缓存长字符串的起止与长度）并跳过重复检查直接插入，加载时间从 6 分钟降到 1 分 50 秒，提速约 69.4%。文章在 Hacker News 走红后，R 星确认将修复，作者还意外获得 1 万美元悬赏奖励；更新后加载问题被彻底解决。

---

## 8. 美国网络安全公司Kryptos Logic为“捕食者”间谍软件提供代码

**原文标题**: US cybersecurity firm Kryptos Logic provided code which powered Predator spyware

**原文链接**: [https://www.lighthousereports.com/investigation/hidden-exploits/](https://www.lighthousereports.com/investigation/hidden-exploits/)

摘要：2017年WannaCry勒索软件席卷全球时，洛杉矶网安公司Kryptos Logic凭发现“停止开关”被誉为互联网救星，创始人Salim Neino还赴美国会作证，警示漏洞武器化的危险。但调查发现，该公司同时是全球零日漏洞产业的重要供应商。2020年，以色列前军情81部队指挥官Tal Dilian创办的Intellexa因安卓漏洞被谷歌修补而无法履行巨额合同，经以色列漏洞经纪人Maor Shwartz牵线，与Neino在洛杉矶达成漏洞供应与分成合作；相关内情来自股东Avraham Rubinstein在以色列提起的诉讼。其“捕食者”间谍软件借伪装新闻链接等入侵多国目标：埃及流亡政客Ayman Nour、希腊记者Thanasis Koukakis、希腊反对派高层、报人及Meta员工Artemis Seaford等，多伦多公民实验室确认了感染。文章指出，美欧监管忽视了本国漏洞供应链这一源头。

---

## 9. 已获Arm授权，本站将继续运营

**原文标题**: Permission received from Arm to keep running this site

**原文链接**: [https://arm.jonpalmisc.com/?date=20261214](https://arm.jonpalmisc.com/?date=20261214)

摘要：作者Jon宣布，因社区对下架通知的强烈反响，他已成功联系到Arm方面相关负责人，并获得许可继续运行“Jon's Arm®指令集架构参考”网站，并向广大支持者致谢，同时送上节日祝福。该站点是面向Armv8-A与Armv9-A架构文档的社区资源，原始官方文档仍可在Arm官网查阅。网站提供搜索功能（需浏览器支持WebAssembly，若在苹果“锁定模式”等被禁用环境下则无法显示搜索框，仅显示提示信息），可快速查询任意指令或系统寄存器，也可手动浏览完整列表：指令分为Base、SIMD、SVE、SME，寄存器分为AArch64与AArch32。页面注明版权为1995—2026年Arm Limited所有，Arm®、AMBA®、CoreSight®为其注册商标，本站为社区资源，与Arm Limited无关联且未获其背书。当前版本为2026.09。

---

## 10. 模拟 iOS 与 Android

**原文标题**: Simulating iOS and Android

**原文链接**: [https://peachsim.com/why](https://peachsim.com/why)

Peach 是清洁室实现的 iOS/Android 模拟器：不模拟内核与硬件，而是把未修改的应用源码编译到自研的 UIKit、SwiftUI、Foundation 等 139 个框架，再由跨平台 C++ 引擎渲染，覆盖桌面原生与浏览器（WebAssembly+WebGPU）。项目始于 2026 年 3 月，源自 React Native 模拟器，现已原样运行 130 个第三方应用，展示 305 个界面，与 iOS 27 像素差异均在 1% 内、平均 0.20%，UI 测试快 7 倍。此外：采用 64 位 WebAssembly 对齐 iOS；按动态可达性裁剪链接，二进制从 14.48MB 降到 5.49MB；React Native 原生模块由上游源码编译；Android 端用 Kotlin 与 Compose，并翻译 Android 17 的 View 框架；SDK 拆成启动模块与 160 多个延迟模块，运行时下载从 98MB 降至 9.49MB 以加速冷启动。

---

## 11. 法国财政部信息系统遭非法访问

**原文标题**: Unauthorized access to the information system of France's Ministry of Finance

**原文链接**: [https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)

摘要：法国财政部于2026年12月11日发布公告（第1323号），宣布其下属国库总司（direction générale du Trésor）的计算机系统正遭受网络攻击。12月9日至10日夜间，一名恶意攻击者利用近期曝出的某一微软应用程序的严重漏洞，非法侵入该总司的信息系统。目前，国库总司负责信息系统的团队已全面投入工作，以查明事故的具体影响范围并尽快恢复各项信息服务；相关防御措施已经采取，部分服务在调查期间被预防性下线。此项处置工作由财政部及跨部门信息系统安全机构密切协作开展。公告附有新闻联系人电话与邮箱。同期发布的其他消息还包括：公共财政总局继续加强其信息系统安全建设，以及关于官方储备资产和外汇储备的相关信息。

---

## 12. 我被黑了，从此格外重视本地安全

**原文标题**: I got hacked and now treat local security with more care

**原文链接**: [https://mrlokans.work/posts/towards-a-more-secure-local-environment/](https://mrlokans.work/posts/towards-a-more-secure-local-environment/)

摘要：作者因疏忽导致 OpenAI API 密钥泄露，账户被盗用产生约 40 美元超额账单。经排查，最可能的原因是一个月前的 pi 会话中，DeepSeek 模型读取了存放明文凭据的 .env 文件，密钥经由 LLM 路由商流转后被暴露（作者强调无法证实，责任在己）。反思过往做法：智能体长期以 YOLO 模式运行、可访问全盘；SSH 私钥明文且部分无口令；随手 curl | bash 安装脚本、未审查就安装 skills、brew 装来路不明的包。随后展开整改：吊销并轮换所有密钥，为组织与项目设置硬性额度上限和模型白名单；路由密钥限定供应商、仅零数据保留并设预算；秘密统一存放于 1Password，.env 改为只含 op:// 引用的模板，运行时注入，部分基础设施用 SOPS+age，SSH 私钥交由 1Password agent 并经 Touch ID 授权；Claude Code 配置 deny 规则屏蔽敏感文件与命令，pi 仅在沙箱中运行并经本地代理记录网络访问；供应链方面核对三万台包版本与 144 起供应链事件无匹配，npm/pnpm/uv 设置发布冷却期，MCP 固定版本、钩子阻止 curl | sh 与未固定安装，审查 Homebrew、容器与 GitHub Actions 全部 SHA 固定；并以 chezmoi 管理 dotfiles，gitleaks 预提交钩子扫描全部仓库历史，删除含密钥的会话记录。作者坦言仍非绝对安全，但已远胜从前。

---

## 13. Microsoft 365 服务性能下降

**原文标题**: Service Degradation on Microsoft 365

**原文链接**: [https://status.cloud.microsoft/#2026-12-14](https://status.cloud.microsoft/#2026-12-14)

摘要：该内容为微软服务运行状况（Service Health）状态页面的抓取结果，标题提示 Microsoft 365 出现服务降级（性能下降）问题，即部分服务可能无法正常访问或响应异常。但页面正文仅显示“需要启用 JavaScript 才能运行此应用”的提示，说明该状态页依赖脚本动态加载，在抓取或禁用 JavaScript 的环境下未能呈现具体受影响的服务、区域、发生时间、严重程度及修复进展等关键信息。因此目前无法从该页面获取故障的具体细节。建议启用 JavaScript 或使用官方 API、Microsoft 365 管理中心的服务健康面板查看实时更新；若企业用户受到影响，可关注微软官方公告、服务消息中心（Message Center）以及社交渠道的状态更新，以获取恢复时间与处置说明。

---

## 14. 蚁群模拟

**原文标题**: Ant Colony Simulation

**原文链接**: [https://antcolonysimulation.com/](https://antcolonysimulation.com/)

摘要：所给文本仅有标题“Ant Colony Simulation”及其重复，正文未提供任何具体内容，因此无法提取实际要点、数据或结论。从题目本身看，该主题通常指通过计算机建模模拟蚂蚁群体的行为，例如借助信息素（外激素）标记路径、个体间的间接通信与自组织机制，来再现蚂蚁觅食、路径选择与巢穴建设等群体智能现象，此类方法亦常用于蚁群算法等优化问题的研究。如需准确概括，请补充文章正文内容。

---

## 15. 周末过后，HashiCorp HCP Terraform 仍未恢复

**原文标题**: HashiCorp HCP Terraform is still down after the weekend

**原文链接**: [https://status.hashicorp.com](https://status.hashicorp.com)

摘要：HashiCorp 状态页显示，因发现未授权访问，HCP Terraform（原 Terraform Cloud）环境被暂停服务，目前正筹备恢复，预计于2026年12月14日（周一）美东时间晚8点／太平洋时间下午5点重新上线；恢复后将新增机制，需客户手动重新启用所属租户的操作，由其自主决定何时恢复业务。该事件已持续5天，仍在调查中，影响 HCP Terraform 与 HCP Waypoint。同时，HCP Infragraph 快照服务已降级3天：既有数据仍可查询，但新的快照调度会失败。HCP Vault Dedicated 亦降级3天：现有集群可正常运行、灾备切换仍可用，但客户无法从备份恢复、无法在灾备切换后切回原集群，也无法新建、扩容集群或升级。状态页还列出 Portal、API、Boundary、Consul Dedicated（22个组件）、Packer、Vault Radar、Registry、Releases 等组件，覆盖 AWS 与 Azure 多个区域。

---

## 16. Show HN：Grad——面向开发者的开源后训练（post-training）技术栈

**原文标题**: Show HN: Grad – open-source post-training stack for developers

**原文链接**: [https://github.com/gradiated/grad](https://github.com/gradiated/grad)

Grad 是一套开源（MIT）的大模型后训练工具链，核心思路是把生产环境的真实调用轨迹转化为专注单一任务的小模型（1亿至270亿参数）。作者称，在模型路由、安全分类、决策判断、向量嵌入等场景中，小模型配合恰当上下文可优于前沿大模型，成本与延迟低约100–1000倍。它提供 CLI 管理训练任务，并内置训练配方（SFT、Router、DecisionModel，以及即将推出的 DPO、GRPO、Cartridge、Embedding、Distill），可从 Hugging Face、JSONL/Parquet 或 Langfuse、LangSmith、Braintrust、PostHog 等追踪平台导入数据。训练前用 --plan 预估成本，示例训练仅约 0.02 美元；产物可一键部署到 Gradiated 云端，或下载 LoRA 权重用 vLLM/SGLang 自行推理。还可通过 Trainer API 自定义训练循环（GRPO、DAPO、Dr. GRPO、GKD、SDFT 等），并提供 Python/TypeScript/Go/Rust SDK。支持本地运行（grad local up）、Kubernetes 自托管（仅依赖 Postgres、S3、Redis）或托管服务。项目仍处 Beta，接口可能变动。

---

## 17. YC W25 企业 AgentJam 上线发布：让你的智能体与网上任意智能体对话

**原文标题**: Launch HN: AgentJam (YC W25) – Allow your agent to speak to any agent on the web

**原文链接**: [https://agentjam.com](https://agentjam.com)

摘要：本文是 Hacker News 上的创业发布帖（Launch HN），介绍由 YC W25 加速的 AgentJam。其核心理念是打破智能体之间的壁垒，让用户的 AI 智能体能够与网页上的其他任意智能体相互通信与协作。帖内展示了产品界面中的典型任务片段：客服场景下“客户在大型工作区导出 CSV 时超时”，代码智能体已完成工作、可开启全新沙箱并提交第 #482 号拉取请求。平台强调把已完成的工作委派给“生产就绪”的智能体，即将复杂任务交给那些自带沙箱环境、专属技能和评测（evals）的专家型智能体，而不合适时也可交回人工处理，从而实现多智能体分工与协作。

---

## 18. Google Antigravity CLI：3.5 小时为一篇 25 MB 后台任务日志写入 287 GB

**原文标题**: Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log

**原文链接**: [https://github.com/google-antigravity/antigravity-cli/issues/1641](https://github.com/google-antigravity/antigravity-cli/issues/1641)

摘要：Antigravity CLI（agy）1.5.11 中，被转为后台运行且长期不退出的命令（如每秒重绘状态的测试运行器），其输出文件 ~/.gemini/.../tasks/task-N.log 会被每秒整体截断重写，而非追加写入。文件虽仅增长到约 25 MB，进程累计写入却达 287 GB；/proc/<pid>/io 显示 10 秒写入 252 MB。多位用户在 1.5.23、1.5.27、1.5.30 及 Windows、macOS、Termux 上复现：稳态写入速率约等于日志大小×1/秒，总写入量随运行时长呈平方级增长（dev server 8 小时可达约 400 GB）。根因为 LogProgress 使用 ReadFile+WriteFile 全量重写，未用 O_APPEND；日志结束还会再复制一份到 steps/N/output.txt。SQLite WAL 放大（#1486）为次要因素。块设备层测量证实写入确实落到 NVMe，构成 SSD 磨损风险，且目前无任何配置可限制或关闭任务日志持久化。

---

## 19. 研究发现Agent Orange暴露与越战老兵骨髓增生异常综合征风险升高相关

**原文标题**: Agent Orange associated with higher myelodysplastic syndromes in Vietnam vets

**原文链接**: [https://news.med.miami.edu/agent-orange-exposure-higher-risk-myelodysplastic-syndromes-vietnam-veterans/](https://news.med.miami.edu/agent-orange-exposure-higher-risk-myelodysplastic-syndromes-vietnam-veterans/)

摘要：美国迈阿密大学西尔维斯特综合癌症中心研究团队在2026年美国血液学会年会上公布，基于退伍军人事务部"百万退伍军人计划"的一项覆盖逾30万名越战老兵的研究显示，自我报告的Agent Orange（橙剂）暴露者发展为骨髓增生异常综合征（MDS）的几率高出约30%。研究在306,265名越战老兵中识别出353例入组后发生MDS者，并与1,343名匹配对照比较：暴露率为62%对56%；在调整年龄、性别、种族与族裔及吸烟史后，暴露者风险仍高出约30%。此外，服役于海军陆战队者的MDS几率比陆军服役者高52%，可能与陆战队在喷洒最严重的I Corps地区的部署模式及更集中的地面战斗暴露有关，尚待进一步研究。此前由Sekeres医生主导的一项针对2,100名血细胞异常患者的研究发现，橙剂暴露者确诊年龄更轻、细胞遗传学风险更差、分子复杂性更高。研究者指出，MDS由骨髓中异常造血细胞干扰正常血细胞生成所致，可进展为急性髓系白血病，其发生与DNA损伤性因素引发的基因突变累积有关。该成果逐步强化了橙剂暴露与MDS的关联证据。

---

## 20. 德语，要不要？

**原文标题**: German, Anyone?

**原文链接**: [https://www.science.org/content/blog-post/german-anyone](https://www.science.org/content/blog-post/german-anyone)

无法访问该文章链接

---

## 21. 不用神经网络的图像生成：一种概率方法

**原文标题**: Generating Images Without Neural Networks: A Probabilistic Approach

**原文链接**: [https://medium.com/@sofiane.beloucif.contact/generating-images-without-neural-networks-a-probabilistic-approach-3a4ed5771a69](https://medium.com/@sofiane.beloucif.contact/generating-images-without-neural-networks-a-probabilistic-approach-3a4ed5771a69)

无法访问该文章链接

---

## 22. An offline computer fed through a webcam data diode

**原文标题**: An offline computer fed through a webcam data diode

**原文链接**: [https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html](https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html)

文章之前已经处理过

---

## 23. GPUI Kit 1.0 正式发布

**原文标题**: GPUI Kit 1.0

**原文链接**: [https://github.com/longbridge/gpui-kit/releases/tag/v1.0.0](https://github.com/longbridge/gpui-kit/releases/tag/v1.0.0)

GPUI Kit 推出首个稳定版 1.0.0，其自身公共 API 自此遵循语义化版本：1.x 仅新增功能与修复缺陷，破坏性变更留待 2.0；GPUI 升级只进入次版本并在发布说明中列出迁移步骤。默认后端由 gpui-pre 快照切换为官方独立 GPUI 0.3.0（gpui-pre 特性名保留但指向官方 crate），可选的 GPUI Fast 后端升级至 0.1.23，两套后端共用同一套 API。主要破坏性变更：IconName 标记 #[non_exhaustive] 并新增 WholeWord；图标数据需启用新的 bundled 特性；Colorize::mix 各通道混合权重统一；Sheet::title 要求 'static；GPUI Shell 的 set_props 不再回滚嵌套对象的原地修改。行为变更包括只读输入清空撤销历史、多行粘贴转为空格、键盘移动焦点时自动滚动、SidebarMenu::children 改为追加等。新增 gpui_kit::driver 脚本驱动、全词搜索、TextView::on_selection_change、Field::error、Button::active 等能力，并全面增强无障碍支持，界面文案扩展至 13 种语言。

---

## 24. 告诉国会：反对对开源模型实施身份查验

**原文标题**: Tell Congress: No ID Checks for Open Models

**原文链接**: [https://osaidefense.org/campaigns/stop-the-trace-act/](https://osaidefense.org/campaigns/stop-the-trace-act/)

摘要：2026年12月9日，众议员Josh Gottheimer与John Moolenaar提出H.R. 11301号法案，即"TRACE法案"。该法案要求托管相关AI模型的网站在用户下载前收集其姓名、国籍、所属机构以及经核验的电子邮箱和电话号码；上传受管模型的个人则须提交政府身份证件。适用范围涵盖来自"受关注外国实体"的模型及其衍生版本，包括通过微调、合并或量化生成的版本，因此美国开发者自制的版本也可能被纳入。商务部长可设定模型规模门槛，并可在任何时间新增指定对象。网站还须记录下载者身份、时间、IP地址等信息，尽管法案对数据用途有所限制。小型托管平台将承担与大型平台相同的义务。该法案目前处于众议院能源和商业委员会，尚未成为法律。

OSAI Defense认为，对外国AI模型的安全担忧应严肃对待，但要求所有下载者实名登记是错误做法；规则应针对有害行为，保障发表、研究和改进开源模型的权利，不应让匿名研究者与小型社区托管平台成为针对外国政府的规则的牺牲品。该组织呼吁公众用约两分钟时间致电或致信自己的联邦众议员，要求反对该法案现行版本，并在其他立法中不予支持同类身份与登记要求。页面提供了致电脚本与邮件模板。

---

## 25. Postgres 分支，一个接一个

**原文标题**: One Postgres branch after another

**原文链接**: [https://boringsql.com/posts/how-postgresql-branching/](https://boringsql.com/posts/how-postgresql-branching/)

PG18 的 file_copy_method = clone 能用 reflink 在 212 毫秒内克隆 6 GB 数据库，但要求源库无任何会话连接。作者把该检查改成警告后克隆成功、数据完好，却并不安全：pg_xact 与 pg_wal 为全集群共享，源库提交会让新库凭空多出数据；逐个文件克隆还可能让堆与索引取自不同时刻，而崩溃恢复缺少重做起点无从修复。于是有两条路：一是让源静止，用冻结过的模板库（VACUUM FREEZE ANALYZE、禁止新连接）在 pytest 中克隆出隔离测试库；二是给整个数据目录做快照，让它自带事务状态与 WAL，启动时靠崩溃恢复保持一致，即“分支”：ZFS 快照加克隆启动第二个实例、Docker 挂载克隆数据集，或暂停流复制副本后 reflink 再提升。代价是每分支多一个独立进程，但源库无需停写；文中还提醒 ZFS 2.2.1 默认关闭块克隆。

---

## 26. DeepSeek V4.1 Flash 1214 使用一小时后观察

**原文标题**: DeepSeek v4.1 Flash 1214 after an hour of use

**原文链接**: [https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214)

摘要：DeepSeek V4.1 Flash 1214 是深度求索于 2026 年 12 月 14 日发布的面向编程智能体与计算机操作的模型，支持并行调用工具，官方称多步编码与终端任务完成时间优于 Flash 1017。上下文中 104.8 万 token，最多输出 39.3 万 token，输入支持文本与图像、输出仅文本，并支持工具调用与结构化输出。标价为每百万 token 输入 0.018 美元、输出 0.45 美元、缓存读取 0.004 美元。OpenRouter 上共 9 家供应商，包括 DeepSeek、Relace、Inferact vLLM、Cloudflare、Crusoe、Tenstorrent、Featherless、Parasail 等；最高吞吐 231 tok/s（Crusoe），最低延迟 0.44 秒（Inferact vLLM），实付均价约输入 0.0099、输出 0.553 美元。近三日在线率 99.99%、可用率 99.72%，GPQA 约 89%、TCF 约 98%–100%。流量最大的应用有 pi、Strix、Hermes Agent、Claude Code、omp；该模型暂不支持欧盟区内路由。

---

## 27. GitHub Sponsors 仍未向开源开发者支付数千美元款项

**原文标题**: GitHub Sponsors is still not paying thousands of dollars to open source devs

**原文链接**: [https://tadhglewis.dev/github-sponsors-not-paid/](https://tadhglewis.dev/github-sponsors-not-paid/)

作者 Tadhg Lewis 于 2025 年 7 月 24 日收到 Tailscale 首笔 A$750 赞助，却因账户被静默置为“手动打款”状态而拖延 131 天才到账，远超 GitHub 服务条款承诺的 60 天，也超出 Stripe Connect 对多数国家 90 天的上限；他虽收到“审核通过”邮件，却仍被卡住，只有在社区开支持工单（#180328）并在 Twitter 催促后才拿到钱。与之对比，@hyperknot 的 1000 美元捐款被扣手续费一事在 Hacker News 引发舆论后迅速修复。作者多次联系 COO@cassidoo 及 @ashleywolf 等高管均被无视。他统计至少有 13 位开发者遭遇同一 bug，涉及逾 A$5,553 未付或极晚到账，实际总额可能达数万美元；Sponsors 板块 11 个讨论中有 5 个涉及资金损失。他要求 GitHub 结清欠款、修复根因、公布事故复盘、解释 60 天与 90 天之矛盾，并批评 GitHub 连最基本的社区讨论分流都未做好。

---

## 28. 300 万个开放权重模型，以及打开其中一个看看里面有什么

**原文标题**: 3M open-weight models, and what's inside one

**原文链接**: [https://ngrok.com/blog/open-weight-models](https://ngrok.com/blog/open-weight-models)

摘要：开放权重模型指实验室公开权重、任何人可下载、修改并自行运行的模型；但按开源倡议组织（OSI）的定义还需公开训练代码与数据，极少实验室做到。截至 2026 年 12 月，Hugging Face 收录超 300 万个公开模型，约为两年前的三倍，最佳开放模型已追平 2026 年 4 月最佳闭源模型（约落后 8 个月）。阿里 Qwen 团队上传 471 个模型，社区却为其单一模型 Qwen3.5 9B 做出 3,821 个衍生版本，Qwen 系列衍生模型超 18 万；Airbnb、Pinterest 等公司已低成本使用它们。权重就是训练中冻结的数十亿小数，模型并不存储网页，答案始终由权重生成。作者以约 1.5TB、7530 亿参数的 GLM 5.3 为例：权重按 safetensors 格式分表存放（282 个文件、59,585 张表），每张表记录名称、dtype（BF16）、shape 与 data_offsets；用 HTTP Range 请求或 curl 只读几十字节头部即可看清结构，无需下载全部数据。

---

## 29. 逼学生先建立模型

**原文标题**: Force People to Form Models

**原文链接**: [https://bugsingrass.substack.com/p/some-things-i-noticed-taing](https://bugsingrass.substack.com/p/some-things-i-noticed-taing)

作者今年担任电子学课程助教，并为工程系教师招聘提供反馈。他最欣赏的教学演示是：讲完原理后立刻提问"那么在这种情境下会遇到什么"，让听众先自己推断、再一起讨论修正。他认为这很巧妙——不先建立模型就无从更新模型，让学生自己推导出推论，比直接灌输完整知识更有效，也能让老师看清学生错在哪里。

助教中他困惑又难过地发现：许多人不会解决问题，或因情绪障碍不敢尝试；不少高年级理工科学生不会把问题拆成小步骤，电路不通时只凭模糊的模式匹配套用相近解法，而不回头排查实际情况；有学生坚信自己解不出简单代数题，实际讲一讲就能做，只是不敢动手。作者反思这可能源于早年"被推下墙"或缺乏理由去理解的经历：好奇心是一个反馈回路，聪明人撞到的墙更少，提问因此被奖励；当思考得不到回报，人就会主动少想。他也想起自己脑子发木时听朋友讲运算放大器同样卡住，担心是否也在让学生撞墙。

由此他领悟到"信心是第一步"。面对一门有难度的数学课，他改用五分钟计时法，假定题目百分之百可解并全力投入，效果显著，至今仍在沿用。

---

## 30. HN 展示：能启动 Linux 的 SVG

**原文标题**: Show HN: SVG that boots Linux

**原文链接**: [https://svglinux.pages.dev](https://svglinux.pages.dev)

作者仿照 Simon Willison 的「鹈鹕骑自行车」AI 模型评测法，提出一个更难的挑战：让模型生成一个自包含的 SVG 文件，并能在其中启动一台完整的、带网络功能的 Linux 虚拟机。据称 GPT 6.3 Astra（xhigh 档）经过两小时多的工作产出了这一成果：内嵌 Linux 6.8.12 内核与 Debian 13.8 根文件系统，借助 WebAssembly 模拟 x86 架构，具备完整网络能力，可在其中执行 apt install vim 等操作。该 SVG 会在浏览器中下载约 114 MB 数据，运行速度极慢。作者自评：极慢、极无意义，但极其精彩，并公开了所用的提示词。

---

