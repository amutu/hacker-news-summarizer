# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-04.md)

*最后自动更新时间: 2026-12-04 04:57:28*
## 1. Prelude 9B：首个欧洲开源大模型

**原文标题**: Prelude 9B open European model

**原文链接**: [https://openeurollm.eu/blog/prelude-announcement](https://openeurollm.eu/blog/prelude-announcement)

OpenEuroLLM联盟正式发布首个模型Prelude 9B，这是一个全开源（Apache 2.0协议）的稠密文本基础模型。该模型基于Qwen 3架构（36层、decoder-only、RoPE、WSD策略），在意大利Leonardo超级计算机上使用1024块GPU、约10万亿tokens训练而成，配备自研256k BPE分词器，支持欧洲多语言。训练数据涵盖35种语言，由80%英语/数学/代码与20%其他语言构成，来源包括DCLM、Nemotron-CC、FinePDFs等语料库。多语言基准测试（Belebele、Global MMLU、INCLUDE等）中表现优异，与同规模开源模型竞争力相当。Prelude目前为纯基础模型，未经指令微调或安全对齐，不具对话能力，不可直接作为聊天机器人使用，知识截止2025年底。项目全面开源模型权重、训练数据、代码、日志及评估结果，支持transformers、vLLM、SGLang等框架，计划数周内发布指令微调版本。该项目由欧盟数字欧洲计划资助。

---

## 2. NixOS 26.11 发布

**原文标题**: NixOS 26.11 Released

**原文链接**: [https://nixos.org/blog/announcements/2026/nixos-2611/](https://nixos.org/blog/announcements/2026/nixos-2611/)

NixOS 26.11"Zokor"正式发布，由Scrumplex和yayayayaka担任发布经理。该版本将获七个月安全更新支持，截止2027年6月30日；上一版本26.05"Yarara"已弃用，将于2026年12月31日停止更新。本次发布汇聚3348位贡献者、73910次提交。Nixpkgs新增8486个软件包，更新23965个，移除3098个过时包；NixOS新增135个配置模块及2276个配置选项，同时移除36个模块和759个选项。GNOME升级至51版本，GCC更新至16，LLVM保持21。发布团队特别致谢了参与编辑发布说明的raf与Ross George、设计发布标志的Yohann Boniface，以及基础设施团队和Nixpkgs预发布团队，并表示期待下一版本NixOS 27.05"Axolotl"的到来。

---

## 3. 开放权重模型与前沿差距有多大？

**原文标题**: How Far Behind Are Open-Weight Models?

**原文链接**: [https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)

作者借助Artificial Analysis的Progress Index v1，量化了2024年5月至2026年12月间开放权重模型与专有前沿模型的性能落差。其方法为：在每个开放权重模型权重公开之日，回查专有模型首次达到或超越同等评分的日期，二者之差即为"发布滞后"。

数据显示，多款旗舰开放权重模型发布时落后专有前沿约2至6个月：Llama 3.1 405B落后71天，DeepSeek-R1落后130天，Kimi K3落后95天，Amazon Ergo落后175天。

截至2026年12月3日，Claude Fable 5.2以368分领跑专有前沿。开放权重方面，Kimi K3.1 Pro以337分居首，对应Claude Fable 5.1九十三天前的水平（约3个月），其权重11月4日公开时滞后为64天；Amazon Ergo以323分领跑美国开放权重，对应Claude Fable 5一百七十七天前的水平（约6个月）。中美开放权重领先者之间由此拉开约3个月的代差。作者亦指出，各实验室可能已在内部私有模型上更早触及这些分数。

---

## 4. COBOL 版 Laravel

**原文标题**: Laravel for COBOL

**原文链接**: [https://github.com/pihedy/laravel-cobol](https://github.com/pihedy/laravel-cobol)

本文为一个名为"COBOL 版 Laravel"的非官方讽刺项目文档，声称将 Laravel 框架理念移植到 COBOL 语言，口号为"自信交付，理解可选"。核心理念是：AI 时代开发者无需读懂代码，而 COBOL 的冗长（一个端点 188 行，PHP 仅 1 行）反而为 AI 代理提供了更丰富的上下文。项目以 COBOL 语法实现了路由（PROCEDURE DIVISION 声明）、类 Eloquent ORM（VSAM 文件驱动）、中间件（PERFORM VARYING 洋葱模型）、Blade 模板及 RACF 认证等功能。性能测试显示，在同等 5 美元 VPS 环境下，COBOL 版吞吐量低于 PHP 版（80 vs 137 请求/秒），但 p99 尾部延迟更优（约 250ms vs 700ms），作者戏称这是"六十年批处理训练出的稳定性"。项目提供仿 Laravel 的 CLI 工具 cobtisan，支持路由生成、控制器脚手架、数据迁移与测试，路线图显示多数功能仍待 AI 代理完成。文档明确声明本项目与 Laravel 官方无任何关联，纯属恶搞与评论。

---

## 5. Tailscale v1.106 引入后量子密钥交换

**原文标题**: Post-quantum key exchange in Tailscale v1.106

**原文链接**: [https://tailscale.com/blog/pqc-key-exchange](https://tailscale.com/blog/pqc-key-exchange)

2026年12月2日，美国国家安全局（NSA）发布声明，建议加速向_post-quantum cryptography_（PQC）过渡，并指出前沿AI实验室已私下披露影响现有加密系统安全的新发现。Tailscale借此契机，在v1.106版本中推出后量子密钥交换，作为其PQC转型的第一步。核心改动为混合握手机制：两台v1.106及以上版本的设备在建立隧道时，会在标准WireGuard握手基础上额外执行一次临时ML-KEM-768密钥协商，策略类似主流浏览器在TLS中采用的做法。只要WireGuard或ML-KEM-768其中任一算法未被攻破，密钥即保持安全；若对端版本较旧，则自动回退至标准WireGuard握手。此次升级旨在抵御"先收集、后解密"攻击——攻击者即便已录下当前流量，未来也须同时攻破两套体系方能还原密钥。协议变更已通过密码学家Deirdre Connolly审核。Tailscale强调，这仅是PQC过渡的起点，后续仍将持续推进相关工作。

---

## 6. Rex 现已面向所有人开放

**原文标题**: Rex is now available to everyone

**原文链接**: [https://www.superlogical.com/updates/rex-available-to-everyone](https://www.superlogical.com/updates/rex-available-to-everyone)

Rex 正式取消等待名单，无需邀请或注册即可下载使用。这款"魔法终端"将终端前端与多路复用后端合一，公测两个多月吸引近14万人参与，如今已有数万用户将其作为日常工具。目前已覆盖 macOS 原生应用、iOS 设备远程连接，以及 Linux、Windows、FreeBSD 服务器端。核心亮点包括：原生流畅界面、命令面板、Activity Mode 进程分组与通知、跨设备复制粘贴、断线或重启后会话自动恢复，支持 SSH、Unix 套接字及 Tailscale 连接。Rex 专为 AI 代理与脚本设计，提供 CLI 和 Lua 接口，可远程启动命令、读取屏幕输出、监听事件，并通过开放协议标识进程状态。Rex 完全免费、无需账号、支持自托管，且不含任何遥测或数据收集。未来 Windows 原生版仍处于 alpha 阶段，预计2027年初正式发布；Linux 原生客户端也将于新一年推进。

---

## 7. MiniMax M4 模型发布

**原文标题**: Introducing MiniMax M4

**原文链接**: [https://github.com/MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

MiniMax-M4是一款即将开源权重的原生多模态混合专家（MoE）模型，拥有2.74万亿总参数、每token激活66B参数及100万token上下文窗口。该模型通过深度模型-系统协同设计最大化计算效率，采用硬件感知设计将训练与推理负载推至硬件功率上限，实现高计算利用率。针对异构硬件的HBM容量瓶颈，模型引入MiniMax稀疏注意力2（MSA2）与MFlashKV技术，可将运行时KV缓存直接卸载至SSD而不增加延迟。在强化学习阶段，采用"先扩展后收缩"策略：跨多集群与领域专家并行训练专用模型，再通过多教师在线策略蒸馏（MOPD）将各能力整合为统一模型。评测表明，M4在长周期编码与智能体任务上表现突出，推动开源模型智能前沿；同时具备高推理效率——在昇腾950DT加速器上，M4的吞吐量与延迟表现优于GB300上运行的许多小型开源模型。

---

## 8. Cloudflare将于2027年实现全面后量子加密

**原文标题**: Cloudflare will be fully post-quantum in 2027

**原文链接**: [https://blog.cloudflare.com/project-quantum-leap/](https://blog.cloudflare.com/project-quantum-leap/)

Cloudflare宣布将全面过渡到后量子密码学的目标从2029年提前至2027年。自2016年起，Cloudflare持续推动后量子安全：2017年发布开源后量子代码，2022年面向所有用户免费提供后量子加密，目前73%的浏览器连接已采用后量子加密。此次加速源于AI加速量子研究带来的新风险，以及美国NSA、CISA等机构联合声明要求行业尽快升级数字基础设施。迁移分两步：先升级加密以抵御"先存储后解密"威胁，再推进认证（MTC证书与JWT）。新时间线为：2026年底内部证书机构支持后量子密码；2027年一季度发行首批基于MTC的后量子证书；二季度全面支持后量子TLS、SSH及JWT；年内所有产品与基础设施完成迁移。对使用Cloudflare的用户，即使自身服务器尚未升级，访客到Cloudflare的连接已默认启用后量子加密，源站也可经Cloudflare Tunnel获得后量子保护。所有后量子功能均免费提供，Cloudflare将联合标准组织、厂商及开源社区，共同推进整个互联网的后量子过渡。

---

## 9. S3 虫洞上线

**原文标题**: Launching S3 Wormhole

**原文链接**: [https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html)

Craig Percival 以 AWS 官方博客风格发布 S3 Wormhole——一种利用 EC2 与同区域 S3 间数据传输免费的特性，将跨可用区流量经 S3 中转以规避 0.02 美元/GB 跨 AZ 传输费的技术方案。原理为：源 AZ 端点将流量写入 S3 对象，目标 AZ 端点读取后注入 EC2 网络。性能上，基于 Graviton4 的 c8gn.8xlarge 实例实测可达 10 Gbps TCP 与 41.2 Gbps UDP 吞吐；10 Gbps 流量经 Wormhole 每小时仅 5.92 美元，较直连 90 美元节省 93%。但限制颇多：须用网关 VPC 端点而非 NAT 网关；每对象数据量需不低于 270 KB 方划算，对应最低吞吐 86.4 Mbps；固有高延迟须配合 BBR 等拥塞控制算法；安全组须以 IP 或 CIDR 配置而非引用；且仅限单区域内部，跨区域仍产生费用。文章末尾 FAQ 以幽默口吻明确声明：这不是 AWS 官方服务，作者以个人身份发布，未经公司授权，风格戏仿而技术细节严谨。

---

## 10. 斯特勒海牛：人类导致的首个海洋哺乳动物历史灭绝

**原文标题**: Steller's sea cow: First historical extinction of a marine mammal at human hands

**原文链接**: [https://www.nhm.ac.uk/discover/stellers-sea-cow-first-historical-extinction-of-marine-mammal-at-human-hands.html](https://www.nhm.ac.uk/discover/stellers-sea-cow-first-historical-extinction-of-marine-mammal-at-human-hands.html)

摘要：斯特勒海牛是人类活动导致的首个有历史记载的海洋哺乳动物灭绝案例，也是人类世（Anthropocene）的重要标志事件。该物种由德国博物学家斯特勒于1741年在白令海沿岸首次进行科学描述，是一种体型庞大的海洋哺乳动物，其形态在现生生物中已无近似物种。令人震惊的是，从被正式发现到彻底灭绝仅历时约27年，人类的过度猎杀在极短时间内将这一独特物种从地球上完全抹去。斯特勒海牛的迅速消亡深刻揭示了早期人类活动对海洋生态系统的巨大破坏力，也警示着当今世界生物多样性面临的严峻威胁。作为首个因人类之手而灭绝的海洋哺乳动物，它的故事成为生态保护与可持续发展讨论中不可或缺的历史镜鉴，提醒人们反思人类与自然的关系，珍视并守护地球上现存的海生物种。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 2 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 3 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 4 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 5 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 6 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 7 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 8 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 9 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 10 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 11 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 12 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 13 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 14 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 15 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 16 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 17 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 18 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 19 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 20 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 21 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 22 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 23 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 24 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 25 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 26 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 27 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 28 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 29 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 30 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 31 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 32 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 33 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 34 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 35 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 36 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 37 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 38 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 39 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 40 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 41 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 42 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 43 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 44 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 45 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 46 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 47 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 48 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 49 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 50 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 51 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 52 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 53 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 54 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 55 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 56 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 57 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 58 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 59 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 60 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 61 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 62 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 63 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 64 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 65 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 66 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 67 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 68 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 69 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 70 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 71 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 72 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 73 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 74 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 75 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 76 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 77 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 78 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 79 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 80 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 81 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 82 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 83 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 84 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 85 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 86 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 87 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 88 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 89 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 90 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 91 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 92 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 93 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 94 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 95 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 96 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 97 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 98 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 99 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 100 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 101 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 102 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 103 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 104 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 105 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 106 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 107 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 108 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 109 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 110 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 111 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 112 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 113 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 114 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 115 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 116 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 117 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 118 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 119 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 120 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 121 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 122 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 123 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 124 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 125 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 126 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 127 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 128 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 129 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 130 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 131 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 132 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 133 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 134 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 135 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 136 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 137 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 138 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 139 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 140 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 141 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 142 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 143 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 144 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 145 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 146 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 147 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 148 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 149 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 150 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 151 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 152 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 153 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 154 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 155 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 156 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 157 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 158 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 159 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 160 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 161 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 162 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 163 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 164 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 165 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 166 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 167 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 168 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 169 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 170 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 171 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 172 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 173 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 174 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 175 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 176 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 177 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 178 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 179 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 180 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 181 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 182 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 183 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 184 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 185 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 186 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 187 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 188 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 189 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 190 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 191 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 192 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 193 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 194 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 195 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 196 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 197 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 198 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 199 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 200 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 201 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 202 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 203 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 204 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 205 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 206 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 207 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 208 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 209 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 210 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 211 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 212 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 213 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 214 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 215 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 216 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 217 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 218 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 219 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 220 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 221 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 222 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 223 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 224 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 225 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 226 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 227 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 228 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 229 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 230 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 231 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 232 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 233 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 234 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 235 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 236 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 237 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 238 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 239 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 240 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 241 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 242 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 243 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 244 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 245 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 246 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 247 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 248 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 249 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 250 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 251 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 252 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 253 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 254 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 255 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 256 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 257 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 258 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 259 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 260 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 261 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 262 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 263 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 264 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 265 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 266 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 267 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 268 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 269 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 270 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 271 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 272 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 273 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 274 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 275 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 276 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 277 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 278 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 279 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 280 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 281 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 282 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 283 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 284 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 285 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 286 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 287 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 288 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 289 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 290 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 291 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 292 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 293 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 294 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 295 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 296 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 297 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 298 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 299 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 300 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 301 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 302 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 303 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 304 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 305 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 306 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 307 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 308 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 309 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 310 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 311 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 312 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 313 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 314 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 315 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 316 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 317 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 318 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 319 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 320 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 321 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 322 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 323 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 324 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 325 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 326 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 327 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 328 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 329 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 330 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 331 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 332 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 333 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 334 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 335 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 336 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 337 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 338 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 339 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 340 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 341 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 342 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 343 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 344 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 345 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 346 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 347 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 348 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 349 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 350 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 351 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 352 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 353 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 354 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 355 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 356 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 357 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 358 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 359 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 360 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 361 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 362 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 363 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 364 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 365 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 366 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 367 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 368 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 369 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 370 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 371 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 372 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 373 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 374 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 375 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 376 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 377 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 378 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 379 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 380 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 381 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 382 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 383 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 384 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 385 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 386 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 387 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 388 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 389 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 390 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 391 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 392 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 393 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 394 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 395 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 396 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 397 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 398 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 399 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 400 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 401 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 402 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 403 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 404 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 405 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 406 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 407 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 408 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 409 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 410 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 411 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 412 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 413 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 414 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 415 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 416 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 417 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 418 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 419 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 420 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 421 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 422 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 423 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 424 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 425 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 426 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 427 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 428 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 429 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 430 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 431 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 432 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 433 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 434 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 435 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 436 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 437 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 438 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 439 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 440 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 441 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 442 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 443 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 444 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 445 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 446 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 447 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 448 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 449 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 450 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 451 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 452 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 453 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 454 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 455 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 456 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 457 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 458 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 459 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 460 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 461 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 462 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 463 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 464 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 465 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 466 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 467 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 468 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 469 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 470 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 471 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 472 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 473 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 474 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 475 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 476 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 477 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 478 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 479 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 480 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 481 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 482 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 483 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 484 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 485 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 486 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 487 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 488 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 489 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 490 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 491 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 492 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 493 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 494 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 495 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 496 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 497 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 498 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 499 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 500 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 501 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 502 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 503 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 504 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 505 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 506 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 507 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 508 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 509 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 510 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 511 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 512 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 513 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 514 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 515 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 516 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 517 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 518 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 519 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 520 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 521 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 522 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 523 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 524 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 525 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 526 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 527 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 528 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 529 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 530 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 531 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 532 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 533 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 534 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 535 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 536 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 537 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 538 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 539 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 540 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 541 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 542 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 543 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 544 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 545 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 546 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 547 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 548 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 549 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 550 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 551 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 552 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 553 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 554 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 555 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 556 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 557 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 558 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 559 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 560 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 561 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 562 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 563 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 564 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 565 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 566 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 567 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 568 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 569 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 570 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 571 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 572 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 573 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 574 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 575 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 576 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 577 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 578 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 579 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 580 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 581 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 582 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 583 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 584 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 585 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 586 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 587 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 588 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 589 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 590 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 591 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 592 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 593 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 594 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 595 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 596 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 597 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 598 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 599 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 600 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 601 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 602 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 603 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 604 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 605 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 606 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 607 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 608 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 609 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 610 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 611 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 612 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 613 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 614 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 615 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 616 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 617 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 618 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 619 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 620 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
