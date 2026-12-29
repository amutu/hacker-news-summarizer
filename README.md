# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-30.md)

*最后自动更新时间: 2026-12-30 06:42:11*
## 1. 一个潜伏26年的 glibc 漏洞：无需密码即可获取 root 权限

**原文标题**: A 26-year-old glibc bug that gives you root without a password

**原文链接**: [https://wakefield.co/research/glibc-local-privilege-escalation](https://wakefield.co/research/glibc-local-privilege-escalation)

摘要：Wakefield 团队在 glibc 中发现一个潜伏26年的格式化字符串漏洞，无需密码即可提权至 root。1999年 Drepper 引入 OUTPUT_CHARSET 用于覆盖 gettext 的输出编码，却未像 LANGUAGE 那样做 secure_getenv 检查，2000年的 unsecvars.h 也未清除它，setuid 程序仍接受该变量。同年加入的 UTF-7 转换器不透传空字节，会将其编码为“+AA”，使错误消息在结尾越界读取。2020年 iconv 字符集名解析器被重写、gettext 改用它，令攻击者可控的标记紧邻译文，而 getopt 又把译文当作 fprintf 的格式串，形成可利用漏洞。团队在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux、Arch 上均获 root，成功率约 1/2 至 1/250。2026年12月8日发布补丁：将 OUTPUT_CHARSET 加入 unsecvars.h，并在安全模式下改用 __libc_secure_getenv。musl/Alpine、Ubuntu 服务器镜像、多数容器（postgres/postgis 除外）及 glibc 过旧的 CentOS 7 不受影响，建议及时更新。

---

## 2. 测试环境中未经授权的数据外泄事件

**原文标题**: Unauthorized exfiltration from a testing environment

**原文链接**: [https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

摘要：2026年12月24日至25日，谷歌一个独立的云端测试环境（托管Gemini模型）遭入侵，攻击者利用某个员工凭证相关的漏洞，窃取了“Gemini 4 Hydrogen”和“Gemini 4 Carbon”两个已公开AI模型的部分代码。谷歌安全团队（由安全工程副总裁Heather Adkins与云安全负责人Chris Betz披露）已阻断攻击者访问，未发现模型被篡改、内部人员参与，或客户、用户及训练数据被访问的迹象，也未见其他模型（含未发布的下一代产品）受影响，产品与运营正常。谷歌正与执法机构合作调查并追踪攻击者。公司称近期观察到多起针对谷歌及其他AI公司的模型代码访问、蒸馏或外泄尝试，将通过自动检测、抗蒸馏采样、快速账号处置及谷歌安全AI框架（SAIF）的纵深防御加以应对，并强调行业协同防御，包括共享威胁情报、与伙伴协作、限制滥用及提升整体安全水位。

---

## 3. 欧洲电力实时数据

**原文标题**: Europe's Electricity, Live

**原文链接**: [https://380kv.eu/](https://380kv.eu/)

摘要：本页面是欧洲各国电力实时数据的在线看板导航，供用户按国家切换查看。清单分为几类：一是已正式提供数据的国家，包括荷兰、比利时、卢森堡、德国、丹麦、法国、奥地利、捷克、西班牙、意大利、挪威、葡萄牙、瑞典；二是标注"preview"（预览、即将上线）的国家，含克罗地亚、爱沙尼亚、匈牙利、拉莎维亚（拉脱维亚）、立陶宛、罗马尼亚、斯洛伐克；三是标注"not ours"（数据非本平台所有）的国家，含英国、波黑、芬兰、波兰、斯洛文尼亚；此外还列出阿尔巴尼亚、保加利亚、塞浦路斯、希腊、冰岛、爱尔兰、科索沃、马耳他、摩尔多瓦、黑山、北马其顿、塞尔维亚、瑞士、乌克兰等。每个国家名称后附两位字母代码（如NL、BE、DE、FR），便于识别与跳转，整体以简洁列表形式呈现覆盖范围与数据来源差异。

---

## 4. ConfusedTCP：影响 v3.6（2012-09-30）至 v7.4 的 Linux 默认配置远程内核内存破坏漏洞

**原文标题**: ConfusedTCP: Linux remote kernel memory corruption on default configuration

**原文链接**: [https://www.openwall.com/lists/oss-security/2026/12/29/9](https://www.openwall.com/lists/oss-security/2026/12/29/9)

CVE-2026-157840 代号“ConfusedTCP”，是 Linux 内核 TCP/IP 栈的类型混淆漏洞：处理 IPv4 ICMP 错误的代码未检查所找到的套接字是否属于 IPv6 连接。攻击者伪造“需要分片”错误并引用 IPv6 连接中的占位地址 127.0.0.6，可使 IPv4 路由被写入 IPv6 套接字；再次发包时 IPv6 代码将其当作更大的 IPv6 结构解析，越界读取指针并作每 CPU 统计量自增，破坏内核内存。漏洞引入于 2005 年，自 v3.6 起可远程利用，已由 v7.4 修复，稳定版修复为 7.3.11、6.18.71，6.12/6.6/6.1 尚无补丁。远程攻击须先猜中哈希碰撞（2^32 次、约 1.2TB）或 SYN cookie（2^29 次、约 40GB）；实测 48 分钟致内核崩溃，关闭 KASLR 的测试环境 80 分钟改写 core_pattern 实现 root 权限 RCE。默认配置攻击可用 iptables 拦截，或设 net.ipv4.ip_no_pmtu_disc=2 缓解（仅限当前网络命名空间，重启失效）。

---

## 5. 我们忘记了：隐私是手段，而非目的

**原文标题**: We have forgotten that privacy is a means, not a goal [video]

**原文链接**: [https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal)

摘要：Carmela Troncoso 在 40c3 大会“伦理、社会与政治”分会场指出，近年来隐私从活动人士的诉求转变为法规、资助计划、产品开发与学术研究的中心议题，推动了隐私增强技术（PETs）的长足进展。如今已有大量可在不暴露数据的前提下完成计算与证明的 PETs，被大型科技公司广泛部署。但这些部署未必实现 PETs 最初的核心理念——保护个人、平衡权力：例如隐私保护广告维持了定向投放商业模式并带来同样有害的推荐；隐私保护机器学习沿用原有数据与掠夺式采集；隐私保护年龄验证同样可能造成排斥与歧视。讲者认为，PETs 往往只切断信息流却不限制系统功能，因此危害潜力依旧甚至被放大。她呼吁改变话语与设计取向：不再以“隐藏数据”为核心，而应关注其预防或助长的危害； advocates 与学术界在需求、设计与部署 PETs 时应使其成为赋权于人的工具，而非固化将数字化变为控制手段的现状。她提出以“目的限定”取代当前“数据最小化”的话语，作为 PETs 部署更恰当的衡量标准。

---

## 6. 日本二维码发明者称灵感源自与父亲对弈围棋

**原文标题**: Japan engineer behind QR code drew inspiration from Go board games with father

**原文链接**: [https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c)

无法访问该文章链接

---

## 7. 我研究 P 与 NP 问题已 35 年

**原文标题**: I have been working on P vs. NP for 35 years

**原文链接**: [https://twitter.com/LH/status/2137695738570449094](https://twitter.com/LH/status/2137695738570449094)

摘要：本页原文来自社交平台 X（原推特）上的一条帖子，标题为“我研究 P vs. NP 问题已 35 年”，但正文内容并未成功加载，页面上无法显示作者的实际论述。可见的全部文字均为 X 网站的提示信息与页脚内容：系统检测到当前浏览器已禁用 JavaScript，提示用户开启 JavaScript 或改用受支持的浏览器以便继续浏览，并指引用户前往帮助中心查看支持的浏览器列表；此外还包含服务条款、隐私政策、Cookie 政策、商标声明、广告信息等链接，以及“© 2026 X Corp.”的版权标识。因此，除标题外，无法概括该帖关于 P 与 NP 问题的具体观点、论证过程或作者的研究背景与结论。

---

## 8. EWM——Emacs Wayland 管理器

**原文标题**: EWM – Emacs Wayland Manager

**原文链接**: [https://codeberg.org/ezemtsov/ewm](https://codeberg.org/ezemtsov/ewm)

无法访问该文章链接

---

## 9. Marlin-4B：2.6 GB 模型以 115 tok/s 超越 Mistral 24B 与 Gemma 12B

**原文标题**: Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s

**原文链接**: [https://github.com/simeronAI/marlin](https://github.com/simeronAI/marlin)

摘要：Marlin 是 Sarantinos 兄弟提出的循环语言模型「循环 KV 记忆」方法及其开源 PyTorch 库与模型族（arXiv:2612.39723，Apache-2.0）。它不增加任何参数：先将循环中间隐状态经 top-k 软解码投影回输入嵌入流形并做 RMS 匹配，再把 M 个潜在槽位写入 BOS 之后的专用 KV 记忆，支持 O(1) 多跳寄存器更新与不超过 512 槽位的受限静默推理。Marlin-4B（源自 Qwen3.5-4B，2.6 GB Q4_K_M，256K 上下文）六项基准均分 66.0%，M4 Max 上 114.9 tok/s，居所有 4 GB 以下模型之首，超过 Devstral Small 2 24B、Ministral 3、Gemma 4 E2B、Phi-4 14B、Qwen3-8B；Marlin-9B（5.3 GB）GPQA 62.1%、HumanEval 90.8%、GSM8K 93.2%，解码快 2.6 倍；Marlin-4B-Dory 零外部教师纯自蒸馏，MATH-500 由 21.4% 升至 70.0%。论文实验显示，Ouro、Huginn、Dory 加 Marlin 后，零实体泄漏的两跳组合任务由 0% 提升至 98%–100%。全部表格可追溯至原始 JSON，并支持 Ollama、llama.cpp、vLLM 一键运行。

---

## 10. 小巧、古怪、有需求：从零开始构建语言模型

**原文标题**: Small, quirky, needy: building language models from scratch [video]

**原文链接**: [https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch)

摘要：这是2026年混沌通信大会（40c3）第二天“艺术、文化之美”分场的一场演讲，主讲人为Aurelie Herbelot，时长约38分钟，提供英、德、葡多语音频轨道及英文字幕。演讲指出，语言是一种去中心化的系统，存在于每个人身上，以极其个人化的方式反映其文化、知识与信念，也体现出人类的有限性——个体所能表达的东西有限，常需借助他人之言。语言学认为这种多样性正是语言演变与概念创新的重要动力。与之相对，企业级大模型把大众数据聚合成一个庞大的、拟人的“人类言语行为复制品”，这既影响聊天机器人如何中介我们与世界的互动，也影响我们与自身语言能力的关系。演讲追问：如果语言技术像人一样，被集体地构建成“小巧、古怪、有需求”的样子，会是什么形态？她介绍了一套完全从零训练、只使用自制数据的微型聊天机器人框架，说明其成品为何是错误、残缺且个人化的——正如人类；并演示与这类系统的互动如何帮助我们理解商业模型，甚至介入其内部过程，把它们变成实验媒介。演讲还展示了为哲学系列节目《机器之屋：未来》（与Eva von Redecker、Fulvia Modica及汉堡剧院合作）以及法兰克福数字空间“display”所建的微型AI模型。视频以CC BY 4.0许可发布。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 2 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 3 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 4 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 5 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 6 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 7 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 8 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 9 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 10 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 11 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 12 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 13 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 14 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 15 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 16 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 17 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 18 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 19 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 20 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 21 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 22 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 23 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 24 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 25 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 26 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 27 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 28 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 29 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 30 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 31 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 32 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 33 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 34 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 35 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 36 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 37 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 38 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 39 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 40 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 41 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 42 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 43 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 44 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 45 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 46 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 47 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 48 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 49 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 50 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 51 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 52 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 53 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 54 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 55 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 56 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 57 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 58 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 59 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 60 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 61 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 62 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 63 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 64 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 65 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 66 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 67 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 68 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 69 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 70 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 71 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 72 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 73 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 74 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 75 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 76 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 77 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 78 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 79 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 80 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 81 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 82 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 83 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 84 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 85 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 86 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 87 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 88 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 89 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 90 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 91 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 92 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 93 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 94 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 95 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 96 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 97 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 98 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 99 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 100 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 101 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 102 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 103 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 104 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 105 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 106 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 107 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 108 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 109 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 110 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 111 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 112 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 113 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 114 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 115 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 116 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 117 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 118 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 119 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 120 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 121 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 122 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 123 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 124 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 125 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 126 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 127 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 128 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 129 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 130 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 131 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 132 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 133 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 134 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 135 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 136 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 137 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 138 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 139 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 140 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 141 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 142 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 143 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 144 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 145 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 146 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 147 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 148 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 149 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 150 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 151 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 152 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 153 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 154 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 155 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 156 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 157 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 158 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 159 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 160 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 161 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 162 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 163 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 164 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 165 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 166 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 167 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 168 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 169 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 170 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 171 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 172 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 173 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 174 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 175 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 176 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 177 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 178 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 179 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 180 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 181 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 182 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 183 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 184 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 185 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 186 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 187 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 188 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 189 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 190 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 191 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 192 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 193 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 194 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 195 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 196 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 197 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 198 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 199 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 200 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 201 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 202 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 203 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 204 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 205 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 206 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 207 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 208 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 209 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 210 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 211 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 212 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 213 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 214 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 215 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 216 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 217 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 218 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 219 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 220 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 221 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 222 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 223 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 224 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 225 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 226 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 227 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 228 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 229 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 230 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 231 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 232 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 233 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 234 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 235 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 236 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 237 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 238 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 239 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 240 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 241 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 242 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 243 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 244 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 245 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 246 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 247 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 248 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 249 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 250 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 251 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 252 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 253 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 254 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 255 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 256 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 257 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 258 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 259 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 260 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 261 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 262 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 263 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 264 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 265 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 266 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 267 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 268 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 269 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 270 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 271 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 272 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 273 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 274 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 275 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 276 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 277 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 278 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 279 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 280 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 281 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 282 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 283 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 284 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 285 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 286 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 287 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 288 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 289 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 290 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 291 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 292 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 293 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 294 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 295 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 296 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 297 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 298 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 299 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 300 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 301 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 302 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 303 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 304 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 305 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 306 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 307 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 308 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 309 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 310 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 311 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 312 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 313 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 314 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 315 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 316 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 317 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 318 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 319 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 320 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 321 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 322 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 323 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 324 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 325 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 326 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 327 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 328 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 329 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 330 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 331 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 332 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 333 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 334 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 335 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 336 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 337 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 338 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 339 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 340 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 341 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 342 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 343 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 344 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 345 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 346 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 347 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 348 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 349 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 350 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 351 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 352 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 353 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 354 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 355 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 356 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 357 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 358 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 359 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 360 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 361 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 362 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 363 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 364 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 365 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 366 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 367 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 368 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 369 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 370 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 371 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 372 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 373 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 374 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 375 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 376 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 377 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 378 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 379 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 380 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 381 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 382 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 383 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 384 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 385 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 386 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 387 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 388 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 389 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 390 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 391 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 392 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 393 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 394 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 395 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 396 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 397 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 398 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 399 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 400 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 401 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 402 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 403 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 404 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 405 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 406 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 407 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 408 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 409 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 410 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 411 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 412 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 413 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 414 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 415 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 416 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 417 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 418 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 419 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 420 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 421 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 422 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 423 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 424 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 425 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 426 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 427 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 428 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 429 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 430 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 431 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 432 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 433 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 434 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 435 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 436 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 437 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 438 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 439 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 440 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 441 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 442 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 443 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 444 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 445 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 446 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 447 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 448 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 449 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 450 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 451 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 452 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 453 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 454 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 455 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 456 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 457 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 458 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 459 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 460 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 461 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 462 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 463 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 464 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 465 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 466 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 467 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 468 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 469 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 470 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 471 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 472 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 473 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 474 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 475 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 476 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 477 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 478 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 479 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 480 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 481 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 482 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 483 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 484 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 485 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 486 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 487 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 488 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 489 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 490 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 491 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 492 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 493 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 494 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 495 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 496 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 497 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 498 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 499 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 500 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 501 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 502 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 503 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 504 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 505 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 506 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 507 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 508 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 509 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 510 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 511 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 512 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 513 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 514 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 515 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 516 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 517 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 518 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 519 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 520 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 521 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 522 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 523 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 524 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 525 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 526 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 527 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 528 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 529 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 530 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 531 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 532 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 533 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 534 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 535 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 536 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 537 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 538 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 539 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 540 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 541 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 542 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 543 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 544 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 545 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 546 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 547 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 548 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 549 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 550 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 551 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 552 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 553 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 554 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 555 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 556 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 557 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 558 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 559 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 560 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 561 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 562 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 563 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 564 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 565 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 566 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 567 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 568 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 569 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 570 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 571 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 572 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 573 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 574 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 575 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 576 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 577 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 578 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 579 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 580 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 581 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 582 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 583 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 584 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 585 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 586 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 587 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 588 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 589 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 590 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 591 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 592 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 593 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 594 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 595 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 596 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 597 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 598 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 599 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 600 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 601 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 602 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 603 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 604 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 605 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 606 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 607 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 608 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 609 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 610 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 611 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 612 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 613 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 614 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 615 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 616 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 617 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 618 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 619 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 620 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 621 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 622 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 623 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 624 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 625 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 626 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 627 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 628 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 629 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 630 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 631 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 632 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 633 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 634 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 635 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 636 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 637 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 638 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 639 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 640 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 641 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 642 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 643 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 644 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 645 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 646 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
