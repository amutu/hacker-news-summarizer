# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-11.md)

*最后自动更新时间: 2026-12-11 06:43:09*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 2 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 3 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 4 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 5 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 6 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 7 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 8 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 9 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 10 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 11 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 12 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 13 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 14 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 15 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 16 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 17 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 18 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 19 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 20 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 21 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 22 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 23 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 24 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 25 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 26 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 27 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 28 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 29 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 30 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 31 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 32 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 33 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 34 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 35 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 36 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 37 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 38 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 39 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 40 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 41 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 42 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 43 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 44 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 45 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 46 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 47 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 48 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 49 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 50 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 51 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 52 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 53 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 54 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 55 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 56 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 57 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 58 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 59 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 60 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 61 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 62 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 63 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 64 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 65 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 66 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 67 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 68 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 69 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 70 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 71 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 72 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 73 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 74 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 75 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 76 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 77 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 78 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 79 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 80 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 81 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 82 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 83 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 84 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 85 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 86 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 87 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 88 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 89 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 90 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 91 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 92 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 93 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 94 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 95 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 96 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 97 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 98 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 99 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 100 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 101 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 102 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 103 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 104 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 105 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 106 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 107 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 108 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 109 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 110 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 111 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 112 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 113 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 114 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 115 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 116 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 117 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 118 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 119 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 120 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 121 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 122 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 123 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 124 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 125 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 126 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 127 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 128 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 129 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 130 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 131 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 132 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 133 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 134 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 135 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 136 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 137 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 138 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 139 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 140 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 141 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 142 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 143 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 144 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 145 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 146 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 147 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 148 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 149 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 150 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 151 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 152 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 153 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 154 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 155 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 156 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 157 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 158 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 159 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 160 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 161 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 162 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 163 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 164 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 165 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 166 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 167 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 168 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 169 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 170 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 171 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 172 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 173 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 174 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 175 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 176 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 177 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 178 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 179 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 180 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 181 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 182 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 183 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 184 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 185 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 186 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 187 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 188 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 189 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 190 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 191 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 192 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 193 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 194 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 195 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 196 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 197 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 198 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 199 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 200 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 201 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 202 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 203 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 204 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 205 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 206 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 207 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 208 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 209 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 210 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 211 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 212 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 213 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 214 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 215 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 216 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 217 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 218 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 219 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 220 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 221 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 222 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 223 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 224 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 225 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 226 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 227 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 228 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 229 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 230 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 231 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 232 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 233 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 234 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 235 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 236 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 237 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 238 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 239 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 240 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 241 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 242 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 243 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 244 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 245 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 246 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 247 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 248 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 249 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 250 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 251 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 252 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 253 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 254 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 255 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 256 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 257 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 258 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 259 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 260 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 261 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 262 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 263 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 264 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 265 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 266 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 267 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 268 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 269 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 270 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 271 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 272 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 273 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 274 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 275 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 276 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 277 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 278 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 279 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 280 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 281 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 282 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 283 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 284 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 285 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 286 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 287 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 288 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 289 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 290 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 291 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 292 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 293 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 294 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 295 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 296 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 297 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 298 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 299 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 300 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 301 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 302 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 303 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 304 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 305 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 306 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 307 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 308 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 309 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 310 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 311 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 312 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 313 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 314 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 315 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 316 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 317 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 318 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 319 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 320 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 321 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 322 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 323 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 324 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 325 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 326 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 327 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 328 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 329 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 330 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 331 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 332 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 333 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 334 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 335 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 336 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 337 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 338 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 339 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 340 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 341 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 342 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 343 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 344 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 345 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 346 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 347 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 348 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 349 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 350 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 351 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 352 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 353 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 354 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 355 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 356 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 357 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 358 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 359 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 360 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 361 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 362 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 363 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 364 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 365 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 366 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 367 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 368 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 369 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 370 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 371 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 372 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 373 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 374 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 375 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 376 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 377 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 378 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 379 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 380 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 381 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 382 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 383 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 384 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 385 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 386 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 387 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 388 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 389 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 390 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 391 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 392 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 393 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 394 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 395 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 396 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 397 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 398 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 399 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 400 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 401 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 402 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 403 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 404 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 405 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 406 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 407 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 408 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 409 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 410 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 411 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 412 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 413 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 414 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 415 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 416 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 417 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 418 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 419 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 420 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 421 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 422 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 423 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 424 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 425 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 426 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 427 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 428 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 429 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 430 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 431 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 432 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 433 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 434 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 435 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 436 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 437 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 438 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 439 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 440 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 441 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 442 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 443 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 444 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 445 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 446 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 447 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 448 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 449 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 450 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 451 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 452 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 453 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 454 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 455 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 456 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 457 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 458 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 459 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 460 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 461 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 462 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 463 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 464 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 465 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 466 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 467 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 468 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 469 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 470 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 471 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 472 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 473 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 474 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 475 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 476 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 477 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 478 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 479 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 480 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 481 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 482 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 483 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 484 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 485 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 486 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 487 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 488 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 489 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 490 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 491 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 492 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 493 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 494 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 495 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 496 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 497 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 498 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 499 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 500 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 501 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 502 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 503 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 504 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 505 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 506 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 507 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 508 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 509 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 510 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 511 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 512 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 513 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 514 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 515 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 516 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 517 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 518 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 519 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 520 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 521 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 522 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 523 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 524 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 525 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 526 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 527 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 528 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 529 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 530 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 531 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 532 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 533 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 534 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 535 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 536 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 537 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 538 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 539 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 540 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 541 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 542 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 543 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 544 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 545 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 546 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 547 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 548 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 549 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 550 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 551 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 552 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 553 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 554 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 555 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 556 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 557 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 558 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 559 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 560 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 561 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 562 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 563 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 564 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 565 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 566 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 567 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 568 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 569 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 570 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 571 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 572 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 573 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 574 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 575 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 576 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 577 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 578 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 579 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 580 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 581 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 582 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 583 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 584 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 585 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 586 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 587 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 588 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 589 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 590 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 591 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 592 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 593 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 594 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 595 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 596 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 597 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 598 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 599 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 600 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 601 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 602 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 603 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 604 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 605 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 606 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 607 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 608 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 609 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 610 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 611 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 612 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 613 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 614 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 615 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 616 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 617 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 618 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 619 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 620 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 621 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 622 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 623 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 624 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 625 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 626 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 627 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
