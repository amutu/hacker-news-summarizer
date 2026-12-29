# Hacker News 热门文章摘要 (2026-12-30)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 1700盘锐舞（Rave）磁带被上传至互联网档案馆

**原文标题**: 1700 rave tapes uploaded to the Internet Archive

**原文链接**: [https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html)

无法访问该文章链接

（说明：我目前无法联网浏览网页，无法读取该 Boingboing 页面的实际内容；且该链接所标注的日期为 2026 年 12 月 27 日，也无法核实。以上仅为标题的中文翻译，摘要部分按要求回复无法访问。）

---

## 12. 540万块太阳能板

**原文标题**: 5.4M Solar Panels

**原文链接**: [https://tech.marksblogg.com/american-solar-farms-v3.html](https://tech.marksblogg.com/american-solar-farms-v3.html)

作者评析新版美国地面光伏阵列与面板数据集GM-SEUS v3：面板行数由此前的340万增至5,419,174条，并新增项目图层（20,565条）与逆变器图层，另有屋顶阵列6,688条，供机器学习排除屋顶用。数据包约1.8GB，解压后各GeoPackage中面板图层最大约2GB，采用Albers等积投影。作者使用自组装工作站（Ryzen 9 9950X、96GB DDR5、4TB NVMe），在Windows 11 Pro下的Ubuntu 24 WSL中借助GDAL 3.9.3与DuckDB（h3、json、lindel、parquet、spatial扩展）将数据转为Parquet：坐标转WGS84、附加bbox、-9999哨兵值转NULL、按希尔伯特曲线排序、ZSTD第22级压缩、行组15000。随后用SUMMARIZE统计各列唯一值与空值比例，用QGIS 4.2.3制图，并以H3四级六边形统计各地主导数据来源与方位角分布（方位角均在90–270度间，多集中在90、100、260度附近）。作者也指出部分面板行漏检或长度不完整，个别行被拆成两条记录。

---

## 13. 数域上 $\mathrm{GL}_n$ 的兰兰兹互易律与大黎曼假设

**原文标题**: Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis

**原文链接**: [https://github.com/constantterm/gln](https://github.com/constantterm/gln)

摘要：本条目为一份匿名公开的数学征答／长期挑战清单，时间跨度自 1966 年 12 月 25 日至 2026 年 12 月 25 日，相关命题集中收录于一个名为 Challenge.lean 的 Lean 文件中。其列出的待解决目标包括：数域上 $\mathrm{GL}_n$ 的兰兰兹互易律（Langlands reciprocity）、拉马努日猜想、塞尔伯格（Selberg）猜想等；$\lambda = 1/4$ 的马克形式（Maass form）的代数性问题；大黎曼假设；以及动机（motives）的黎曼假设与自守性、阿贝尔簇的 Fontaine–Mazur 猜想等。此外还附有若干富有趣味的“杂项”课题，例如把尖点形式解释为覆盖（cusp forms as covers），以及对算术变形式互易律（anabelian reciprocity）的探讨。整体定位是汇集当代数论与自守形式领域中一系列高难度公开问题，供形式化验证与后续研究参考。

---

## 14. 字符串操作是邪恶的，请选用更合适的数据结构

**原文标题**: String operations are evil, pick a better data structure instead

**原文链接**: [https://boppreh.com/strings](https://boppreh.com/strings)

摘要：作者认为字符串这种“万能通信通道”极易被滥用，带来大量安全漏洞与普通缺陷。SQL 注入、CSV 解析、shell 中 `rm "$file"`、路径穿越、XSS 等 OWASP Injection 类漏洞数以万计；而 str 拥有上百个方法、正则又极其强大，相比之下 tuple 只有 count 和 index，字符串的“易用”正诱导人们做带内信令。以文件路径为例：`+` 拼接可表示上级目录、隐藏目录等完全不同含义，Steam 曾因 `rm -rf "$STEAMROOT/"*` 变量为空而误删用户全部文件；`split("/")`、`split(".")`、`endswith(".json")` 都不可靠。文件系统还充满任意限制（`\n`、Windows 禁用名与 `:`）。Unicode 更是可读性杀手：同形字符、组合字、RTL 覆盖、不可见字符、大小写与排序规则等，可造成“看着相同实为不同”。所谓“做好转义和测试”的辩护站不住脚：有时无法转义、上下文嵌套复杂、解析者可能是人。作者主张：字符串只有编码、解码、渲染三类合理操作，其余应视为不透明字节；必须处理时尽早解析为健壮结构，设计接口时用数组、ID、标签联合、库调用替代分隔符与 shell 调用，并以 Log4Shell 为戒。

---

## 15. Postgres 是如何开发的

**原文标题**: How Postgres Gets Developed

**原文链接**: [https://www.snowflake.com/en/blog/engineering/how-postgres-actually-gets-built/](https://www.snowflake.com/en/blog/engineering/how-postgres-actually-gets-built/)

摘要：无法访问该文章链接

---

## 16. REMs pace创始人迈克尔·拉杜加的清醒梦实验

**原文标题**: REMspace founder Michael Raduga's experiments with lucid dreaming

**原文链接**: [https://missionlocal.org/2026/12/lucid-dreams-silicon-valley-san-francisco-carl-jung/](https://missionlocal.org/2026/12/lucid-dreams-silicon-valley-san-francisco-carl-jung/)

摘要：俄裔创业者迈克尔·拉杜加是AI睡眠公司REMs pace的创始人，现居红木城，家兼办公室。他梦想用“一键”装置诱导清醒梦，称其为“AI之后的下一个大风口”。公司已推出LucidMe等AI睡眠眼罩，可追踪眼动与肌电并以光、震动等信号提示，多面向失眠者（曾与NFL、NBA、MLB合作试验），用户评价不一，公司称眼罩只是“催化剂”。拉杜加称该技术还需五到十年，并曾在哈萨克斯坦自行在头骨钻孔植入自制脑内装置（术前用羊头练习，未告知他人），术后难以入睡已将装置取出。旧金山湾区素有探索潜意识的传统：梦境孵化、国际做梦研究会（1984年首届会议在旧金山）、盖尔·德拉尼、斯坦福的拉伯格与戴孟特，以及旧的金山学院。荣格研究所主席桑迪·佩珀批评此为“殖民与变现潜意识”，但认为NightWare公司让消防员、警察减少噩梦的设备或有疗效。做梦研究会前主席瓦戈纳提醒清醒梦并非全能控制，技术易带来误区。

---

## 17. Show HN：墨尔本3D实时地图，电车、火车、公交全部在线运行

**原文标题**: Show HN: Melbourne in 3D, with its real trams, trains and buses moving live

**原文链接**: [https://melb.now/](https://melb.now/)

摘要：开发者推出了一款免费的墨尔本3D实时地图网站，无需注册即可使用。地图上呈现全城每一辆正在运行的有轨电车、火车、V/Line区域列车和公交车，并沿各自线路实时移动；空中飞机会同时显示。城市模型依据实测测绘的建筑数据搭建，光照按当前真实太阳位置渲染，天气也与墨尔本此刻实况一致。用户可任选一辆车“乘坐”跟随、下降到街道步行浏览，或站在某个车站查看即将到站班次。目前已覆盖24条常规电车线路（含35路免费环城观光电车）、16条Metro火车线（阿拉姆、贝尔格雷夫、克雷吉本、克兰本、弗兰克斯顿等）、13条V/Line区域列车线（覆盖吉朗、 Bendigo、巴拉瑞特、沃南布尔等维州偏远地区），以及全部474条公交路线和320个火车站。

---

## 18. 俄勒冈州波特兰：为何“运转之城”不再运转

**原文标题**: Portland, OR: Why "the city that works" stopped working

**原文链接**: [https://mitchellgiesting.substack.com/p/why-the-city-that-works-stopped-working](https://mitchellgiesting.substack.com/p/why-the-city-that-works-stopped-working)

摘要：波特兰曾是美国城市主义典范。1970年代起，俄勒冈划定城市增长边界遏制蔓延，并中止高速公路扩建、改建MAX轻轨，确立“行人优先”。珍珠区由废弃仓库与货场改造而来，艺术家入驻、鲍威尔书店扎根、拆除高架桥、建成贾米森广场；2001年街车开通，配合限制配建停车位、强制底层商业等区划改革，十年内吸引30亿美元私人投资，密度为全市两倍，日均客流达万人（远超预估）。南滨水区则借街车延伸与空中缆车连通俄勒冈健康科学大学，激活河畔棕地。1990年代至2000年代末，人均驾车里程降17%、交通排放降14%、公交客流增90%、自行车通勤增257%。但近年疫情令市中心客流从4300万骤降至2000万，随后数月骚乱打砸致商铺被毁关闭；当局放松毒品治理、放任帐篷营地与治安失序，背离市民以高密度换取安全活力的“契约”，瓦解共享出行、活力街道、多元社区与稳定治理四大支柱。街车准点率跌至66%–75%，TriMet被迫削减线路，公交陷入客流与票款双降的恶性循环。

---

## 19. TexFont：一款能用 LaTeX 排版的字体

**原文标题**: TexFont: A font that typesets LaTeX

**原文链接**: [https://theblazehen.github.io/texfont/](https://theblazehen.github.io/texfont/)

摘要：无法访问该文章链接

---

## 20. 引力模拟

**原文标题**: Simulation of Gravitation

**原文链接**: [https://www.wedesoft.de/simulation/2026/12/13/simulation-of-gravitation/](https://www.wedesoft.de/simulation/2026/12/13/simulation-of-gravitation/)

摘要：本文介绍用计算机数值模拟天体引力的方法。作者先说明两体系统可用开普勒定律求解，而三体系统无封闭解，因此采用数值积分处理圆形受限三体问题：以地球、月球为绕质心做圆周运动的质点，第三体质量可忽略，并在随月球公转的旋转参考系中求解，此时加速度需计入地球与月球的引力、离心加速度和科里奥利加速度，并可由此理解平动点（拉格朗日点）这一旋转系中的平衡位置。文中给出地球、月球的平均距离、质量与半径等参数，用引力常数和开普勒第三定律算出约27.29天的轨道周期与旋转角速度，并验证地表重力加速度约9.8、月球约1.6 m/s²。积分采用四阶龙格–库塔法，状态以位置与速度哈希图表示，另设可见性判断（是否被天体遮挡）与坠落判断。最后用Canvas动画演示三个例子：400公里高的国际空间站轨道、模仿阿尔忒弥斯二号的自由返回轨迹，以及带初速度的L5点（Kordylewski尘埃区附近）物体的复杂运动，并鼓励读者改变初值观察轨迹变化。

---

## 21. 6英镑的雷达传感器：隔着关着的门也能检测到人

**原文标题**: A £6 radar motion sensor that detects people through a closed door

**原文链接**: [https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/](https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/)

摘要：作者评测了一款型号为TZE284的Zigbee mmWave（毫米波）存在传感器，售价约6.35英镑，在Bundle或AliExpress上常以3.5至7.5英镑成交。它体积小巧，使用两节AAA电池，背面带双面胶，提供毫米波人体感应、照度、温度和湿度四项功能。在Home Assistant的ZHA中默认无法工作，需添加自定义quirk。感应性能出色：属运动检测，轻微动作即可触发，静止后消失；灵敏度可调，调到中档时能隔着一米外的木门探测到走动的人，但也因此过于灵敏，平放桌面时能感知到楼上房间的活动，需仔细选择安装位置和朝向；“Hold Time”可调。传感器精度参差：与Awair对比，温度低约0.9℃但走势接近；湿度偏差巨大（55%对42.27%），几乎不可用；照度表现合格。电池电量读数不稳定，几天内从90%波动下降至70%多，作者怀疑是固件问题或频繁触发所致，后续将补充实际续航。其他怪异之处：包装与标签标注为LQ-Y09（一款万能遥控器）；quirk未开放温湿度偏移校准与上报间隔设置。结论：性价比不错，隔墙感应能力强于传统PIR，但湿度数据不可靠，综合评分约2.5星（平均）。

---

## 22. 下一波软件创新将来自“去掉抽象层”

**原文标题**: The next wave of software innovation will come from removing layers

**原文链接**: [https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers)

摘要：作者指出，几十年来软件业靠不断叠加抽象层（数据库驱动、ORM、Web 框架、语言运行时、操作系统、指令集、硬件等）来应对复杂度，代价是隐藏信息、性能损耗与只能取“最低公分母”的接口。以 Spring Boot 查询订单为例，代码虽短，但要真正理解执行过程需掌握 Spring Data 方法名解析、Hibernate 到 SQL 的转换、Spring MVC 路由与序列化，甚至 JVM、系统调用与数据库查询优化器。过去由顶尖工程师手写底层实现虽可行但成本极高，而 AI 智能体大幅降低了跳过或自建定制抽象的成本：工程师已用少量代码替代大型第三方库（如 Redis 示例），GitHub 将 Copilot 运行时从 Node 迁到 Rust，Discord 的 Project Phoenix 类似，Bazel 计划从 Java 转向 Rust，亚马逊工程师甚至直接用汇编编写并形式化证明密码学原语，从而实现难以达成的优化。作者预测 2027 年将有更多成熟项目重新审视历史包袱，算力成本上升会加速这一趋势；但越往栈底，通用抽象收益越递减，全面下探到汇编或自建操作系统并不现实，真正受益者将不断突破不可能的边界。

---

## 23. Show HN：每日狐狸漫画配单词折叠解谜游戏

**原文标题**: Show HN: A word folding puzzle featuring a daily fox cartoon

**原文链接**: [https://foxmot.com/](https://foxmot.com/)

摘要：这是一款名为“Foxmot”的原创单词折叠解谜游戏，每天更新一期，并配有一只当日风格的狐狸漫画。玩法是把一个较长的单词按规则逐步“折叠”去掉多余部分，直到只剩下狐狸对应的那个词为止。界面提供“展示第一次折叠”“撤销”“弹回”“分享”等辅助与操作按钮，玩家还可挑战找出狐狸所指的那个词，游戏会记录个人成绩统计。每局结束可评价难度为“简单／刚好／困难”，并可选择“再来一局”或重玩本关。此外，游戏支持每日邮件推送，玩家可订阅“明天继续”或选择“不用了”，也可回玩往期的 Foxmot 题目。开发者表示在非工作时间会以狐狸形象在 Instagram 上发布内容，页面同时提供隐私说明链接。该作以轻量、每日更新的文字谜题为核心，适合喜欢单词游戏与漫画的用户每日轻松一玩。

---

## 24. Troomi Wireless：对儿童手机标榜“军用级安全”，实际安全形同零

**原文标题**: Troomi: "Military-grade security" for kids, zero-grade security in practice

**原文链接**: [https://pentester.ca/blog/troomi](https://pentester.ca/blog/troomi)

美国犹他州公司 Troomi Wireless 向 5–17 岁儿童出售预装自家 KidSmart OS 的三星手机，已融资 1100 万美元，营销主打“军用级／国防级安全”，自称符合 COPPA。渗透测试者 Kae 于 2025 年 12 月发现其家长门户 API（parent.troomi.com）存在系统性 BOLA（对象级授权失效）：接口只校验登录令牌，不校验资源归属，设备与用户 ID 还是连续整数。任意登录用户即可读取任何孩子的通话记录、联系人、位置、应用使用与屏幕时间，修改设备设置、批准陌生联系人请求、远程重启他人手机（响应还泄露姓名、年龄、IMEI、ICCID 与 Firebase 推送令牌）。PUT /api/v1/user 可任意改字段，填入 roleId 即越权成管理员，Super User 面板暴露全部客户数据；同一接口传空 data 会返回任意用户完整档案（含支付信息与认证令牌），可直接接管账户；最严重的是 PUT /api/v1/registeredApplication 可篡改系统应用的 APK 下载地址，理论上向全网设备推送恶意软件。作者当月披露后，公司一度承诺补偿与长期审计合作，随后四个月毫无回应，仅在 2026 年 12 月群发“Troomi Wrapped”年度回顾邮件，宣称“家庭数据私密且安全”。作者表示漏洞后来已悄然修复却无人告知，并批评公司无漏洞赏金、无 security.txt／VDP，也未通知受影响用户。

---

## 25. MD5+SHA-1 与 MD5+SHA-0 的首个碰撞

**原文标题**: The First Collisions for MD5 + SHA-1 and MD5 + SHA-0

**原文链接**: [https://github.com/kpdyer/dualcoll](https://github.com/kpdyer/dualcoll)

摘要：本仓库公布首批同时碰撞的消息对：扩展 SHAttered 等已有 SHA-1 碰撞 PDF，使其同时满足 MD5 碰撞（16 核不足 20 秒，PDF 仍有效），这也是 MD5 的首次同后缀碰撞；另从零生成有效的 MD5+SHA-0 碰撞 PDF（16 核约 101.56 秒，各 191 KB）；并以 10 级链造出 1024 个共享同一 MD5 与 SHA-0 摘要的 34 KB 文件（600.75 秒）。此前 MD5（2004）与 SHA-1（2017）各自碰撞已实现，但 TLS 1.0/1.1 的双哈希组合从未被实际攻破。方法：以等长且 64 字节对齐的 SHA 碰撞为前缀，其后只追加相同字节以保持 SHA 状态一致；针对 MD5 剩余的 128 位状态差，用 SAT 求解器（Kissat）令两路仅在每个 32 位字最高位不同，再借消息隧道调节自由位，配合预计算可达差分表，经约 50 个共享近碰撞块逐级抵消，共需 2^31.5~2^33.2 次 MD5 运算。相较 Joux 等需 60 余次全新 SHA-1 碰撞的联合攻击（约 2^67，未实现），本方法仅需一个可复用碰撞，已具实用性。

---

## 26. Show HN：Windows 3.1 移植到 WebAssembly，无需模拟器或虚拟机

**原文标题**: Show HN: Windows 3.1 ported to WebAssembly, no emulator or VM

**原文链接**: [https://john-leitch.github.io/win31.html](https://john-leitch.github.io/win31.html)

无法访问该文章链接

---

## 27. 为什么在 Windows 目录中最多只能存在 2,322,868 个名称相似的文件

**原文标题**: Why you can't have more than 2,322,868 similarly‐named files in a Windows dir

**原文链接**: [https://dreamstation.systems/personal/win83names.html](https://dreamstation.systems/personal/win83names.html)

摘要：早期 FAT 文件系统限制文件名为 8.3 格式，这一限制延续到 DOS、Win16 乃至今天的 Windows。即便在 NTFS 上（Windows 8 起默认仅系统盘和真正的 VFAT 磁盘），Windows 仍会为每个文件自动生成 8.3 短文件名别名，如 Long Long Filename.TXT 对应 LONGLO~1.TXT，依次递增。当简单编号用尽后，Windows 改用基于长文件名生成的 16 位非标准哈希，形成 LOABCD~1.TXT 这类名称；同一哈希最多可产生 9 个名字（LOABCD~9 为止）。若全部占满，系统会扰动哈希算法重试，直到找到空闲名称——服务器上若在同一目录堆放大量类似 log-2026xxxx.txt 的文件，文件创建速度会因此急剧下降，这是常见的性能陷阱。当所有哈希的 9 个名字都用完后，Windows 会逐位削减哈希位数：先变成 LOABC~10 至 LOABC~99，再是 LOAB~100～999、LOA~1000～9999，随后是 LO~10000～99999，最后只剩一个字母的 L~100000～999999。此后在 PowerShell 中再创建同名文件会直接报错“文件系统限制”，作者认为改用 8 位随机字母数字本可容纳上万亿个名称。

---

## 28. NTP 池：服务器过剩与不足的国家

**原文标题**: NTP Pool: Overserved and underserved countries

**原文链接**: [https://news.ntppool.org/2026/12/country-capacity/](https://news.ntppool.org/2026/12/country-capacity/)

摘要：统计显示，全球80个国家各自贡献了池内至少0.1%的IPv4 DNS查询，其中55国的服务器容量低于其应得份额，30国不足十分之一（“容量”即各服务器设置的净速度，是用于均衡负载的相对值，并非带宽或查询上限）。IPv4方面，德国最“过度服务”：容量占16.1%却仅承接4.0%查询（差距+12.0）；美国最“服务不足”：26.6%查询仅对应18.5%容量（−8.1），巴西、中国、印度、印尼、日本等亦偏低。按相对比例看，瑞士（570%）、丹麦（507%）、芬兰、荷兰、德国容量远超其查询占比，而埃及、多米尼加、秘鲁、缅甸等容量为0。IPv6趋势相似：德国+12.3最多，美国−9.8最缺，南非相对最过剩（482%），委内瑞拉、沙特、埃及等为0。数据基于12月25至28日的查询及12月28日的净速度。目前各国分区仅能使用本国服务器，未来将可调用容量富余国家的服务器；文章呼吁用户若有余力可提高服务器净速度，或在服务不足的国家新增服务器。

---

## 29. 用默克尔树作为最后一道防线（以及一场挑战）

**原文标题**: Using Merkle trees as a final line of defense and a challenge

**原文链接**: [https://blog.magnolia-ca.eu/signer/](https://blog.magnolia-ca.eu/signer/)

摘要：Magnolia 的默克尔树证书（MTC）把透明性嵌入签发流程，比证书透明度更高效稳健。MTC 的 CA 只签默克尔树与子树，不签证书：不在已签名日志中的证书即不存在。只要日志保持只增且一致，对 CA 的攻击就能被公开日志检出；网站所有者可监控发现误签，浏览器可冻结日志或吊销区间，而不必直接不信任密钥，减少连带损害。相比"正确执行 ACME 与域名验证"，"只签一致的树"更易强制。为此他们在 CA 与 HSM 间加入"签名机"，只暴露签名一致默克尔树的有状态 API，新树头先持久化再请求签名，CRL 签名与树头域分离以防混淆。网络层用 AF_PACKET 对接 gVisor 用户态 Go 网络栈，关闭卸载与 IPv6、启用 IOMMU、独立网络命名空间并直接丢包，代码不足 150 行，服务不足 600 行；并对 SQLite 状态持久化做了丢失写、掉电、崩溃等故障注入测试。他们放出 QEMU 虚拟机供公众审计，并发起"签名机挑战"：仅通过网络让同一密钥为同一日志签出两棵不一致的树，首个有效报告获 1000 欧元（或转为 2000 欧元慈善捐赠），另有若干次级目标可获奖励。12 月 29 日发布 v2，修复了 ZFS 版掉电丢写的缺陷。

---

## 30. NTP 资源池：服务器服务过度与服务不足的国家

**原文标题**: NTP Pool: Overserved and underserved countries

**原文链接**: [https://news.ntppool.org/2026/12/country-capacity/](https://news.ntppool.org/2026/12/country-capacity/)

摘要：NTP 池统计显示，约 80 个国家各贡献了池中至少 0.1% 的 IPv4 DNS 查询，其中 55 个国家的服务器容量低于其应得份额，30 个不足其十分之一。此处“容量”指各服务器设定的“净速度”，仅用于相对负载均衡，并非带宽或查询上限。IPv4 中服务最过度的国家是德国（+12.0 个百分点，查询占 4.0%、容量占 16.1%），其后为英国、荷兰、俄罗斯、瑞士；最不足的是美国（−8.1，查询 26.6%、容量 18.5%），其次为巴西、中国、印度、印尼。按“容量相对查询份额”看，瑞士达 570%、丹麦 507%、芬兰 470%；埃及、多米尼加、秘鲁等国为 0%。IPv6 情况类似：德国 +12.3、美国 −9.8，南非相对最多（482%），委内瑞拉、沙特等为 0%。数据取自 12 月 25–28 日的查询与 28 日的净速度。目前各国分区仅含本国服务器，未来将可调用容量富余国家的服务器；管理员可提高服务器净速度，或在欠服务国家新增服务器。

---

