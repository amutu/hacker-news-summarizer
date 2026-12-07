# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-08.md)

*最后自动更新时间: 2026-12-08 06:44:10*
## 1. Linux 4.11 以来内核存在漏洞，非特权用户可劫持 TCP 端口

**原文标题**: Unprivileged users can hijack TCP ports on Linux kernels since 4.11

**原文链接**: [https://www.openwall.com/lists/oss-security/2026/12/07/3](https://www.openwall.com/lists/oss-security/2026/12/07/3)

摘要：CVE-2026-143532 是 Linux 内核 TCP 实现中的漏洞，允许非特权用户或沙箱程序劫持其他用户正在监听的 TCP 端口并截取其全部连接流量。该问题由 2017 年 v4.11 引入的一项性能优化造成：内核会缓存端口上已通过冲突检查的某个套接字，令后续相似的 SO_REUSEPORT 套接字跳过冲突检查，但该快捷路径忽略了决定冲突的 SO_BINDTODEVICE 与 IPV6_V6ONLY 两项选项。攻击者先绑定一个不与受害者冲突的 IPv6-only 套接字作为“种子”，再绑定与之冲突的双栈套接字即可成功，并通过 SO_BINDTODEVICE、SO_INCOMING_CPU 抢占新连接；原服务不受影响仍继续运行。影响范围为 v4.11 至 v7.4-rc3，任何配置均受影响，监听 0.0.0.0 的 TCP 端口是目标；CVSS 3.1 评分 7.8（高危）。修复提交为 f6750701，已进入 v7.4-rc4 及稳定版 6.1.194、6.6.164、6.12.121、6.18.67、7.3.8。无通用缓解措施，仅可限制非特权端口绑定，建议升级内核。漏洞由 Juan Agustin Niccolini 发现并提供 PoC，Eric Dumazet 与 Kuniyuki Iwashima 审阅修复。

---

## 2. Cohere Transcribe 2：开放权重语音识别模型

**原文标题**: Cohere Transcribe 2: Open-Weight Speech Recognition

**原文链接**: [https://cohere.com/blog/transcribe-2](https://cohere.com/blog/transcribe-2)

摘要：Cohere 发布开放权重语音识别模型 Transcribe 2（20亿参数）与 Transcribe 2 Nano（4.5亿参数），采用 Apache 2.0 许可，权重已上线 Hugging Face，也可通过 Cohere API 与 Model Vault 托管推理。二者基于 Conformer 编码器-解码器架构的新 FastConformer 变体（含 RoPE、RMSNorm、SwiGLU 与 GQA 解码器），支持 14 种语言、自动语言检测、词级时间戳以及逐字/整洁两种转录模式。Transcribe 2 在 Open ASR 排行榜英语七数据集平均词错率为 4.39%，六种欧洲语言平均 2.55%，FLEURS 14 语言平均 2.99%；阿拉伯语词错率 19.96%，均超越前代及 Whisper large-v3 等开源模型。Nano 在英语上达 5.22%，超过 ElevenLabs Scribe v3 与 Mistral Voxtral Mini 3。两者在远场、噪声（CHiME-6 为 13.26%）、长音频、口音与语码转换场景表现突出，并在离线批处理吞吐上刷新帕累托前沿，具备广泛的生态兼容性与本地部署能力。

---

## 3. Linux内核存在21年的漏洞可借构造IPv6数据包绕过防火墙

**原文标题**: 21-Year-Old Linux Kernel Flaw Enables Firewall Bypass via Crafted IPv6 Packets

**原文链接**: [https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/)

Linux内核IPv6连接跟踪曝出严重漏洞CVE-2026-139281（CVSS 9.1），2006年的2.6.15即已存在，潜伏21年，由法国ANSSI发现。nf_conntrack_reasm.c用u8存储IPv6扩展头偏移，超过255字节时回绕为零，使conntrack记录的端口与实际投递不符（如记为53端口、实际9999），攻击者无需认证即可绕过iptables/nftables有状态规则访问被封服务，影响所有启用IPv6连接跟踪的2.6.15~7.3.x内核。目前无公开PoC与在野利用。修复：5.10.275、5.15.226、6.1.193、6.6.163、6.12.119、6.18.65、7.3.6或7.4-rc1。缓解：禁用IPv6或在边界丢弃分片。RHEL 8与AlmaLinux已发补丁，其他发行版待定。Orca可定位受影响资产并按真实风险排序。

---

## 4. 他们正在野外“凭直觉写代码”

**原文标题**: They are vibecoding in the field

**原文链接**: [https://fig.blue/posts/they-are-vibecoding-in-the-field/](https://fig.blue/posts/they-are-vibecoding-in-the-field/)

作者本职是帮海洋科学家更好地观测海洋。在 Reef Futures 大会上，来自世界各地的珊瑚礁保护工作者——许多人常年缺电、从未写过代码、没有技术支持，多为自费的志愿者——正纷纷用 AI 智能体自己开发软件：珊瑚健康追踪的标记与标注系统、筹款与周边商品网站，以及把原本需要 Git 和包管理知识才能完成的集成变得简单。如今，生态学家在只有手机信号的海滩上，用一台笔记本就能让 Claude 调用别人发布在 GitHub 上的疾病分类模型，去分析当天潜水的 GoPro 影像。

作者认为这种“土办法”并非他们独有：妈妈们同样擅长解决只有她自己看得懂的问题，也会开始这样写软件。由此得出两点启示：一是更要走到用户身边、确认自己在做正确的东西，否则用户会直接找 Claude 做个“够用就好”的版本；二是成为“记录系统”并提供好用的 API 比以往更重要——人人都能做界面，但需要数据才有价值，用户不会说“给我 API”，只会问“能不能叠加天气数据”，智能体会自己搞定剩下的部分。文末呼吁向 CRF 等珊瑚礁保护组织捐款。

---

## 5. 小小的善意，比你想象的更重要

**原文标题**: Small acts of kindness matter more than you think (2023)

**原文链接**: [https://www.vox.com/even-better/23670005/small-acts-kindness-matter-liking-gap](https://www.vox.com/even-better/23670005/small-acts-kindness-matter-liking-gap)

摘要：Vox记者Allie Volpe指出，一句赞美、一条问候短信或一封感谢纸条等微小善举，能显著提升他人的心情，但许多人却因顾虑而放弃。桑德斯特罗姆的研究发现，人们普遍低估对方对自己的好感程度，这一"好感差距"在2018年被提出；Franco认为这源于负面偏见，使人们回避社交风险。库玛指出，给予者只关注物品价值，接受者感受到的却是善意的温暖；刘教授发现意外联系更显珍贵，简短短信不会强加义务，也不占用忙碌时间。她建议察觉自我怀疑时回想被善待的感受。 Franco则提醒，预设"别人会喜欢你"会变得更温暖开放，而害怕被拒绝者显得冷淡疏离。行善者本身也会更快乐，因此别怕尴尬，值得主动去做那件暖心小事。

---

## 6. OpenRouter 设有 GPT-4 与 GPT-3.5 接口，实际却指向 GPT-4.1 mini/4o

**原文标题**: OpenRouter has GPT-4 and GPT-3.5 endpoints but they go to GPT-4.1 mini/4o

**原文链接**: [https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d](https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d)

摘要：这条来自 Bluesky 的帖子由伊桑·莫利克（emollick.bsky.social）发布（DID：plc:flxq4uyjfotciovpw3x3fxnu）。他指出，模型聚合平台 OpenRouter 上仍标有“GPT-4”和“GPT-3.5”名称的接口，实际调用时并不会通向真正的老版模型，而是被路由到了 GPT-4.1 mini 或 GPT-4o。这一情况是他在使用 Astra 时发现并公开的。他提醒，那些正试图复现大量以 GPT-4 或 GPT-3.5 为实验对象的学术论文的研究者需特别注意：由于旧模型已无法调用，严格复现原实验条件已不再可能。这也是当前基于旧一代大模型开展研究所面临的普遍性难题。该帖发布时间为 2026 年 12 月 5 日。

---

## 7. Xbox CLI 命令行工具文档

**原文标题**: Xbox CLI

**原文链接**: [https://github.com/xbox/cli/blob/main/docs/README.md](https://github.com/xbox/cli/blob/main/docs/README.md)

摘要：本页为 XBOX CLI（命令行工具）的官方文档导航。该工具目前为技术预览版，1.0 之前命令与输出可能随时变更。文档分为四大板块：入门部分涵盖在 Windows、Linux、macOS 上的安装与更新、登录并选择销售商后查看游戏、上传构建版本以创建和分享试玩测试（playtest）、为试玩准备成就与 XBOX 服务配置，以及个人或服务主体的身份验证与 PlayFab 访问；参考部分说明全局选项、输出格式、退出码及完整命令树，包括 xbox、auth、context、game、seller、sandbox、audience、package、test-account、playtest、playfab（文件、标题数据、API 策略、CloudScript、玩家数据、经济、实验等）、xbl（成就图像、绑定、全局存储、Web 服务、依赖方）以及 info、upgrade、feedback、completion 等；行为部分介绍破坏性操作的安全提示、配置与环境变量、遥测关闭、审计日志及 AI 智能体使用方式；贡献部分说明源码构建、测试与覆盖率、模糊测试、代码生成和文档编写。

---

## 8. GitHub Actions 服务中断事件

**原文标题**: Disruption with GitHub Actions

**原文链接**: [https://www.githubstatus.com/incidents/53t083fsgv4t](https://www.githubstatus.com/incidents/53t083fsgv4t)

摘要：GitHub 状态页通报了一起影响 GitHub Actions 与 GitHub Pages 的服务中断事件，时间为 2026 年 12 月 7 日。19:29 UTC，官方开始调查 Actions 可用性下降的报告；19:32 确认正在排查影响 GitHub.com 上 Actions 的问题，用户在排队和运行工作流时可能遭遇失败或延迟；19:33 指出 Pages 也出现性能下降。19:42 已对两项服务应用缓解措施并观察到恢复迹象，但用户仍可能因积压任务而遇到延迟。19:56 与 19:58 相继表示降级已缓解、服务恢复正常，团队仍在监控以确认稳定性。20:09 事件正式解决，官方感谢用户的耐心，并表示将在条件允许后发布详细的根因分析（RCA）。该事件由 Atlassian Statuspage 承载，用户可通过邮件、短信、Slack、Webhook 或 RSS/Atom 订阅状态更新。

---

## 9. TeamViewer 客户端曝严重漏洞链

**原文标题**: Critical Vulnerability Chain in TeamViewer Clients

**原文链接**: [https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)

摘要：TeamViewer 发布安全公告 TV-2026-1017，通报其客户端中存在一个经漏洞赏金计划报告的严重漏洞链（CVE-2026-125690），攻击者可借此通过网络远程执行代码。CVSS 3.1 基础分 10.0（AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H），危害极高。目前尚无该漏洞被利用的迹象，也未被公开披露；为降低风险，官方暂时保留技术细节，待用户完成更新后再公布。作为额外防护，TeamViewer 已部署服务端措施：受影响版本的设备仅接受此前成功连接过的伙伴的连接，新连接须待其更新后才可建立，但该措施不能替代安全更新。官方呼吁立即升级：桌面客户端（完整客户端、Host、Quick Support、Portable、Windows ARM）均需升级至 15.84.7；移动端 Quick Support、Host、Assist AR、SDK 及旧版 15.64、14.7、13.2 系列亦列出对应修复版本。建议为托管设备配置每日更新策略、启用自动更新；若无法及时更新，应停止相关应用与服务。TeamViewer DEX、Frontline 与 Engage 不受影响。

---

## 10. GitHub 需要集体治理（moderation）的基础原语

**原文标题**: GitHub needs collective moderation primitives

**原文链接**: [https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives)

摘要：作者指出 GitHub 正面临严重的 PR 垃圾信息问题：大量由 LLM 生成的“看似不差但无意义”的贡献涌入仓库。作者会封禁这类账号，但 GitHub 的“封禁”作用域仅限于单个账号或组织，被封者转而在其所属的其他组织中继续发垃圾 PR。由于多数维护者并不掌握所在组织的治理权限，只能反复关闭、锁定 PR，或去打扰组织管理员，效果有限。作者认为 GitHub 可借鉴 DNS 与广告拦截领域的“共享屏蔽列表”思路，提供“集体/联邦式治理”原语：用户和组织可开启该功能，订阅一个或多个以项目形式维护、可被审查的屏蔽列表，订阅后批量生效，各订阅方按需选择合适的列表。GitHub 已具备所需零件（含时间与原因的治理记录、屏蔽 API、代码托管平台），类比 Actions 的平台＋第三方生态模式。作者也警示风险：列表可能沦为私人恩怨清单（“偏差的常态化”），或因无人代言而使无名者被固化排除，最终损害开源新人的成长空间，因此需谨慎、有意识地使用屏蔽。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 2 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 3 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 4 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 5 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 6 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 7 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 8 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 9 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 10 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 11 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 12 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 13 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 14 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 15 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 16 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 17 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 18 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 19 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 20 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 21 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 22 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 23 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 24 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 25 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 26 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 27 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 28 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 29 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 30 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 31 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 32 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 33 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 34 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 35 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 36 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 37 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 38 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 39 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 40 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 41 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 42 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 43 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 44 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 45 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 46 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 47 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 48 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 49 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 50 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 51 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 52 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 53 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 54 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 55 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 56 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 57 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 58 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 59 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 60 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 61 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 62 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 63 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 64 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 65 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 66 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 67 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 68 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 69 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 70 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 71 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 72 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 73 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 74 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 75 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 76 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 77 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 78 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 79 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 80 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 81 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 82 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 83 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 84 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 85 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 86 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 87 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 88 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 89 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 90 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 91 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 92 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 93 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 94 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 95 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 96 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 97 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 98 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 99 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 100 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 101 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 102 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 103 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 104 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 105 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 106 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 107 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 108 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 109 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 110 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 111 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 112 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 113 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 114 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 115 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 116 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 117 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 118 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 119 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 120 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 121 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 122 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 123 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 124 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 125 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 126 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 127 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 128 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 129 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 130 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 131 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 132 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 133 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 134 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 135 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 136 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 137 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 138 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 139 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 140 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 141 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 142 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 143 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 144 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 145 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 146 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 147 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 148 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 149 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 150 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 151 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 152 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 153 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 154 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 155 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 156 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 157 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 158 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 159 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 160 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 161 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 162 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 163 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 164 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 165 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 166 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 167 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 168 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 169 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 170 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 171 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 172 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 173 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 174 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 175 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 176 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 177 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 178 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 179 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 180 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 181 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 182 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 183 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 184 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 185 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 186 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 187 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 188 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 189 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 190 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 191 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 192 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 193 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 194 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 195 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 196 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 197 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 198 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 199 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 200 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 201 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 202 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 203 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 204 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 205 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 206 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 207 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 208 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 209 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 210 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 211 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 212 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 213 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 214 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 215 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 216 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 217 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 218 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 219 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 220 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 221 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 222 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 223 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 224 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 225 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 226 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 227 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 228 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 229 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 230 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 231 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 232 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 233 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 234 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 235 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 236 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 237 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 238 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 239 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 240 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 241 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 242 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 243 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 244 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 245 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 246 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 247 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 248 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 249 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 250 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 251 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 252 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 253 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 254 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 255 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 256 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 257 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 258 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 259 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 260 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 261 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 262 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 263 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 264 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 265 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 266 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 267 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 268 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 269 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 270 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 271 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 272 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 273 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 274 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 275 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 276 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 277 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 278 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 279 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 280 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 281 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 282 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 283 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 284 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 285 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 286 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 287 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 288 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 289 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 290 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 291 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 292 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 293 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 294 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 295 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 296 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 297 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 298 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 299 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 300 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 301 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 302 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 303 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 304 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 305 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 306 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 307 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 308 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 309 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 310 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 311 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 312 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 313 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 314 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 315 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 316 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 317 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 318 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 319 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 320 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 321 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 322 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 323 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 324 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 325 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 326 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 327 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 328 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 329 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 330 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 331 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 332 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 333 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 334 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 335 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 336 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 337 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 338 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 339 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 340 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 341 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 342 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 343 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 344 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 345 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 346 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 347 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 348 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 349 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 350 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 351 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 352 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 353 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 354 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 355 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 356 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 357 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 358 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 359 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 360 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 361 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 362 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 363 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 364 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 365 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 366 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 367 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 368 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 369 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 370 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 371 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 372 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 373 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 374 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 375 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 376 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 377 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 378 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 379 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 380 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 381 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 382 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 383 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 384 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 385 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 386 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 387 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 388 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 389 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 390 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 391 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 392 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 393 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 394 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 395 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 396 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 397 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 398 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 399 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 400 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 401 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 402 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 403 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 404 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 405 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 406 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 407 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 408 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 409 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 410 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 411 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 412 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 413 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 414 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 415 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 416 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 417 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 418 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 419 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 420 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 421 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 422 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 423 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 424 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 425 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 426 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 427 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 428 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 429 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 430 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 431 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 432 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 433 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 434 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 435 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 436 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 437 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 438 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 439 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 440 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 441 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 442 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 443 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 444 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 445 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 446 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 447 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 448 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 449 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 450 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 451 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 452 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 453 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 454 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 455 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 456 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 457 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 458 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 459 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 460 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 461 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 462 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 463 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 464 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 465 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 466 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 467 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 468 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 469 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 470 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 471 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 472 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 473 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 474 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 475 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 476 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 477 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 478 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 479 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 480 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 481 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 482 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 483 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 484 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 485 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 486 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 487 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 488 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 489 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 490 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 491 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 492 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 493 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 494 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 495 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 496 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 497 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 498 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 499 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 500 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 501 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 502 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 503 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 504 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 505 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 506 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 507 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 508 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 509 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 510 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 511 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 512 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 513 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 514 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 515 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 516 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 517 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 518 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 519 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 520 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 521 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 522 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 523 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 524 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 525 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 526 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 527 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 528 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 529 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 530 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 531 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 532 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 533 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 534 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 535 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 536 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 537 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 538 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 539 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 540 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 541 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 542 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 543 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 544 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 545 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 546 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 547 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 548 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 549 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 550 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 551 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 552 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 553 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 554 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 555 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 556 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 557 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 558 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 559 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 560 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 561 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 562 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 563 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 564 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 565 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 566 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 567 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 568 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 569 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 570 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 571 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 572 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 573 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 574 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 575 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 576 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 577 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 578 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 579 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 580 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 581 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 582 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 583 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 584 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 585 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 586 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 587 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 588 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 589 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 590 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 591 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 592 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 593 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 594 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 595 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 596 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 597 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 598 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 599 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 600 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 601 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 602 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 603 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 604 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 605 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 606 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 607 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 608 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 609 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 610 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 611 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 612 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 613 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 614 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 615 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 616 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 617 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 618 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 619 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 620 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 621 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 622 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 623 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 624 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
