# Hacker News 热门文章摘要 (2026-12-06)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. OpenEMR电子病历平台遭大规模攻击

**原文标题**: OpenEMR Electronic Health Record Platform Under Siege

**原文链接**: [https://www.vulncheck.com/blog/openemr-under-siege](https://www.vulncheck.com/blog/openemr-under-siege)

VulnCheck的OpenEMR金丝雀实例遭入侵：攻击者窃取数据库凭据、植入Webshell与多架构后门。2026年11月8日起百余OpenEMR漏洞CVE公布，24小时内即遭利用；23天内12个IP对七国金丝雀发起1053次攻击，涉及8个CVE，以SQL注入（CVE-2026-124469，594次）与任意文件读写为主。攻击分三波：借disposeDocument读写sqlconf.php窃取明文凭据并验证载荷；用时间盲注提取MySQL版本与users_secure口令哈希；经命令注入投放pb_182930.sh，适配amd64/arm/mips等架构，含六种下载回退、每300秒回连伪装成Clarity/WPEngine的C2域名、五类持久化及SSH后门。尽管攻击活跃，CISA KEV仍未收录任何OpenEMR漏洞，VulnCheck KEV已自动收录八个。OpenEMR服务逾2亿患者，应及时修补，勿直接暴露公网。

---

## 12. 只管多学知识：如何在机器学习领域读博取得成功（2023）

**原文标题**: Just know stuff, or how to achieve success in a machine learning Ph.D (2023)

**原文链接**: [https://kidger.site/thoughts/just-know-stuff/](https://kidger.site/thoughts/just-know-stuff/)

作者在牛津大学完成数学博士学业，两年多写下12篇论文、4139个GitHub star、一本兼作论文的《神经微分方程》教材，并拿到大型科技公司offer。他对求教者的建议只有一句：拼命学知识——深入掌握本领域及邻近领域，才能产生新想法并识别坏主意。文末给出面向早期博士生的学习清单：机器学习（正反向自动微分、PyTorch与JAX、各类优化器、通用逼近定理、Transformer、U-Net、残差网络与GRU皆为离散化微分方程、GNN、PPO、扩散模型、分布式训练、贝叶斯超参优化）；科学计算（各类矩阵分解、最小二乘、微分方程数值解、蒙特卡洛与拟蒙特卡洛、浮点数陷阱、稀疏格式与预处理）；软件开发（拒绝烂代码，掌握代码规范与重构、Python高级特性、C++绑定、Julia多重分派、Haskell单子、Lisp宏、复杂度分析、测试与CI，并推荐用网络资源而非大学课程学习）；数学（测度论概率与积分、拓扑、实分析与泛函分析、常微分方程、傅里叶分析）；统计（似然、交叉验证、正则化与MAP等价、方差缩减），作者自承统计功底仍待加强。

---

## 13. GPU 随机数：加密计数器

**原文标题**: For random numbers on the GPU, encrypt a counter

**原文链接**: [https://klauria.tech/for-random-numbers-on-the-gpu-encrypt-a-counter/](https://klauria.tech/for-random-numbers-on-the-gpu-encrypt-a-counter/)

文章认为 GPU 上默认应避免逐数更新内部状态的 RNG，而用 Philox、Threefry 等 counter-based RNG，把线程、迭代和调用点组合成唯一计数器后加密或哈希生成随机数。这样无需读写 VRAM 状态，省显存和带宽，减少停顿；PyTorch、JAX、cuRANDDx 已采用。它更适合访存受限、随机数需求大的任务；若计算受限或初始化后只用一次，状态 RNG 可能更快。注意重复输入会产生重复序列，应全局唯一区分计数器，并尽量批量使用一次产生的多个随机数。

---

## 14. OpenAI mcpfs：MCP 文件系统工具

**原文标题**: OpenAI mcpfs: MCP Filesystem Tools

**原文链接**: [https://github.com/openai/mcpfs](https://github.com/openai/mcpfs)

摘要：mcpfs 是 OpenAI 的开发者演示项目（非生产可用），可将一个或多个 MCP 服务器以只读文件系统形式暴露：通过 Linux FUSE 本地挂载，或经 vhost-user virtio-fs 提供给 Linux 虚拟机。用 Cargo 构建出 mcpfs-fusefs、mcpfs-virtiofs、mcpfs 三个二进制（需 C 编译器、pkg-config 与 OpenSSL 头文件）。挂载目录含 tools/、resources/、skills/，资源、技能文件与工具可直接用常规 Unix 命令读写执行；工具是 Bash 脚本，支持 --help、命名选项与 JSON 输入，结果输出到 stdout，失败返回非零码。可用 search 在本地目录快照中检索名称与描述。挂载支持 https:// 与 stdio:// 端点、--server 命名多服务器、--resource、--bearer-token-env；建议用 https 传令牌。挂载即触发目录发现：上限 262,144 个节点、64 MiB 目录预算，超限则启动失败。缓存为每服务器 256 条/16 MiB、30 秒 TTL，重挂载才刷新名称与工具模式。元数据通过 user.mcp.* 扩展属性提供，工具调用经自定义 ioctl ABI 传递。virtio-fs 每连接有 8 个延迟打开/工具调用、1024 个打开文件等配额，仅应挂载受信任的服务器。

---

## 15. 国会下周国防授权表决恐危及加密通讯

**原文标题**: Congress Could Put Encrypted Messaging at Risk in Next Week's Defense Vote

**原文链接**: [https://www.eff.org/deeplinks/2026/12/congress-could-put-encrypted-messaging-risk-next-weeks-defense-vote](https://www.eff.org/deeplinks/2026/12/congress-could-put-encrypted-messaging-risk-next-weeks-defense-vote)

国会下周可能表决"必通过"的国防授权法案（NDAA），其中或塞入《停止儿童性虐待材料法案》（STOP CSAM Act），危及所有加密使用者的隐私与安全。今年7月，参议员霍利将该法案加入参院版NDAA，而NDAA程序会大幅限制辩论与修改空间，EFF认为国会不应在会期最后时刻仓促推进。文章指出，现行联邦法律已将故意持有或传播儿童性虐待材料定为重罪，平台知悉而不处理亦属违法，须向国家失踪与受虐儿童中心举报，否则最高罚款100万美元，新增规则并不必要。该法案进一步开放私人诉讼，可就"便利"侵害起诉平台；按此前的"轻率"标准，平台即便对内容毫无知悉也可能担责，包括根本无法读取消息的加密通讯应用。为降低诉讼风险，服务商或选择削弱甚至放弃加密、转而扫描私人消息。法案虽提供"技术上不可能且不损害加密"的抗辩，但被告须先被起诉、承受声誉损害与巨额律师费后才能申辩，小型服务商压力尤大。文章强调，加密保护所有人，尤其依赖加密通讯向信任者求助的儿童与暴力侵害幸存者，呼吁国会保障其沟通能力，而非危及加密。

---

## 16. 13年数据训练成就NASA的Prithvi人工智能模型

**原文标题**: 13 Years' Data Fuels NASA's Prithvi AI Model

**原文链接**: [https://quantumzeitgeist.com/nasa-prithvi-ai-years-data/](https://quantumzeitgeist.com/nasa-prithvi-ai-years-data/)

摘要：NASA首次将地球观测基础模型Prithvi部署到在轨平台，成为全球首个成功在轨道上运行的地球空间基础模型。该模型由NASA Landsat与欧洲空间局Sentinel-2卫星长达13年的全球地理空间数据训练而成。它先后在澳大利亚南州政府Kanyini卫星和国际空间站IMAGIN-e载荷上运行，成功预测了8月17日洛杉矶西北方向Gifford火情的火烧迹地，并验证了洪水识别能力，如预测飓风“海伦”导致的北卡罗来纳州诺曼湖周边洪水。项目首席研究员、阿德莱德大学博士后Andrew Du指出，Prithvi开源使他无需自行训练基础模型；其泛化能力强，只需上传小型解码器即可适配新任务，大幅节省卫星带宽，并可在数据下传前完成在轨分析，显著提升灾害评估等关键应用的响应速度。NASA首席科学数据官Kevin Murphy表示，开源共享加速了科学技术发展。

---

## 17. Freehand：极简通用智能体框架

**原文标题**: FreeHand

**原文链接**: [https://microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/)

“ bitter lesson”正降临智能体框架（harness）领域。主流框架在模型看到任务前就已固定提示词、工具集、超时和阈值式上下文压缩：对弱模型是拐杖，对前沿模型是牢笼。Freehand 只保留三样东西——约200字的运行环境说明、单一 bash 接口、可编辑的对话历史文件，并让模型可读取用量与成本，其余策略、执行与记忆全部交还模型。在五个领域、三个前沿模型家族的11项设置中，它全面超过各家第一方框架（Codex、Claude Code、Gemini CLI）：平均高出5.1分、成本低49%，同时速度更快（对照框架耗时多17–62%）；也优于 OpenCode、Pi、DeepSeek Harness 以及固定30秒超时、只能 bash 的 mini-swe-agent。用低端模型时第一方框架仍领先5.1–6.7分，而在前沿模型上顺序反转，Freehand 领先2.5–7.6分。案例显示，脚本化批量操作、按行检索长文档、自定义超时和去掉过度安全提示可显著降本增效。结论：模型越强，决策最少的框架越好——给模型自由发挥的空间！

---

## 18. Show HN：Ibex——面向 Polars 的 C++ 引擎与独立 DSL

**原文标题**: Show HN: Ibex a C++ engine for Polars and standalone DSL

**原文链接**: [https://ibexlang.org/polars.html](https://ibexlang.org/polars.html)

摘要：本文是 Show HN 项目介绍，作者展示了自研的 C++ 数据处理引擎 Ibex。它既可作为 Polars 的底层执行引擎，也提供一套可独立使用的领域特定语言（DSL）。文中给出了与基准测试（benchmark）对比的性能数据：在与 h2o 的 groupby（分组聚合）测试中，两者分别使用 8 核与单核进行对比，相对比值为 0.62×/0.45×。总体结果显示，在 8 核环境下 Ibex 在 50 个测试用例中有 42 个更快，在单核环境下 50 个用例中有 45 个更快，说明其在多数聚合场景下具备明显性能优势。不过作者也坦承存在短板：当按全部六个 id 列进行分组时，该用例在 8 核和单核两种情况下都慢于对比方案，提示其在此类高基数、多列分组场景仍有优化空间。

---

## 19. Show HN：Scene.p10node——一部镜头角度、景别与电影技法的实用手册

**原文标题**: Show HN: Scene.p10node – A handbook of camera angles, shots and film technique

**原文链接**: [https://scene.p10node.org/en](https://scene.p10node.org/en)

这是一篇在 Hacker News 上发布的 Show HN 项目帖。作者介绍了名为 Scene（站点为 scene.p10node）的在线工具：它定位为一本可视化查询手册，系统整理电影拍摄中的常用专业术语，包括镜头角度（如平视、俯拍、仰拍）、景别与镜头类型（远景、全景、中景、近景、特写等）以及各类运镜与叙事技法，帮助用户理解并正确使用“电影语言”。该项目主要面向导演、摄影、剪辑、影视专业学生及影迷，可用于学习入门、术语检索与创作沟通参考。原文正文内容极为简短，仅给出项目名称与一句话说明，未提供具体功能细节、使用方式或技术实现介绍。

---

## 20. 持续重塑：让卷的大小恰好合适

**原文标题**: Continuous reinvention: Volumes that fit

**原文链接**: [https://www.allthingsdistributed.com/2026/12/continuous-reinvention-volumes-that-fit.html](https://www.allthingsdistributed.com/2026/12/continuous-reinvention-volumes-that-fit.html)

EBS 团队发现客户最常问的是"能不能缩小卷"。由于文件系统数据分散、块设备并不知晓哪些块仍在被使用，直接缩卷会丢数据。过去十年为解决其他问题而打造的组件——每个卷一张表的 Physalia 元数据系统、把卷拆成跨多台存储服务器的分区以缩短修复时间（MTTR）并提升平均数据丢失时间（MTTDL）、动态放置系统、以及 Block Express 的新数据格式与间接映射层——恰好组合出新产品 EBS Adaptive Volumes：按实际写入的字节计费，无需再按峰值预留容量。其原理借鉴 SSD 的 TRIM/UNMAP/NVMe Deallocate 机制：文件系统告知设备哪些地址已失效；EBS 需在整条链路上透传这类删除请求并严格保持写入顺序，由 Nitro 卡拆分并调度到各服务器。快照按 chunk 增量上传，若 TRIM 删掉整个 chunk 会被误认为未变更，导致恢复卷时"复活"已删数据，因此引入墓碑 chunk，部分 TRIM 则在 chunk 内记录空洞。TRIM 现已对所有卷开放，而非仅限 Adaptive Volumes。

---

## 21. Show HN：面向 ESP32 与 Pico 2 的后量子安全启动

**原文标题**: Show HN: Post-quantum secure boot for the ESP32 and Pico 2

**原文链接**: [https://github.com/microtun/microtun-boot](https://github.com/microtun/microtun-boot)

microtun boot 是用 Rust 编写的实验性安全启动引导程序，复用 MCUboot 的片上格式（镜像头、TLV、trailer），并采用后量子签名方案 FN-DSA-512（仅配 SHA-256，基于 FIPS 206 前置草案）。每次启动都会先验证应用、执行待完成的升级，验证失败绝不启动，并拒绝加密和压缩镜像。支持 swap-using-scratch（测试/永久、回滚、断电续传）、仅覆盖、直接 XIP（可带回滚）等升级策略，以及防降级、最低版本、硬件安全计数器防回滚、vid/cid 等策略。镜像由 imgtool 构建、经 microtun-signer 签名，默认使用本机开发密钥，发布可用签名服务。支持 ESP32-C3/C5/C6、RP2350 Pico 2 与 Pico 2 W 及 QEMU。需 Rust 1.95+、imgtool、microtun-signer 0.16+。仓库按核心、各平台、构建辅助、芯片常量、板级与示例、测试等目录划分，测试含硬件在环与 QEMU 回归。该项目与 MCUboot 无隶属关系，采用双许可：PolyForm 非商业许可与单独的书面商业协议。

---

## 22. 你的硬件密钥还安全吗？为NSA引发的恐慌做一次“最强论证”

**原文标题**: Are Your Hardware Keys Still Safe? Steelmanning the NSA Panic

**原文链接**: [https://vpetersson.com/2026/12/05/are-your-hardware-keys-still-safe/](https://vpetersson.com/2026/12/05/are-your-hardware-keys-still-safe/)

2026年12月2日，NSA发布咨询（PP-26-4956），要求国家安全系统加速向后量子密码迁移，起因是AI实验室私下披露的密码学发现，而非量子计算突破；同日NSA、CISA与白宫联合声明称尚无紧迫广泛威胁。具体算法未公开，Go 维护者Valsorda认为256位椭圆曲线可能已被破解或明显弱化，P-256与Curve25519（含Ed25519）需重新评估；Schneier称恐慌过度但问题真实。文章以YubiKey为例做“最强论证”：咨询未豁免P-256、Chrome拟于2027年3月停止信任P-256证书密钥、攻击似属经典算法、现有设备固件不可修补、用户无法强制P-384、公钥易得、认证声明仍依赖经典算法。但反驳同样有力：结论未发表、登录只是签名而非密文、风险主要限于国家级高价值目标、硬件本身未被证明可破。建议按功能逐一评估暴露面，升级固件（5.6支持P-384、5.7支持RSA-3072/4096），有序迁移而非恐慌；TPM与手机安全芯片同样受影响。

---

## 23. 针对数据中心设备货运的盗窃案日益增多

**原文标题**: A growing number of heists target cargoes of kit for data centres

**原文链接**: [https://www.economist.com/united-states/2026/12/03/the-other-tech-smuggling-scheme](https://www.economist.com/united-states/2026/12/03/the-other-tech-smuggling-scheme)

摘要：无法访问该文章链接。（说明：我无法联网打开该网址，也无法核实这篇《经济学人》文章的实际内容，因此不能提供可靠的摘要；为避免编造信息，仅按您指定的格式回复。）

---

## 24. 你的注意力值10万美元

**原文标题**: Your Attention Costs $100k

**原文链接**: [https://tornikeo.com/your-attention-costs-100k/](https://tornikeo.com/your-attention-costs-100k/)

摘要：X上一些看似自然爆红的AI产品发布，其实是被明码标价买出来的。近期TypeSafe AI（Jev）、Tavus、Tacit、Truffle四个产品在X首页刷屏，实为营销机构Doomers AI操盘。10月TypeSafe宣布8700万美元融资时，Hacker News用户cootsnuck指出其至少花10万美元购买"有机"热度；如今该机构官网已将起价翻倍至20万美元。其创作者报价单显示，X技术类创作者每千次浏览40—50美元，单帖250至1万美元不等。操作流程是：发布前提炼一个可验证的爆款主张；按平均浏览量和受众匹配度（而非粉丝数）挑选账号，客户可事先剔除；给每位创作者不同的切入角度以免雷同被屏蔽（付费帖均带X的"付费合作"标签）；发布当天一小时内压缩引爆——创始人先发带演示视频的帖子，15分钟后第一波创作者转发评论，创始人持续在评论区互动，6小时后第二波，次日跟进。因X算法主要看首30—60分钟的互动速度，集中投放比分散一周有效得多。作者认为，普通人内容无人问津并非能力问题，而是这个游戏本就用钱就能赢。

---

## 25. 加州拟要求企业为顾客提供人工客服支持

**原文标题**: California to require businesses to provide customers with human support

**原文链接**: [https://calmatters.digitaldemocracy.org/bills/b-29278](https://calmatters.digitaldemocracy.org/bills/b-29278)

无法访问该文章链接（我无法联网浏览该网页，因此无法核实并概括文章的具体内容与要点）。

---

## 26. 强制颜色模式测试指南

**原文标题**: Forced Colour Testing

**原文链接**: [https://www.24a11y.com/2026/forced-colour-testing/](https://www.24a11y.com/2026/forced-colour-testing/)

摘要：强制颜色（forced colors）模式可由操作系统或浏览器把用户自定义的配色强制套用到网页上，重置网站原有颜色，帮助需要高对比或低对比的用户舒适地浏览。文章介绍如何开启该模式进行测试：Windows（Win 11 称“对比主题”，Win 10 及更早称“高对比主题”）支持全系统强制颜色，Chromium 与 Firefox 会自动跟随；可用左 Alt+左 Shift+Print Screen 快速切换。macOS、iOS、Android 及多数 Linux 桌面仅提升对比度，只触发 prefers-contrast，不支持强制颜色。浏览器方面，Firefox 可在“无障碍”中设置“网站对比度”为“自定义”；Chrome/Edge 可在开发者工具的“Rendering”面板中把“Emulate CSS media feature forced-colors”设为 active（仅供开发者测试）；Safari 暂不支持。为避免上线后出现回归，建议采用“左移测试”与视觉回归测试：用 Playwright 编写测试，通过 page.emulateMedia({ forced-color: active }) 截图并与基准快照比对，发现问题即失败；变更合理时用 --update-snapshots 更新快照。该方案对设计系统尤其有用，但不支持 WebKit，需为强制颜色测试指定 Chromium 或 Firefox。Puppeteer、Selenium、Backstop 目前均不支持传递该媒体特性。延伸阅读：Curtis Wilcox 的对比主题深度剖析、MDN 的 forced-colors 文档。

---

## 27. 运动增大肌肉体积可能主要源于抑制肌肉蛋白分解

**原文标题**: Exercise may increase muscle size primarily by reducing protein breakdown

**原文链接**: [https://www.cell.com/iscience/fulltext/S2589-0042(26)03807-1](https://www.cell.com/iscience/fulltext/S2589-0042(26)03807-1)

无法访问该文章链接

---

## 28. 只需一台大微波炉，几十秒就能做出水泥

**原文标题**: Making cement in seconds just needs a big microwave

**原文链接**: [https://arstechnica.com/science/2026/12/making-cement-in-seconds-just-needs-a-really-big-microwave/](https://arstechnica.com/science/2026/12/making-cement-in-seconds-just-needs-a-really-big-microwave/)

水泥约占全球人为二氧化碳排放的7.5%，其中仅约四成来自加热回转窑所燃化石燃料，其余源于石灰石受热分解释放的CO₂。加州大学伯克利分校环境工程师Paulo Monteiro团队在《自然》(2026)提出全新路线：不再长时间煅烧，而用微波在20秒内熔化原料。做法是把7.5微米粗、6毫米长的碳纤维混入磨细的石灰石与黏土粉末，微波下电荷在纤维尖端积聚放电形成等离子体，局部温度达2400°C，升降温速率超过每秒100°C，原料熔化而不自烧结。所得水泥在成分、抗压强度与和易性上与普通硅酸盐水泥完全一致，且快速加热保留了晶体缺陷，可作为成核位点使水化更快、脱模更早。更大气候意义在于回收旧混凝土：分选出砂石后剩余的水泥浆经微波处理可得达标熟料，能耗约2.7 GJ/吨、加热效率达80%（传统窑超3 GJ）；普通电网下排放约为商业基准的40%，若用可再生能源则每吨约86公斤CO₂，远低于传统的约900公斤。但成本估算约78美元/吨，高于传统约50美元；碳纤维持续耐热、回收再用及等离子体均匀化等工程难题仍待解决。

---

## 29. 动画猫咪帮你生成密码的网站

**原文标题**: Website where an animated cat generates your password

**原文链接**: [https://www.catpassword.com](https://www.catpassword.com)

摘要：这是一个以动画猫咪为主题的在线密码生成工具。全部运算在本地浏览器完成，调用系统自带的 Web Crypto API 产生加密级随机密码，不发送任何 API 请求，也不上传或存储密码；刷新或关闭标签页即从内存中清除。点击“生成”即可观看猫咪键盘行走、穿越传送门、隔空取物等动画，支持桌面与移动端。可按网站规则调整长度（8–48 位）并自由勾选大写、小写、数字与符号。FAQ 指出：判断密码生成器是否安全，关键看是否使用加密级随机数并只在本地保留结果；本工具不记录、不追踪密码，页面加载完成后可离线继续使用（动画可能需联网）；建议每个账户使用独立且尽量长的密码，尽可能 16 位以上，NIST 建议单一认证因素时至少 15 位；仍应配合 Bitwarden、1Password 或 Apple 密码等密码管理器保存密码，避免重复使用；若网站拒绝某个密码，可根据其长度与字符要求调整后重新生成。

---

## 30. 美国国家安全局、国家标准与技术研究院与后量子密码学（2022）

**原文标题**: NSA, NIST, and post-quantum cryptography (2022)

**原文链接**: [https://blog.cr.yp.to/20220805-nsa.html](https://blog.cr.yp.to/20220805-nsa.html)

摘要：Bernstein 在此博文中宣布对美国政府提起第二次诉讼，通过《信息自由法》调取国家安全局（NSA）内部史料，揭露其长期篡改公开密码标准的做法。文中梳理了 NSA 的沿革（1919 年“黑室”、1930 年信号情报处、1952 年更名 NSA）及其 1967 年“Minaret 工程”对反战人士、马丁·路德·金等的监控。1968 年国家 Bureau of Standards（NBS，后改称 NIST）就加密标准“向 NSA 求助”，内部文件显示 NSA 决定把算法“做得刚好弱到可被破译”，并与 IBM 的 Tuchman 合作设计 DES、把密钥限定为 56 位。Diffie 与 Hellman 早在标准化前即预言以两千万美元机器、每密钥五千美元成本可暴力破解；NSA 对外却宣称成本低三万倍。1997 年 DESCHALL 与 EFF 二十五万美元的“DES Cracker”数天破译 DES，FBI 的 Freeh 与 NSA 的 Crowell 仍声称执法部门不受暴力破解威胁，把低效当成安全。作者指出，1970 年代 Tuchman 与 NSA 主任 Inman 公开否认干预（“没 dictate 一根线”）的说法与内部记录相矛盾，并质疑此类破坏在今天的 NIST 后量子密码标准化过程中重演。

---

