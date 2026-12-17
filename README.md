# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-18.md)

*最后自动更新时间: 2026-12-18 06:42:37*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 2 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 3 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 4 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 5 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 6 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 7 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 8 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 9 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 10 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 11 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 12 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 13 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 14 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 15 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 16 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 17 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 18 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 19 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 20 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 21 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 22 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 23 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 24 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 25 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 26 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 27 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 28 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 29 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 30 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 31 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 32 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 33 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 34 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 35 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 36 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 37 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 38 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 39 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 40 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 41 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 42 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 43 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 44 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 45 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 46 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 47 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 48 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 49 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 50 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 51 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 52 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 53 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 54 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 55 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 56 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 57 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 58 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 59 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 60 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 61 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 62 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 63 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 64 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 65 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 66 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 67 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 68 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 69 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 70 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 71 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 72 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 73 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 74 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 75 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 76 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 77 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 78 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 79 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 80 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 81 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 82 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 83 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 84 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 85 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 86 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 87 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 88 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 89 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 90 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 91 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 92 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 93 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 94 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 95 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 96 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 97 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 98 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 99 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 100 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 101 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 102 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 103 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 104 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 105 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 106 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 107 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 108 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 109 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 110 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 111 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 112 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 113 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 114 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 115 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 116 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 117 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 118 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 119 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 120 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 121 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 122 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 123 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 124 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 125 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 126 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 127 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 128 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 129 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 130 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 131 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 132 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 133 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 134 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 135 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 136 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 137 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 138 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 139 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 140 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 141 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 142 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 143 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 144 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 145 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 146 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 147 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 148 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 149 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 150 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 151 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 152 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 153 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 154 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 155 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 156 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 157 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 158 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 159 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 160 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 161 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 162 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 163 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 164 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 165 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 166 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 167 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 168 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 169 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 170 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 171 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 172 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 173 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 174 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 175 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 176 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 177 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 178 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 179 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 180 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 181 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 182 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 183 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 184 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 185 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 186 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 187 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 188 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 189 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 190 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 191 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 192 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 193 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 194 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 195 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 196 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 197 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 198 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 199 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 200 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 201 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 202 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 203 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 204 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 205 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 206 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 207 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 208 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 209 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 210 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 211 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 212 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 213 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 214 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 215 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 216 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 217 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 218 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 219 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 220 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 221 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 222 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 223 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 224 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 225 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 226 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 227 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 228 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 229 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 230 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 231 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 232 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 233 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 234 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 235 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 236 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 237 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 238 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 239 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 240 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 241 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 242 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 243 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 244 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 245 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 246 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 247 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 248 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 249 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 250 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 251 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 252 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 253 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 254 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 255 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 256 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 257 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 258 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 259 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 260 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 261 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 262 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 263 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 264 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 265 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 266 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 267 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 268 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 269 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 270 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 271 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 272 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 273 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 274 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 275 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 276 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 277 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 278 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 279 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 280 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 281 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 282 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 283 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 284 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 285 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 286 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 287 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 288 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 289 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 290 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 291 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 292 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 293 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 294 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 295 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 296 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 297 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 298 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 299 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 300 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 301 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 302 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 303 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 304 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 305 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 306 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 307 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 308 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 309 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 310 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 311 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 312 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 313 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 314 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 315 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 316 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 317 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 318 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 319 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 320 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 321 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 322 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 323 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 324 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 325 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 326 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 327 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 328 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 329 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 330 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 331 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 332 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 333 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 334 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 335 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 336 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 337 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 338 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 339 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 340 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 341 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 342 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 343 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 344 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 345 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 346 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 347 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 348 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 349 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 350 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 351 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 352 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 353 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 354 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 355 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 356 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 357 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 358 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 359 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 360 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 361 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 362 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 363 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 364 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 365 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 366 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 367 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 368 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 369 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 370 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 371 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 372 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 373 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 374 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 375 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 376 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 377 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 378 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 379 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 380 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 381 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 382 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 383 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 384 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 385 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 386 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 387 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 388 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 389 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 390 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 391 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 392 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 393 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 394 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 395 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 396 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 397 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 398 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 399 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 400 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 401 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 402 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 403 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 404 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 405 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 406 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 407 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 408 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 409 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 410 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 411 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 412 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 413 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 414 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 415 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 416 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 417 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 418 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 419 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 420 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 421 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 422 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 423 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 424 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 425 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 426 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 427 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 428 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 429 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 430 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 431 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 432 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 433 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 434 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 435 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 436 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 437 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 438 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 439 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 440 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 441 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 442 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 443 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 444 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 445 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 446 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 447 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 448 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 449 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 450 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 451 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 452 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 453 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 454 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 455 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 456 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 457 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 458 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 459 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 460 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 461 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 462 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 463 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 464 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 465 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 466 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 467 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 468 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 469 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 470 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 471 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 472 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 473 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 474 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 475 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 476 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 477 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 478 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 479 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 480 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 481 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 482 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 483 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 484 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 485 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 486 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 487 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 488 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 489 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 490 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 491 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 492 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 493 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 494 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 495 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 496 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 497 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 498 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 499 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 500 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 501 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 502 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 503 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 504 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 505 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 506 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 507 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 508 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 509 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 510 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 511 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 512 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 513 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 514 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 515 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 516 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 517 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 518 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 519 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 520 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 521 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 522 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 523 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 524 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 525 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 526 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 527 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 528 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 529 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 530 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 531 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 532 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 533 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 534 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 535 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 536 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 537 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 538 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 539 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 540 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 541 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 542 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 543 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 544 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 545 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 546 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 547 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 548 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 549 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 550 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 551 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 552 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 553 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 554 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 555 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 556 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 557 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 558 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 559 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 560 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 561 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 562 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 563 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 564 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 565 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 566 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 567 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 568 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 569 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 570 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 571 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 572 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 573 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 574 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 575 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 576 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 577 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 578 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 579 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 580 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 581 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 582 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 583 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 584 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 585 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 586 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 587 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 588 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 589 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 590 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 591 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 592 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 593 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 594 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 595 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 596 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 597 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 598 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 599 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 600 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 601 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 602 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 603 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 604 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 605 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 606 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 607 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 608 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 609 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 610 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 611 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 612 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 613 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 614 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 615 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 616 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 617 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 618 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 619 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 620 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 621 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 622 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 623 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 624 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 625 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 626 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 627 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 628 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 629 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 630 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 631 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 632 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 633 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 634 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
