# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-06.md)

*最后自动更新时间: 2026-12-06 05:16:04*
## 1. Anthropic与OpenAI就近期密码学进展发表的联合声明

**原文标题**: Joint statement from Anthropic and OpenAI on recent advances in cryptography

**原文链接**: [https://www.anthropic.com/news/joint-statement-cryptography](https://www.anthropic.com/news/joint-statement-cryptography)

摘要：Anthropic与OpenAI在测试未发布模型时，各自独立发现了保护互联网的部分密码学技术存在缺陷，问题源于底层数学，长期存在，不影响NIST后量子标准，也不构成对公众的紧迫威胁。两公司已迅速报告美国政府并密切协商披露时机，政府的12月2日公告已提及这些发现。两公司支持政府加快向后量子密码迁移，新标准基于不同数学原理，不存在同类弱点，且与Anthropic近期有关格密码的论文无关。鉴于AI进步迅速、各国实验室都在推进，两公司将自身系统的迁移计划从数年后提前至2027年上半年，关键系统更早完成。两公司称，发布前测试模型的密码能力是良好实践，已限制相关发现传播、加强高能力模型安全防护、不公开方法与具体时间线，以防止模型被用于攻击通用密码体系。

---

## 2. DKIM生不逢时：庆祝CVE-2008-0166“诞生”二十周年

**原文标题**: DKIM was introduced at a unlucky time; or, happy 20 years of CVE-2008-0166

**原文链接**: [https://dreamstation.systems/personal/dkimdebian.html](https://dreamstation.systems/personal/dkimdebian.html)

2006至2008年，Debian及其下游（如Ubuntu）打包的OpenSSL存在严重缺陷：随机数池几乎未获得熵输入，修补后唯一变化的输入是PID，仅32768种可能，导致每个架构、每种密钥类型最多只能生成32768个密钥（该改动曾含糊地获某OpenSSL维护者同意，至今仍存争议）。消息公开后，攻击者迅速枚举出全部密钥空间。恰逢此时DKIM（域名密钥识别邮件签名标准）兴起，2007年成为IETF建议标准，而许多DKIM密钥正是在Debian上用OpenSSL生成，且DKIM不要求轮换密钥。作者抓取Tranco前100万个域名的DKIM DNS记录，发现96个（邮件通知后由101降至96）仍在使用受影响密钥，意味着任何人可伪造其域内合法签名邮件，受害者包括某大型标准组织、某政府卫生部门及多家小型IT公司。经badkeys检测还存在：1个公钥对应已泄露私钥、18个私钥直接发布在DNS、386个密钥短于768位、2122个为768–1023位、124个格式错误，相关数字已较通知时下降约5%。

---

## 3. OpenSSH：将默认生成的密钥类型改为 ECDSA NISTP384

**原文标题**: OpenSSH: "switch default key type generated to ECDSA NISTP384"

**原文链接**: [https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)

摘要：该提交是对 OpenSSH 源码中 ssh-keygen.c 文件的修改，共 3 行增、3 行删，由 djm 于 2026 年 12 月 3 日完成（文件版本从 $OpenBSD 1.512 升级至 1.513）。核心改动有两处：一是将宏 DEFAULT_KEY_TYPE_NAME 的取值由 "ed25519" 改为 "ecdsa"，即 ssh-keygen 在未指定类型时默认生成 ECDSA 密钥，而不再是 Ed25519；二是将 DEFAULT_BITS_ECDSA 由 256 提升为 384，使默认 ECDSA 密钥长度从 NISTP256 变为 NISTP384（与 RSA 默认的 3072 位相当）。文件中 KEY_COMMENT_MAX 等其他定义未变。此举意味着 OpenSSH 默认密钥算法与强度的调整，用户可通过参数显式指定原有类型以保持一致性。

---

## 4. Mistral Vibe：面向庞大代码库的编程智能体

**原文标题**: Mistral Vibe: The coding agent for chonky codebases

**原文链接**: [https://mistral.ai/products/vibe/](https://mistral.ai/products/vibe/)

Vibe 是 Mistral 推出的 AI 智能体，将原 Le Chat 聊天助手与编程智能体合为一体，可在 macOS、Windows、Linux、移动端及终端、VS Code、Slack 使用，连接 100+ 工具、兼容 MCP，并支持 Voxtral 语音输入。演示场景中，用户报告 EC2 预览服务被红队窃取 IAM 角色凭据；Vibe 判定攻击链为 SSRF 访问 169.254.169.254 元数据接口取临时凭据后在 VPC 外调用（出口白名单拦不住链路本地地址，域名解析可被重绑定绕过），给出 CloudTrail 排查 SQL 与修复顺序：强制 IMDSv2 且跳数限 1、吊销并轮换凭据、修补服务、收缩角色权限。随后它自主定位 services/preview 的抓取代码，新增内网与元数据地址校验、逐跳重定向复检、固定已验证 IP 防重绑定，补写 8 项回归测试，61 项测试与类型检查通过，并提交 PR #481 关联 SEC-1042。产品能力还涵盖深度研究、文档与会议准备、邮件起草、跨系统流程自动化与代码库迁移升级；套餐含免费版、Pro 14.99 美元/月、Team 24.99 美元/人/月及企业私有化部署，强调数据驻留与自有模型。

---

## 5. 是的，P-256 大概已经“废了”

**原文标题**: Yes, P-256 is probably cooked

**原文链接**: [https://www.int08h.com/post/how-cooked-are-your-keys/](https://www.int08h.com/post/how-cooked-are-your-keys/)

2026年12月初，NSA的“12月2日公告”与AI在数学难题上的连续突破引发密码界震动。至今没有公开论文解释细节，只有传闻与旁证：P-256的实际安全强度可能远低于预期的128位（有人估算降到2^64～2^85），Curve25519乃至BLS签名与配对也可能被波及，共同线索或是约256位的子群阶。OpenAI据报已要求研究员不要借助AI研究可能破解密码学的问题（分解、离散对数、格问题等）。Schneier提醒须区分“小b break”与“大B Break”。Chrome宣布2027年3月15日起不再信任P-256的CA证书密钥；Let's Encrypt建议默认改用P-384与RSA-3072；OpenSSH把ssh-keygen默认改为P-384。文末还回顾了业界早已普及的后量子混合方案（OpenSSH、Cloudflare、AWS、Mullvad、Signal、Apple PQ3等），并警告最终媒体标题只会是“AI破解加密”，同时担忧审查与自我设限。

---

## 6. 谷歌Play Integrity封锁替代操作系统

**原文标题**: Google Play Integrity locks out alternative operating systems

**原文链接**: [https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems)

摘要：2022年谷歌宣布以Play Integrity API取代SafetyNet Attestation API，后者于2025年1月全面停用。由于设备认证依赖谷歌，需MEETS_DEVICE_INTEGRITY或MEETS_STRONG_INTEGRITY评级的应用只能在谷歌许可的系统上运行，且仅限Android 13及以上版本。2026年，GrapheneOS用户反映大众官方应用拒绝其控制车辆，客服称仅支持“受支持的操作系统版本”，排除GrapheneOS、LineageOS等第三方ROM，理由是依赖“安全相关组件与认证的Android标准”；大众Carnet API关停亦将第三方车辆数据接入收归官方应用。欧盟数字身份钱包应用同样强制Play Integrity，2025年2月有用户在其代码仓库请求移除该要求，导致LineageOS、GrapheneOS、解锁引导加载程序及旧设备无法使用政务证件；欧盟年龄验证应用（开发商Scytales）同年7月遭同样批评。谷歌称该API是防欺诈工具。GrapheneOS反驳称这是商业而非安全考量，指出硬件级证明API并允许其签名密钥即可支持GrapheneOS，更胜一筹； apps 拒绝只因GrapheneOS未授权GMS。开源方案Unified Attestation（Volla Systeme GmbH主导）遭GrapheneOS反对，认为其只是以厂商白名单取代谷歌把关。2026年3月摩托罗拉宣布与GrapheneOS基金会合作开发新机。

---

## 7. Anthropic 未能践行其理想

**原文标题**: Anthropic is not living up to its ideals

**原文链接**: [https://www.lesswrong.com/posts/Drj97tmuiWF3e9Xya/anthropic-is-not-living-up-to-its-ideals](https://www.lesswrong.com/posts/Drj97tmuiWF3e9Xya/anthropic-is-not-living-up-to-its-ideals)

无法访问该文章链接。我无法联网打开该 LessWrong 页面，因此不能核实并概括其内容。若你能将文章正文粘贴过来，我可以据此完成中文摘要。

---

## 8. 为什么不把 ESLint 用 Rust 重写？

**原文标题**: Why not rewrite ESLint in Rust?

**原文链接**: [https://github.com/eslint/eslint/discussions/21626](https://github.com/eslint/eslint/discussions/21626)

摘要：ESLint 维护者 Nicholas C. Zakas 在 GitHub 讨论（#21626）中回应“为何不用 Rust 重写 ESLint”。他指出：团队全为志愿者，最多每周约 10 小时，无力承担重写；成员与贡献者熟悉 JS/TS，改用 Rust 会流失大量人力；ESLint 靠自我“吃自己”做测试，换成 Rust 会脱离 JS 开发者的真实痛点；整个生态（规则、解析器、插件、处理器）基于 npm 包，Rust 与 JS 交互难度大。他强调 JavaScript 本身并不慢，V8 很快，性能瓶颈在于去优化、垃圾回收和慢路径，改进这些已带来 9–10% 提速，未来数月会持续优化。他还质疑重写后是否还能称为 ESLint。因健康与经济原因，他无法另起全新项目，但考虑通过 napi-rs 在局部引入 Rust（如新的 TypeScript 解析器）作探索。评论区多为感谢与支持，也有开发者提议创建 Rust 替代品或统一 ESTree/Babel/Prettier 数据表示。

---

## 9. 可验证奖励强化学习（RLVR）（电子书）

**原文标题**: Reinforcement Learning from Verifiable Rewards (eBook)

**原文链接**: [https://rlvrbook.com/](https://rlvrbook.com/)

摘要：本书系统介绍“可验证奖励强化学习”（RLVR）这一研究方向，即模型如何从可检查的任务结果、可执行反馈、形式化验证等可靠验证信号中学习并自我提升。全书围绕四类问题展开：哪些奖励可以被设计为可验证、这些奖励训练了模型的什么能力、该范式在哪些领域最为成功、又在何处失效。

作者特别说明其写作方式：第1—7章由作者口述并逐章修订；第8、10、11章与附录D由Claude根据笔记与资料生成初稿后再经作者多轮改写，全书约半数文字最初由模型起草，但每句话均经作者编辑；模型还协助规划结构、生成代码框架、绘制图表与公式。作者同时指出，任务越可验证越易改进，而写作极难验证。

本书面向尽可能广的读者，难度随章节递增：新手建议先读第1、2、7章；构建训练系统的读者可看第4、5、10章；关注前沿研究者宜读第9—11章。章节可独立阅读，并附有大量引用。致谢中提到受Nathan Lambert的RLHF著作启发，并感谢Excalidraw、Quarto开发者及M. C. Escher的艺术启发。

---

## 10. 人工智能驱动的诈骗经济：说服知识与消费者脆弱性赋能

**原文标题**: AI-Driven Scam Economy: Persuasion Knowledge, Consumer Vulnerability Empowerment

**原文链接**: [https://journals.sagepub.com/doi/10.1177/10949968261487442](https://journals.sagepub.com/doi/10.1177/10949968261487442)

摘要：无法访问该文章链接

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 2 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 3 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 4 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 5 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 6 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 7 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 8 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 9 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 10 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 11 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 12 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 13 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 14 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 15 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 16 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 17 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 18 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 19 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 20 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 21 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 22 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 23 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 24 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 25 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 26 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 27 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 28 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 29 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 30 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 31 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 32 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 33 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 34 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 35 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 36 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 37 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 38 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 39 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 40 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 41 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 42 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 43 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 44 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 45 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 46 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 47 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 48 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 49 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 50 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 51 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 52 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 53 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 54 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 55 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 56 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 57 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 58 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 59 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 60 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 61 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 62 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 63 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 64 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 65 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 66 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 67 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 68 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 69 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 70 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 71 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 72 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 73 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 74 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 75 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 76 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 77 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 78 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 79 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 80 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 81 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 82 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 83 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 84 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 85 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 86 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 87 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 88 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 89 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 90 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 91 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 92 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 93 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 94 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 95 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 96 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 97 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 98 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 99 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 100 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 101 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 102 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 103 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 104 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 105 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 106 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 107 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 108 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 109 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 110 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 111 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 112 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 113 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 114 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 115 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 116 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 117 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 118 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 119 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 120 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 121 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 122 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 123 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 124 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 125 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 126 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 127 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 128 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 129 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 130 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 131 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 132 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 133 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 134 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 135 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 136 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 137 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 138 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 139 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 140 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 141 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 142 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 143 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 144 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 145 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 146 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 147 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 148 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 149 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 150 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 151 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 152 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 153 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 154 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 155 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 156 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 157 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 158 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 159 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 160 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 161 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 162 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 163 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 164 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 165 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 166 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 167 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 168 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 169 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 170 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 171 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 172 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 173 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 174 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 175 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 176 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 177 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 178 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 179 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 180 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 181 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 182 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 183 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 184 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 185 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 186 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 187 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 188 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 189 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 190 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 191 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 192 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 193 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 194 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 195 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 196 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 197 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 198 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 199 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 200 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 201 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 202 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 203 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 204 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 205 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 206 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 207 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 208 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 209 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 210 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 211 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 212 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 213 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 214 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 215 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 216 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 217 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 218 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 219 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 220 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 221 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 222 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 223 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 224 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 225 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 226 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 227 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 228 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 229 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 230 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 231 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 232 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 233 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 234 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 235 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 236 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 237 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 238 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 239 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 240 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 241 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 242 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 243 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 244 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 245 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 246 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 247 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 248 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 249 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 250 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 251 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 252 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 253 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 254 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 255 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 256 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 257 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 258 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 259 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 260 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 261 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 262 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 263 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 264 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 265 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 266 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 267 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 268 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 269 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 270 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 271 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 272 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 273 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 274 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 275 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 276 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 277 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 278 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 279 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 280 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 281 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 282 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 283 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 284 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 285 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 286 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 287 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 288 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 289 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 290 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 291 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 292 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 293 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 294 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 295 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 296 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 297 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 298 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 299 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 300 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 301 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 302 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 303 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 304 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 305 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 306 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 307 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 308 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 309 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 310 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 311 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 312 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 313 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 314 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 315 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 316 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 317 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 318 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 319 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 320 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 321 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 322 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 323 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 324 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 325 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 326 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 327 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 328 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 329 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 330 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 331 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 332 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 333 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 334 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 335 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 336 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 337 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 338 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 339 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 340 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 341 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 342 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 343 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 344 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 345 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 346 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 347 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 348 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 349 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 350 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 351 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 352 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 353 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 354 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 355 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 356 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 357 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 358 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 359 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 360 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 361 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 362 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 363 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 364 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 365 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 366 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 367 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 368 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 369 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 370 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 371 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 372 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 373 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 374 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 375 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 376 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 377 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 378 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 379 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 380 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 381 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 382 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 383 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 384 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 385 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 386 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 387 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 388 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 389 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 390 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 391 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 392 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 393 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 394 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 395 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 396 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 397 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 398 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 399 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 400 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 401 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 402 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 403 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 404 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 405 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 406 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 407 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 408 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 409 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 410 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 411 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 412 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 413 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 414 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 415 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 416 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 417 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 418 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 419 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 420 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 421 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 422 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 423 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 424 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 425 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 426 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 427 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 428 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 429 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 430 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 431 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 432 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 433 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 434 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 435 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 436 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 437 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 438 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 439 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 440 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 441 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 442 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 443 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 444 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 445 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 446 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 447 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 448 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 449 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 450 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 451 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 452 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 453 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 454 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 455 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 456 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 457 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 458 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 459 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 460 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 461 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 462 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 463 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 464 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 465 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 466 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 467 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 468 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 469 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 470 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 471 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 472 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 473 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 474 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 475 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 476 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 477 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 478 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 479 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 480 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 481 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 482 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 483 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 484 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 485 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 486 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 487 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 488 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 489 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 490 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 491 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 492 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 493 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 494 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 495 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 496 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 497 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 498 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 499 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 500 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 501 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 502 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 503 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 504 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 505 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 506 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 507 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 508 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 509 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 510 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 511 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 512 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 513 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 514 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 515 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 516 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 517 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 518 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 519 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 520 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 521 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 522 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 523 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 524 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 525 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 526 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 527 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 528 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 529 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 530 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 531 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 532 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 533 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 534 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 535 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 536 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 537 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 538 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 539 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 540 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 541 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 542 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 543 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 544 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 545 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 546 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 547 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 548 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 549 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 550 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 551 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 552 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 553 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 554 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 555 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 556 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 557 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 558 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 559 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 560 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 561 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 562 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 563 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 564 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 565 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 566 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 567 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 568 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 569 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 570 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 571 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 572 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 573 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 574 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 575 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 576 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 577 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 578 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 579 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 580 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 581 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 582 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 583 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 584 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 585 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 586 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 587 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 588 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 589 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 590 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 591 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 592 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 593 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 594 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 595 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 596 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 597 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 598 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 599 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 600 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 601 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 602 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 603 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 604 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 605 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 606 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 607 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 608 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 609 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 610 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 611 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 612 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 613 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 614 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 615 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 616 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 617 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 618 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 619 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 620 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 621 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 622 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
