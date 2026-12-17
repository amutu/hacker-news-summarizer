# Hacker News 热门文章摘要 (2026-12-18)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. Mistral 5 Nano 与 Flash

**原文标题**: Mistral 5 Nano and Flash

**原文链接**: [https://mistral.ai/news/mistral-5/](https://mistral.ai/news/mistral-5/)

Mistral AI联合NVIDIA（Nemotron联盟）发布Mistral 5预览版两款开源模型。Nano为95B参数（7B激活），约为前沿模型十分之一大小，单张Hopper GPU即可运行，宣称每美元智能最高的开源模型，擅长智能体化网络安全防御与漏洞修补；Flash为422B（24B激活），AA智能指数40.4，性能对标DeepSeek、GLM、Qwen，兼顾智能、速度、成本与可信度。两者采用Mistral Ecosystem Open-Weight 5许可（修改版MIT），可从Hugging Face、OpenRouter及官方平台获取；Flash定价输入0.21、输出0.60美元/百万token，Nano约为一半。内部评测显示，Flash在200个真实PR编码任务中解决率由Devstral 2的6%、Large 4的60%升至77%，并在前端设计、3D生成、办公与金融、物理（CritPt）、芯片设计（CVDP）及CAD等场景领先多数开源模型；Surge AI盲测胜率达68%对Kimi K3.1。安全上拒绝恶意请求率居开源前沿之首，合法红队用途须经KYC审核申请。

---

## 2. RedHat Keycloak 中评分 9.6 的 CVE 漏洞正遭在野利用

**原文标题**: 9.6 CVE in RedHat's Keycloak actively being exploited

**原文链接**: [https://nvd.nist.gov/vuln/detail/cve-2026-127227](https://nvd.nist.gov/vuln/detail/cve-2026-127227)

摘要：原文页面仅显示“NVD - Home”（美国国家漏洞数据库首页），未提供正文内容，可获取信息主要来自标题：Red Hat 相关组件 Keycloak（开源身份与访问管理／单点登录系统）存在一个 CVSS 评分 9.6 的高危／严重级 CVE 漏洞，且该漏洞已被安全人员发现在真实环境中被主动利用（in-the-wild exploitation），而非仅停留在概念验证阶段。9.6 的高分通常意味着攻击者可在无需复杂条件或较低权限的情况下造成严重危害，如身份伪造、权限提升或访问令牌窃取等，进而危及以 Keycloak 作为统一认证入口的业务系统。由于缺少具体 CVE 编号、受影响版本和修复补丁等细节，建议管理员前往 NVD、Red Hat 客户门户／安全公告（RHSA）及 Keycloak 官方发布渠道核实对应漏洞编号与影响范围，尽快升级至已修复版本，启用临时缓解措施，并排查日志中的异常认证与令牌使用情况。

---

## 3. C-22法案通过，是加拿大的世代性错误

**原文标题**: Bill C-22's passage is a generational mistake

**原文链接**: [https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake)

2026年12月9日，加拿大众议院通过《合法访问法》（C-22法案），否决参议院多项关键隐私保障，法案将退回参议院迅速通过，御准可能在休会前完成。该法案允许政府要求电子服务商记录用户的行踪与活动，并可发布永久保密、可续签的命令，企业不得告知用户，也没有公开登记。政府仅接受一项修正，使服务商更容易拒绝危及自身服务安全的命令，但拒绝了禁止削弱加密的命令、必要性与比例性要求及年度公开报告。此外，法案强制服务商在无犯罪嫌疑下保存所有用户长达六个月的元数据，新增大量敏感数据，加剧泄露与AI网络攻击风险。法院此前在R诉Spencer（2014）、R诉Bykovets（2024）中认定此类信息受宪章隐私保护，未来很可能提起挑战。OpenMedia执行总监哈特菲尔德批评政府与公共安全部长，称逾1.3万名会员要求修改或撤回法案，26个组织曾致函卡尼干预未果，2027年将支持宪章诉讼并教育公众应对。

---

## 4. 谷歌搜索超过30条结果强制要求登录

**原文标题**: Google Search now forcing login after 30 results

**原文链接**: [https://www.seroundtable.com/google-search-login-30-results-42783.html](https://www.seroundtable.com/google-search-login-30-results-42783.html)

摘要：自2026年12月16日起，谷歌搜索对未登录用户设置了“登录墙”：查看第4页（即第30条结果之后）时，会跳出“请登录以验证您是人类并查看更多结果”的提示，前3页仍可正常浏览。此变动主要影响桌面端，移动端不受影响，并直接冲击各类SEO排名追踪与数据抓取工具。AccuRanker表示第31至100名只能沿用上次抓取数据， increasingly陈旧；DataforSEO建议开发者重新评估对第3页以后数据的依赖；Semrush称付费方案的top 100追踪照常，但Organic Research与Domain Analytics当日暂停更新，次日逐步恢复15个数据库；Keyword.com称将继续抓取前30名，30名以下保留旧排名，暂不标为“未排名”。SerpApi也承认部分Light Search API请求超30位失败。文章指出，此举与谷歌近期打击抓取、加强人机验证及测试goto跳转等措施有关，并非专门针对SEO工具，且恰逢谷歌2026年12月核心更新期间。

---

## 5. 告别 Electron：基于 Rune 的原生桌面与网页

**原文标题**: Goodbye Electron: Native desktop and web on Rune

**原文链接**: [https://opencode.ai/changelog/v2.6.0](https://opencode.ai/changelog/v2.6.0)

OpenCode 桌面端与内嵌 Web 端弃用 Electron/SolidJS，改用 Rust 编写的 Rune 运行时：启动不再依赖 Chromium，速度最高提升 100 倍，约占 40MB CPU/90MB GPU，安装包最多缩小 40%，可自动迁移升级。GUI 插件转向 Psychoscript（免构建 JS 加 plugin.toml 清单），旧插件需改用 @opencode/plugin/gui-experimental/*。新功能包括自动化工作台与原地编辑（取消 30 秒上限）、按官方默认自动压缩上下文（Claude 约 367k、OpenAI 500k）、子代理默认嵌套两层、全新侧边栏与标签页（可拖出为独立窗口、恢复已关闭窗口）、最多 16 张参考图与实时视频生成进度、GPT-6.3 Astra 专用提示词与缓存统计、浏览器沙箱与静音控制、二进制增量更新与 AppImage 自动更新、MCP 服务器技能与网关登录。破坏性变更：移除旧侧边栏、收件箱与标签分组，链接默认由系统浏览器打开，要求 macOS 13+/Windows 10 1803+/glibc 2.31+ 并在后台下载约 134–186MB 浏览器引擎，Web UI 需支持 WASM JSPI 的新浏览器且改为无 Cookie 配对，部分环境变量被移除，SQLite 迁移仅向前。

---

## 6. AI公司终于说出了那句不便明言的话

**原文标题**: AI companies said the quiet part out loud

**原文链接**: [https://coryalthoff.com/essays/ai-companies-finally-said-the-quiet-part-out-loud](https://coryalthoff.com/essays/ai-companies-finally-said-the-quiet-part-out-loud)

摘要：作者Cory Althoff（2026年12月17日）质疑科技巨头关于AI即将超越人类、大规模取代工作的夸张叙事。马斯克曾在达沃斯称最快一两年内就会出现超越人类的AI，作者最初也一度担心六个月后岗位消失，但随模型不断发布，他发现执行力提升很快，替代人类判断却并未发生。他认为真正的动机可能是对自身商业模式与万亿估值缺乏信心：谷歌、亚马逊、微软、Meta今年资本支出预计达7250亿美元，同比增77%，而中国的开源模型（如DeepSeek）在价格上不断压低，用户又缺乏黏性，在Claude、ChatGPT、Gemini之间频繁切换。Anthropic CEO对《时代》表示，把主要AI公司合并成一个实体是“值得考虑”的20个设想之一，说明其并不确信自己在稳赢。作者强调自己并不反AI，日常就在用，反对的是“AI六个月抢走所有工作”的说法，因为它加剧焦虑、令人放弃学习，不如主动培养AI素养以适应新经济。

---

## 7. Claude 猜想（Claude Conjectures）

**原文标题**: Claude Conjectures

**原文链接**: [https://www.anthropic.com/conjectures](https://www.anthropic.com/conjectures)

Anthropic 宣布“Claude 猜想”项目：其分子生物学团队过去两个月与数千个 Claude 智能体协作，在公开的基因组与蛋白质结构数据（含自研数据库 mgdb，现开放为 Claude 连接器）中挖掘出数以万计的候选发现，并精选出数百条整理为开放目录。每条“猜想”均有较强证据支撑但未经实验验证，附有证据、意义说明与研究建议，并配套最高 1 亿美元的资助计划供科学家申请。亮点包括：以八字母而非三字母为单位读取的遗传密码、人脑中此前被忽视的基因、可用于医学的天然基因编辑器、可能导致病毒感染后自身免疫疾病的新 RNA 剪接方式、鲨鱼新型嗅觉受体基因家族等。方法上包括“基因组凝视”（不借助专业软件直接从原始 DNA 识别模式）、新开源的蛋白质结构比对工具 VIA-align（精度接近慢速工具、速度接近快速工具），以及多智能体分工、互相质疑与复现的流程。Anthropic 已在自家实验室验证其中四条，成果另发技术论文。多位外部科学家给予积极评价。

---

## 8. 1Password 自动填充泄露姓名、邮箱与部分银行卡号

**原文标题**: 1Password autofill leaked name, email and partial card numbers

**原文链接**: [https://www.terra.security/blog/1leak-1password-autofill-leak](https://www.terra.security/blog/1leak-1password-autofill-leak)

Terra 研究人员发现，1Password 浏览器扩展的内联自动填充菜单在保险库解锁时可被任意网页读取，泄露姓名、邮箱及银行卡首末四位。网页虽无法读取封闭 shadow root 内的内容，但可用 elementFromPoint 探测菜单位置与高度；因菜单会随输入过滤而变短，页面可逐字符暴力猜测并推断内容，每次仅需一帧渲染。隐藏手法源自 Marek Tóth 的 DOM 点击劫持研究（DEF CON 33）。实测约 15 秒获取 3 张卡的数字，30 秒内得到完整邮箱，全程无需用户交互，与官方"网页无法直接访问用户信息"的说法相悖。时间线：2026 年 10 月经 HackerOne 报告（版本 8.12.41.1）；12 月 1 日 8.12.48.25 改为按条目标题匹配，修复卡号泄露；12 月 15 日 8.12.50.20 移除姓名匹配，但官方决定保留邮箱字段匹配，"在自动填充建议中显示邮箱和用户名"设置默认开启，因此邮箱仍会泄露。建议尽快升级扩展，并手动关闭该设置。

---

## 9. YC W22 公司 Sprites 招聘 AI Harness 工程师（旧金山）

**原文标题**: Sprites (YC W22) is hiring an AI harness engineer in San Francisco

**原文链接**: [https://www.workatastartup.com/jobs/131519](https://www.workatastartup.com/jobs/131519)

摘要：该招聘信息发布于 Y Combinator 官方求职平台 Work at a Startup，招聘方为 Sprites，一家入选 YC 2022 年冬季批次（W22）的创业公司。岗位名称为 AI Harness Engineer（AI 框架/工具链工程师），工作地点在美国旧金山，属于 AI 方向的技术工程职位，核心工作是为 AI 系统搭建配套的 harness，即运行、调度、测试与评估所需的框架与工具链。需注意，原文内容仅为职位标题与来源信息，并未提供职责细则、任职要求、薪资范围、团队情况及具体投递方式等；有意应聘者可通过 YC 的 Work at a Startup 平台搜索该公司并查看完整职位描述后直接申请。

---

## 10. 高压氢化物中的超导电性在冰点附近获得证实

**原文标题**: Superconductivity in high-pressure hydrides confirmed near the ice point

**原文链接**: [https://www.mpic.de/6132695/superconductivity-in-high-pressure-hydrides](https://www.mpic.de/6132695/superconductivity-in-high-pressure-hydrides)

马克斯·普朗克化学研究所（美因茨）与马克斯·普朗克结构与动力学研究所合作，在镧‑钪氢化物中重现了可重复的近冰点超导。此前有团队称在200 GPa以上实现近室温超导，另有研究未能得到超导，结果相互矛盾，凸显超高压实验步骤繁琐、样品装载依赖手工技艺而难以复现。新方法将超高压钻石对顶砧技术与聚焦离子束（FIB）精密微加工相结合：由计算机控制从块体前驱体LaSc₂上精确切取并装载约20平方微米的样品。四个样品在258–267 K（约‑15至‑6 ℃）呈现超导，而不含钪的参考样品要到250 K以下才超导。除零电阻和磁场抑制转变外，还在约260 K观测到磁阻迟滞与振荡，归因于超导体的相位相干。主要难点在于激光加热加氢后样品结构膨胀变形、金刚石易破裂，X射线分析显示样品含多个晶相，尚未确定哪一相是高温超导的来源。研究团队认为该标准化流程可提高合成效率、实现高通量筛选，并有望借助人工智能自动化，从而加速发现更高转变温度的氢化物超导体，推动近室温超导器件与量子技术发展。

---

## 11. Internet Friends

**原文标题**: Internet Friends

**原文链接**: [https://xkcd.com/3338/](https://xkcd.com/3338/)

文章之前已经处理过

---

## 12. Mojo v1.3.0 版本发布

**原文标题**: Mojo v1.3.0

**原文链接**: [https://mojolang.org/releases/v1.3.0/](https://mojolang.org/releases/v1.3.0/)

Mojo v1.3.0 引入枚举与联合类型声明，新增 match/case 模式匹配与 guard 提前退出语句（enum、union 成为关键字），try 块支持多个带类型的 except 子句并在编译期检测未处理错误。lambda 可省略参数与返回类型，由编译器推断；标准库广泛支持内部 origin、返回引用与 span，并大幅提升运行与编译性能。模式匹配支持 var 绑定以减少非可移动类型的复制，元组索引支持元素级 origin，变参包可与普通参数混用，自动参数化可穿透嵌套空洞。新增 Tour of Mojo、C 语言互操作等文档。comptime 可通过 external_call() 调用预编译共享库，abi() 接受调用约定，比较运算支持反射方法。破坏性变更包括预编译包不再泄漏名称、子目录模块导入方式调整、trivial 标志重命名、explicit_destroy 弃用，并增强生命周期检查与诊断提示。

---

## 13. NES 平台的 BX3D 引擎

**原文标题**: BX3D Engine for NES

**原文链接**: [https://www.bxfoundry.com/bx3d/](https://www.bxfoundry.com/bx3d/)

Benj Edwards 推出实验性 NES 3D 引擎 BX3D，尚不完善且仍在优化。灵感来自他未完成的奇幻小说角色侏儒 Oblo：2026 年 10 月他用 Claude Code 与 Opus 5.5 做出第一人称 NES 游戏《Breathing Earth》，为营造 Sega CD 式全动视频效果，把预渲染画面切成 NES 可用的 8×8 瓦片，并借此形成通用渐变瓦片库；之后由 Codex 编写代码，做出类《马力欧64》的平台演示《Oblo at River Fork》。卡带预存岛屿 32 个视角，共用同一套瓦片，靠抖动图案实现明暗渐变；运行时 NES 追踪角色位置、脚下地形高度与相机朝向来选取瓦片，精灵备有 16 种尺寸并能被山丘遮挡。它仅依赖《恶魔城3》(1990) 的 MMC5 分块调色板，无任何 3D 加速硬件。视频混合 EverDrive N8 Pro 实机与 Mesen 模拟器素材，River Fork 片段为 CRT 实拍的 38 秒连续演示。作者还提及 Elite、nes3d 等先行作品，并称改进后将公开技术细节与 ROM。

---

## 14. 复原爱泼斯坦档案中的碎纸

**原文标题**: Unshredding the Epstein Files

**原文链接**: [https://thijs.net/posts/epstein-files-unshredded](https://thijs.net/posts/epstein-files-unshredded)

摘要：2019年8月12日，FBI在爱泼斯坦位于美属维尔京群岛的小圣詹姆斯岛上、A4栋Q房内发现碎纸，物证编号1B104， shredder身份、时间与动机均不明。2021年2月，FBI纽约办事处要求实验室在马克斯韦尔案开庭前复原文件；实验室收到Item 25，将有文字的纸条贴在60块塑料板上扫描，5月4日报告称使用Matchmaker软件拼接，项目摘要显示2735个碎片分为286组，但多数仅为页面一角的少量拼合。作者随后把司法部公布的109页扫描件（EFTA00259587）交给GPT-6.3 Astra，切出17637个碎片并处理正反面配对，用多个智能体交叉校验FBI结果与公开资料；例如一份员工名单上两条“Carpenter”正面看似正确，背面线条却显示串行，调换后正反面误差由436像素降至约3像素。作者最终定位约9772片中的8768片，占89.7%，远高于FBI的24.7%（Matchmaker评分22.11%），并展示182个拼合面板。为保护受害者，作者沿用DOJ标准，对FBI已屏蔽内容及邮箱、电话同样作遮蔽处理，档案可在JMail查看。

---

## 15. Go 1.28 候选发布版（RC）发布

**原文标题**: Go 1.28 Release Candidate is released

**原文链接**: [https://go.dev/doc/go1.28](https://go.dev/doc/go1.28)

Go 1.28 预计 2027 年 2 月正式发布，本文件为候选版发布说明。语言上允许在赋值上下文中省略复合字面量类型，并禁止把非 rune/byte 的整数转换为字符串。构建速度约提升 20%（早期导出、泛型编译优化），目标文件平均缩小约 20%，缓存裁剪更积极；新增 32 位 wasip1/wasm32 端口及 WebAssembly 栈切换实验支持。新增 SIMD 接口、sync.Counter 和进程内存 profile（procmem），强化 HTTP 表单解析并重写 net/http.Transport 连接池；密码学上加速 ML-KEM/ML-DSA/SHA-3，sum.golang.org 校验新增 ML-DSA-44 签名，TLS 支持自动证书吊销检查。两大实验特性：GOEXPERIMENT=vetfiles 让包自带静态检查规则，GOEXPERIMENT=cgobindings 可在无 C 工具链下调用预编译 C 库。go fix 与 go vet 新增多个分析器，类型导出数据格式重构，泛型类型别名需 go 1.24 及以上，macOS/iOS 支持分离式 DWARF。

---

## 16. 英国上议院将改组为经选举产生的参议院

**原文标题**: UK House of Lords to be replaced with elected Senate

**原文链接**: [https://www.bbc.co.uk/news/live/c6n4e8gd77yrt](https://www.bbc.co.uk/news/live/c6n4e8gd77yrt)

摘要：英国首相安迪·伯纳姆今日公布其“十年计划”，勾勒出一个他称之为“漂移太久”的国家的新愿景。其中最受关注的宣布是计划废除上议院，改组为由选举产生的参议院，白金汉宫对此已有回应（相关细节见另一篇报道）。

该计划的其他内容包括：为英格兰16至17岁青少年提供免费公交出行；承诺将经营不善的供水公司收归公有；以及在未来十年内投资600亿英镑用于社会性和可负担住房建设。

英国政治记者分析指出，这份计划是伯纳姆推动其议程进入白厅的一种尝试，他在设计中显然刻意确保各项提案不会招致违背2024年工党竞选宣言的指责。经济记者则认为，计划包含宏大的经济目标，但缺乏细节。

各党反应不一：保守党指责伯纳姆搞的是“十年的增税”；自由民主党则发问：“就这些吗？”BBC也汇总了选民对此消息的反应。现场直播报道到此结束，读者可继续阅读相关专题报道。

---

## 17. 为散光进化一款编程字体

**原文标题**: Evolving a Coding Font for Astigmatism

**原文链接**: [https://healeycodes.com/evolving-a-coding-font-for-astigmatism](https://healeycodes.com/evolving-a-coding-font-for-astigmatism)

作者有轻度垂直散光，不戴眼镜、侧躺沙发用笔记本时眼睛易疲劳。散光会把字形沿某一方向拉伸模糊，垂直笔画比水平笔画更易辨认，于是他建立了一个"模糊模型"（接近垂直、角度随机的涂抹）来给字体打分。字体由若干贝塞尔钢笔笔画组成（含宽度与0到1的开关，并施加整洁度、笔画经济性等惩罚），用梯度下降优化。扮演"读者"的是一个小型神经网络，事先在465款真实字体上训练，输入是经模糊处理的3字符条，标签取中间字符，以模拟相邻字符互相涂抹的效果。进化循环由 Claude Opus 5.5 执行：复制现有字体、调整配方、训练3分钟、评分，只保留优于同类最佳者，约10小时共产生243代后代。作者每隔几小时收到截图并口述反馈来注入品味（如加高 d 的竖笔、单引号不倾斜、补齐星号），并手工磨平"毛边"。成品 Astigmo 含538个字形、支持粗体与斜体，在他的评分器和一个未被用于进化的读者评测中都排第一，但他承认自己偏爱它；更"成熟可用"的选择他推荐 Atkinson Hyperlegible Mono，其次 Fira Code。字体已在 GitHub 开源。

---

## 18. CVE-2026-128988：PHP 传统多字节字符集导致 shell 转义被绕过——命令注入

**原文标题**: CVE-2026-128988: PHP shell escaping bypass legacy charsets – command injection

**原文链接**: [https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)

PHP 发布严重漏洞 CVE-2026-128988（CWE-78 命令注入，CVSS 4.0 评分 9.2，涉及 ext-standard）。php_escape_shell_cmd() 与 php_escape_shell_arg() 依据 php_mblen 和进程 LC_CTYPE 判断字符长度，当多字节字符（如 zh_CN.gbk 下 0xB5 0x7C）的尾字节为 ASCII 时，整段字节被原样复制并跳过转义，管道符 0x7C 等元字符逃逸，被按字节解析的 shell 当作操作符执行。Windows 上 PHP 与 cmd.exe 编码转换不一致、POSIX 上 PHP 保持 C/UTF-8 而 bash 通过环境继承 GBK、Big5、Shift_JIS、EUC-TW 等字符集时同样可触发。最直接途径是 mail() 第五参数配合 shell 型 sendmail_path，其次是应用拼接并执行 escapeshellcmd() 的结果。该缺陷由 CVE-2008-2051 的多字节处理引入，自 PHP 5.2.6 起存在。修复版本：8.2.37、8.3.38、8.4.29、8.5.14、8.6.1。缓解措施：PHP 与 shell 统一使用 C 或 UTF-8 区域设置；勿将请求可控数据传入 mail() 第五参数，或将 mail.force_extra_parameters 固定为管理员受控值；优先使用不经 shell 的参数数组进程接口；Windows 双字节 ANSI 代码页下拒收非 UTF-8 请求数据，并在非 ASCII 文本与转义值之间保留空格。

---

## 19. Show HN：Whiteboard（YC W26）——面向万行级 PR 的代码审查工具

**原文标题**: Show HN: Whiteboard (YC W26) – code review for the 10k-line PR

**原文链接**: [https://whiteboard.build/](https://whiteboard.build/)

摘要：Whiteboard 是 YC W26 孵化的代码审查工具，主打应对超大改动 PR。核心功能包括：悬停预览、可视化变更，用视频和架构图作为入口，点击即可下钻到对应代码；审计 AI 智能体的会话，把智能体执行轨迹、需求与设计决策与其证据（如最初的提示词）相互链接；支持多人协作评审，可在架构图、页面或代码行上评论后批准，@devbot 可自动答疑，安装 GitHub App 后能与 PR 线程同步；借助自研 Rust AST 差分库阅读语义化 diff，自动折叠未改动代码、按局部筛选变更并跳转定义。使用方式是通过 wb CLI 或 MCP 让智能体随代码一同推送轨迹与证据，再由其自动生成讲解或交给托管智能体构建，且所有图表与结论都必须链接到底层代码与来源。典型场景：把用户影响与代码路径连通（从前端到后端）、快速理解 FDE 或产品经理提交的改动、把 board 当作活文档或变更摘要。上手方式为 GitHub 登录、连接 GitHub App 或使用个人令牌。开源项目与 5 人以下团队永久免费，Team 版 1 月 31 日前免费，之后每用户每月 20 美元。源代码将在安全加固后公开，自托管已在内测。

---

## 20. Magnolia：一个在欧洲运营的免费后量子证书颁发机构

**原文标题**: Magnolia, a free post-quantum CA operated in Europe

**原文链接**: [https://blog.magnolia-ca.eu/hello/](https://blog.magnolia-ca.eu/hello/)

摘要：Geomys 宣布将在欧洲建设并运营免费的公开后量子证书颁发机构 Magnolia，通过 ACME 向全球提供默克尔树证书（MTC），无需单独注册，证书永久免费，目标是成为主流 ACME 客户端的内置选项。由于后量子签名与公钥体积庞大，直接替换传统证书链将带来巨大带宽与存储开销，主流浏览器因此普遍看好 MTC：传统 ML-DSA-44 证书链加 CT 约 13.3 kB，而等效 MTC 仅约 2300 字节。Magnolia 暂不设正式发布日期，但计划以周为单位快速推进。合作方 Crypto4A 提供具备后量子就绪能力、FIPS 140-3 第 3 级认证的 HSM，并支持后量子远程证明与有状态、感知透明日志的签名，防止被入侵的 CA 隐瞒证书。团队汇聚 Filippo Valsorda、Daniel McCarney、Ryan Sleevi、Ben Cartwright-Cox 等 WebPKI 资深专家，另有 Andrew Ayer、Cynthia Revström、David Adrian、Richard Barnes、Ryan Hurst 组成技术咨询委员会。Geomys 借此参与 Chrome 抗量子根计划的早期第二阶段，强调运营控制、密钥管理与问责均落在欧洲，以增强数字主权与生态多样性；未来还将向其他 CA 提供商业服务以实现可持续运营，并保持技术与运营的高度透明。

---

## 21. USB 激光雷达

**原文标题**: USB Lidar

**原文链接**: [https://github.com/RemiFM/USB-LiDAR-VL53L9](https://github.com/RemiFM/USB-LiDAR-VL53L9)

摘要：本项目开源了一款紧凑低成本的 USB-C 激光雷达节点，集成 ST VL53L9CX 直接飞行时间（dToF）矩阵激光雷达与 LSM6DSV16BX 六轴 IMU，主控为 STM32C552KEU6（Cortex-M33，144 MHz，USB 全速）。LiDAR 提供 54×42（约 2300 个）测距区、5 cm–8.8 m 量程、55°×42° 视场；实测帧率约 35 fps、IMU 120 Hz、I3C 12 MHz、USB 吞吐约 520 kB/s。PCB 尺寸 34×30 mm，四角 M3 孔按 20 mm 方形间距布置，适配小型无人机机架，采用 KiCad 10 设计，生产目录含 Gerber、BOM、坐标文件与装配指南。固件基于 STM32CubeMX2/CMake，设备以 CDC 虚拟串口枚举，采用带同步头、版本号、序列号、微秒时间戳与 CRC-32 的紧凑二进制小包协议，深度换算由主机端（浏览器 WebAssembly + ST 处理库）完成；主机用单字符 ASCII 命令控制流开关与校准请求。仓库另附 TypeScript/Vite/Three.js 网页应用，可实时显示三维点云、深度图、俯视图、IMU 曲线与姿态，并支持录制回放，以及命令行检测工具。已有用户项目：Laan Labs 结合 iPhone 与 ARKit 实现实时三维扫描，Rau7han 在 Arduino UNO Q 上验证并开发仪表盘。硬件与自有代码采用 MIT 许可，第三方组件保留各自许可。成品即将发售。

---

## 22. L_q[1/2,2] 比特时间内求解椭圆曲线离散对数

**原文标题**: Elliptic Curve Discrete Logs in L[1/2, 3.4=>2]

**原文链接**: [https://hexagonmath.org/2612.03048v1](https://hexagonmath.org/2612.03048v1)

本文对任意定义在有限域 F_q 上的椭圆曲线 E 计算离散对数，给出 L_q[1/2,2] 比特时间的算法，改进了 Zhang 的 L_q[1/2,√12] 界。在已知 #E(F_q) 的素因子分解或基点点 P 阶时，确定性算法的最坏情形时间即为该界，工作空间仅 2^{O(√log q)} 比特；无阶信息时，Las Vegas 算法期望时间同为该界，每次运行工作空间不超过 L_q[1/2,1/2] 比特。对已知素数阶 ℓ 且 log q=(log ℓ)^{O(1)} 的情形，界化为 L_ℓ[1/2,2] 时间与 2^{O(√log ℓ)} 比特空间。核心思路：以 P 与 Q=[x]P 作为子群 H⊂E^4（阶 ℓ²）的两个生成元来编码 x；在小挠率网格上对 [ℓ]Z+H 求四个 theta 函数之积的和，由其零点得到四个线性方程，进而重构出确定 x 的多项式；再把该和拆为两层长度 ℓ 的嵌套和，通过一致缩放保持相消性，使外层求和只需 2^{O(√log ℓ)} 次内层求和。因隐藏常数较大，该攻击目前对 NIST P-256 与 secp256k1 尚不实用。

---

## 23. Show HN：兼容度 99% 的 Apple IIe ROM 洁净室实现（MIT 许可）

**原文标题**: Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM

**原文链接**: [https://openii.gs/](https://openii.gs/)

OpenII 是作者独立编写的 Apple IIe（增强型）主板固件替代品，覆盖 $C000–$FFFF 共 16 KiB，包含开机与 Ctrl-Reset 流程、启动卡搜索、字符输出与键盘读取、机器语言 Monitor、80 列固件、高低分辨率图形及 BASIC 解释器。它保持原有固定地址接口，可作为同等大小的镜像直接替换主板 ROM，键盘、字符发生器与扩展卡 ROM 暂不使用。项目采用洁净室流程：研究、实现、审查三种角色互不共享文件与工具，实现方只依据公开手册与经审阅的“行为契约”工作；构建时强制校验入口地址、未实现项触发陷阱、未用字节填 $00，并拒绝校验和与原 ROM 相同的镜像。BASIC 核心移植自 2025 年微软以 MIT 许可发布的 6502 BASIC，经 tools/msport.py 机械转换为 Merlin32 语法。项目公开契约与软件语料的实测通过率，不宣称超出已测行为的兼容性。当前 M0–M4 已完成，M5（真实软件语料修复、留出验证、实体 IIe）进行中，M6 为独立字符、键盘与卡 ROM。代码及派生的微软 BASIC 均为 MIT 许可，NOTICE 须随副本分发。

---

## 24. 给不擅长美术者的像素艺术

**原文标题**: Pixel art for an incompetent artist

**原文链接**: [https://www.jonashietala.se/blog/2026/12/14/pixel_art_for_an_incompetent_artist/](https://www.jonashietala.se/blog/2026/12/14/pixel_art_for_an_incompetent_artist/)

摘要：作者自述因美术功底薄弱，多年虽热衷游戏开发，却始终无法实现 RTS 与模拟经营游戏的梦想，尝试学像素画也因太难而放弃。他对 AI 生成图像一向反感，但读到《如何用 AI 制作真正的像素游戏》后决定一试，将需求交给 Claude 处理，结果令他惊喜。关键思路源自作品 Emberwick：建筑并非直接生成像素图，而是用代码描述几何结构（体块、台阶、温室、水箱等），再由渲染管线转换为像素画，共经几何、体素化、像素识别、表面方向、光照、阴影、边缘、色阶量化、上色九个阶段。这种程序化方式具备确定性与可控性，便于生成大量变体和手动微调。进一步地，作者还让场景动起来：工厂烟雾、环绕大楼飞行的探照无人机、火星沙尘暴及其留下的尘土，最终呈现出从荒地发展为大都会的动态城市影像。作者承认效果远非完美，也理解许多玩家反感 AI 低质内容，但仍认为最大的障碍已消失，靠自己做出梦想中的游戏终于变得可行，为此深感兴奋。

---

## 25. 读 xkcd《网络朋友》有感

**原文标题**: Reflections on xkcd's “Internet Friends”

**原文链接**: [https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/](https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/)

摘要：作者 Maryam Sheikh 谈 xkcd 新漫画《Internet Friends》带来的感触。她生于“老互联网”末期，等她真正大规模上网时，世界已被 YouTube、Twitter、Instagram、Snapchat 等中心化社交平台占据，她和同龄人对论坛、IRC、torrent 的时代毫无记忆。但近来她竟对从未亲历的旧日网络产生怀念：厌倦为了看一条内容就得注册账号、为一个项目公告就得加入 Discord。她承认老互联网也有诸多问题、用户更少且更具技术能力，但那时更开放、更清静：论坛与 IRC 无需登录即可浏览，按兴趣聚集（如 Minecraft 论坛、BlenderArtists、Libera.Chat 的 #python），内容可被索引，方便多年后同样有疑问的人。她同时开着 Discord、Thunderbird 和 WeeChat，后两者却寂静无声，只有营销邮件和IRC进出提示；Discord 热闹却感觉“不对劲”。她怀疑即使费力收集邮箱、自建论坛，习惯了围墙花园的大家也未必愿意改变。结论：她更喜欢老互联网，因为它显得更“有人情味”。

---

## 26. Bumbition（“闲荡式抱负”）——通往成功的另一条路径

**原文标题**: Bumbition – An alternative route to success in life

**原文链接**: [https://www.noahpinion.blog/p/bumbition](https://www.noahpinion.blog/p/bumbition)

摘要：作者提出“bumbition”（bum＋ambition，可译“闲荡式抱负”）这一概念：有些人长期看似懒散、无业、四处摸索，直到遇上真正有趣而重大的机会才全力投入，最终取得惊人成就，如TypeSafe AI的创始人Sasha Sheng与Diogo Almeida，以及乔布斯、格兰特将军、达尔文、卡梅隆、村上春树等。与始终朝既定目标（升合伙人、创办独角兽、赚一亿）奋斗的“有抱负者”不同，这类人由内在兴趣与事情本身的价值驱动，可能等待数年甚至数十年才遇到“命定机会”。其风险是技能与斗志退化、陷入糟糕关系、成瘾或抑郁；优势则是避免在平庸目标上空耗（保罗·格雷厄姆与彼得·蒂尔的亲身经历即为佐证）。“游荡期”有三重作用：拓宽视野、促成跨领域重组式创新（费曼甩盘子的顿悟、乔布斯学书法）；培育真正的兴趣；拓展人脉、遇合作者与灵感。作者认为社会过分苛责“游荡”，而在AI时代，为AI设定正确目标更依赖探索、独特视角与好奇心，因此应鼓励年轻人具备这种抱负；但它并不等于坐在沙发上坐等召唤或终身懒散，仍需真心渴望成就某事，并在机会到来后付出多年极度努力。

---

## 27. Own Your Phone

**原文标题**: Own Your Phone

**原文链接**: [https://www.ownyourphone.org/](https://www.ownyourphone.org/)

文章之前已经处理过

---

## 28. 谢尔盖·布林重塑谷歌

**原文标题**: Sergey Brin's remaking of Google

**原文链接**: [https://www.ft.com/content/7ec715e0-e1f3-42d4-89d1-d5ee9f63baa0](https://www.ft.com/content/7ec715e0-e1f3-42d4-89d1-d5ee9f63baa0)

无法访问该文章链接

---

## 29. Safari 27.3 中的 WebKit 新特性

**原文标题**: WebKit Features for Safari 27.3

**原文链接**: [https://webkit.org/blog/18661/webkit-features-for-safari-27-3/](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/)

Safari 27.3 于 2026 年 12 月 14 日发布，共带来 87 项新特性和 435 项错误修复。用户端新增自适应深色模式（自动把浅色网站转为深色）、垂直标签页（支持 iPhone Duo、iPad 与 Mac）以及 Siri AI（可回答页面内容、整理标签页与浏览记录）。

开发者端亮点：JavaScript 正式支持 Temporal 日期时间 API，为日期、时刻、时区分别提供 PlainDate、Instant、ZonedDateTime 等类型；迭代器新增 includes()、join()、chunks()、windows()、zip()；显式资源管理 using；import defer 与文本导入；Intl.PluralRules 支持 BigInt。

CSS 方面：::marker 支持 content 可自定义列表标记；新增 @function、if() 与完整 attr()，实现逻辑与条件声明；首个支持 random-item() 的浏览器，random() 支持属性作用域，另有 inherit()、ident()、calc-mix()；corner-shape 提供 squircle、bevel、scoop、notch 等六种角形状且可动画过渡；shape-outside 支持 path() 与 shape()；新增 wrap-inside、white-space-trim、hyphenate-limit-lines 等排版属性，text-overflow 可用字符串；justify-self 可用于块级元素居中；特性查询支持 at-rule()、named-feature()，容器查询支持条件列表及 sibling-index()/sibling-count()。

---

## 30. 囚源将尽？队列不更替与大规模监禁的终结

**原文标题**: Running Out of Inmates? Cohort Nonreplacement and the End of Mass Incarceration

**原文链接**: [https://www.annualreviews.org/content/journals/10.1146/annurev-criminol-022222-034050](https://www.annualreviews.org/content/journals/10.1146/annurev-criminol-022222-034050)

无法访问该文章链接

---

