# Hacker News 热门文章摘要 (2026-12-14)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. M4 Mac 支持 Linux 与 Vulkan 1.4，M5 适配在即，Gravity Linux 发布

**原文标题**: Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release

**原文链接**: [https://gravitylinux.org/blog/m4-release/](https://gravitylinux.org/blog/m4-release/)

Gravity Linux 发布 Alpha 版，支持所有 M4 系列 Mac 与 MacBook Neo，可选 KDE、GNOME、Sway，并配有全新用 Swift 重写的 GUI/TUI 安装器，错误处理大幅改进。GPU 驱动新增 Vulkan 1.4 与 D3D12 支持，借助 Wine、DXVK/vkd3d-proton、FEX、P3S 等转译方案可运行 3A 游戏（M4 Mac mini 上 1080p《艾尔登法环》约 40-45 帧），重写后的 GPU 内核驱动性能提升一倍以上。音频栈 beatdropd 由逆向 macOS 音频实现。已知限制包括指纹识别、Neo 的 6GHz Wi-Fi 与摄像头噪点、部分雷电 4 功能、HDR 不稳定、功耗偏高；未经核心团队测试的机型需在安装器中开启开发者模式。M5 逆向已全部完成（含光追与网格着色），待 macOS 27.3 发布即可推出 13 英寸 M5 Air 镜像，但因缺少 M5 Pro/Max 硬件而暂缓。团队称约 1 万美元赞助即可覆盖 M4、M5、M6 支持，M6 逆向预计约一周。项目后续将着力代码上游化，并招募新贡献者。

---

## 2. AI每15天写出的文本量就相当于整个公开互联网

**原文标题**: AI is writing the equivalent of the public internet every 15 days

**原文链接**: [https://www.sid.ai/research/llm-output-vs-human-text](https://www.sid.ai/research/llm-output-vs-human-text)

SID研究（2026年11月）估算，2026年LLM生成的输出token将达到人类全部数字文本存量（约8.7Q，其中公开网页0.6Q、私有文本8.1Q）的1.7倍，相当于每15天产出"一个公开互联网"体量的文本；若增速延续，2028年将缩短至1—2天。作者用三种方法交叉验证2026年全球token总量：由Anthropic约550亿美元营收及其61%份额推算全球token支出约900亿美元，按每百万token 0.40美元均价得约226Q；对十大提供商披露数据年化为206Q下限；第三方估算（高盛134Q、TokensPerDay约222Q）大体吻合。输出占比约6.5%，即约15Q。中国是最大且最不透明的部分，官方数据称日处理量由2025年1万亿激增至2026年6月的500万亿，约占全球三分之二；即便按十倍效率折损也仅需约70万块GPU（不足中国装机量25%），故判断可行但难核实。据此，LLM输出在2月初即超过整个公开互联网、夏末超过全部私有文本；同期公开网页增速降至十年最低，显示AI输出或在抵消人类文本增长。

---

## 3. AI 智能体借助 303 款显示器密钥破解 HDMI 的 HDCP 2.x 加密

**原文标题**: AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors

**原文链接**: [https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)

摘要：Vector 35 研究员李旭升（Xusheng Li）利用 AI 智能体分析 814 个公开显示器固件文件，覆盖三星、LG、华硕、技嘉等品牌共 303 款型号，提取出 12 个 HDCP 2.x 私钥，并在 627 个固件中发现共享的 16 字节 LC128 全局密钥。此前，该智能体用约 5.5 小时利用已知漏洞获取 root 权限，逐字节爆破出该密钥；随后又耗时逾 24 小时在 AMD/Xilinx ZCU104 FPGA 开发板上从零编写出 HDCP 2.x 接收端。12 个密钥全部通过认证，可解密受保护的 HDMI 视频，包括 Chrome 中的 Blender《Sintel》以及 Safari 上的 4K Netflix。实测确认三星 U32J590 与 Pixio PX278 Wave 零售机确在使用泄露密钥，Pixio 已确认问题并下架固件。作者已向厂商及 HDCP 授权方 DCP 报告，但未公开原始密钥。DCP 可对泄密授权商处以最高 100 万美元罚款并可将接收端 ID 列入黑名单，但其 HDCP 2.x 撤销清单目前为零条目——因撤销共享密钥可能使多达 303 款显示器的合法用户无法播放 4K 内容。

---

## 4. 一加平板 2 Pro 原生运行 macOS

**原文标题**: Native macOS on OnePlus Pad 2 Pro

**原文链接**: [https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md)

摘要：该项目让一加平板 2 Pro（OPD2413，256/512 GB、12/16 GB 内存）直接运行 macOS，无虚拟化层，XNU 内核驱动硬件，骁龙 8 Elite 八核全开，性能介于苹果 M2 与 M3 之间，Adreno 830 提供硬件图形加速。目前支持 macOS 27.3 开发者测试版，具备原生多点触控、压感倾斜手写笔、磁吸键盘与原生触控板手势、120 Hz 3.4K 显示、六扬声器音频、5 GHz Wi-Fi、蓝牙、硬件编解码（H.264/HEVC/VP9/AV1）等；睡眠唤醒、摄像头、USB-C 外接设备部分支持，外接显示器、在线更新、FileVault、x86 应用尚不支持。可与安卓、Ubuntu 三系统共存，通过 UniXNU 启动菜单切换。项目完全开源（BSD-2-Clause-Patent、APSL-2.0 等），因含苹果文件与 GPL/APSL 代码不可分发成品，需在 x86_64 Linux 主机上用 Docker 自行构建，经 fastboot 刷入，会清空全部数据。安装即表示接受无保修、变砖、失保等风险，与苹果、一加无关。

---

## 5. SØPHIA 安卓应用可通过 Wi-Fi 和蓝牙侦测便衣警车

**原文标题**: The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth

**原文链接**: [https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth](https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth)

摘要：新款安卓应用 SØPHIA 自称“无线感知工具”，利用手机已有的 Wi-Fi 与蓝牙无线电实时扫描周边信号，识别并归类设备与基础设施，可将特定标识加入监视列表、设定提醒与静音过滤，并导出 CSV/JSON 或生成 AI 简报。文章指出，现代警车装载执法记录仪、行车记录仪、车载路由器、笔记本、车队遥测等设备，常持续通过蓝牙和 Wi-Fi 广播，因此无标警车虽难辨外观，却难以隐藏其“移动 IT 机房”式的信号。开发者强调，信号或厂商匹配仅是线索而非证据，应用不读取私人信息也不定位。该应用一次性售价 39 美元，需 Android 8 及以上系统，iOS 不支持。同类产品还有开源免费的 RF Sentinel（可侦测执法记录仪、Flock 车牌相机、AirTag、无人机）及 Cop Spotter、Go Flock Yourself 等。警方也在测试 SignalTrace 以追踪车辆内的电子设备。法律上，雷达探测器仅在弗吉尼亚州和华盛顿特区及商用车辆中被禁，主要风险是驾车使用手机，建议先查阅各州法规。

---

## 6. 谷歌Fi新增Verizon作为第二张5G网络

**原文标题**: Google Fi adds Verizon as a second 5G network

**原文链接**: [https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/)

摘要：谷歌 Fi Wireless 推出“超级网络”，在所有 Google Fi 套餐（适用于符合条件的 Pixel 手机）中同时接入两张美国顶级 5G 网络。该功能自即日起在 Pixel 9 及更新机型上推出，可实时自动切换网络：当主连接变弱或中断时，会立即转至第二张网络的数据连接，减少公路、乡村等地的信号盲区。此外，Wi-Fi Auto Connect+ 现已覆盖全美数百万场所，可自动连接机场、商场等拥挤室内的高质量 Wi-Fi，无需手动登录，并自动加密以保护隐私；除 Pixel 外，还将逐步支持部分三星和摩托罗拉机型。网络切换与 Wi-Fi 自动连接在国际漫游时同样可用，并包含在 Unlimited Premium 与 Flexible 套餐中，不额外收费。Fi 应用内新增由谷歌 AI 驱动的支持助手 Ask Fi，可即时处理账户问题与故障排查。促销方面：新用户在 2026 年 11 月 18 日前购买 Pixel 11 Pro 可立减 500 美元，并在 24 个月内返还 599 美元，搭配 Unlimited Premium 还享两年每月 10 美元服务费抵扣；已有 Pixel 但未使用 Fi 的用户，可在 2026 年 12 月 1 日前享部分不限量套餐五折 12 个月。

---

## 7. 《谈谈龙虾》（2004年）

**原文标题**: Consider the Lobster (2004) [pdf]

**原文链接**: [https://www.columbia.edu/~col8/lobsterarticle.pdf](https://www.columbia.edu/~col8/lobsterarticle.pdf)

摘要：所给内容实为一份 PDF 文件的原始字节流，而非可阅读文本。可见信息仅限于文件结构：版本号 %PDF-1.5，包含交叉引用表（xref）、trailer、startxref 等标记，以及多个对象（如 52–58 号对象）、图像流（/ProcSet[/PDF/ImageC]）和含 JFIF 头的 JPEG 图片数据，正文内容均被压缩编码，未呈现可辨识的文字。因此无法据此概括文章的实际论点与细节。若需了解戴维·福斯特·华莱士这篇同名随笔的内容（作者赴缅因州龙虾烹饪节考察，围绕活龙虾是否会被感知疼痛、煮活龙虾是否道德等问题展开伦理讨论），请提供可正常解析的文本版本。

---

## 8. Bild AI（YC W25）招聘创始产品工程师

**原文标题**: Bild AI (YC W25) Is a Founding Product Engineer

**原文链接**: [https://jobs.ashbyhq.com/bild-ai/f147abf8-7548-46e4-bf0f-5873fdf16036](https://jobs.ashbyhq.com/bild-ai/f147abf8-7548-46e4-bf0f-5873fdf16036)

摘要：该页面为创业公司 Bild AI 的招聘信息页面。Bild AI 是 Y Combinator 2025 年冬季批（W25）入选的创业团队，目前正在招募“Founding Product Engineer（创始产品工程师）”这一早期核心岗位，属于公司创立阶段加入技术团队的角色。页面正文实际内容未能呈现：文中仅显示“Founding Product Engineer @ Bild AI”这一岗位标题，其余部分因页面依赖 JavaScript 动态加载而无法读取，只留下“You need to enable JavaScript to run this app.（你需要启用 JavaScript 才能运行本应用。）”的提示。因此关于该岗位的具体职责、任职要求、技术栈、工作地点与薪资等关键细节均缺失，如需了解完整信息，需在支持 JavaScript 的浏览器中打开原页面或直接访问 Bild AI 的官方网站查看。

---

## 9. 新服务器的初始配置步骤

**原文标题**: First steps on a new server

**原文链接**: [https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/)

摘要：作者总结了在多台服务器实践中打磨出的新机器上手流程。硬件不限（VPS、树莓派或独立服务器），推荐稳定性与长期支持更好的 Debian，只划分一个较大的根分区并配较大 swap；在域名服务商处添加 A 与 AAAA 记录指向服务器 IP，并用 dig 验证。首次以 root 登录，改密码并 apt full-upgrade 更新，再创建带 sudo 权限的普通用户，之后统一用该账号登录。尽早配置 dotfiles（把家目录设为 Git 仓库），切换到 zsh 并安装 starship。用 ssh-copy-id 部署公钥（需要时同时装入 /root/.ssh），确认免密登录后禁用密码认证。随后设置时区、en_US.UTF-8 语言环境、主机名并核对 /etc/hosts；用 ufw 默认拒绝入站，但务必先放行 22 端口再启用，避免被锁在机外。安装 unattended-upgrades 实现自动安全更新，用 fail2ban 拦截暴力破解。最后安装 nginx，放行 80/443，通过 certbot 获取 Let's Encrypt 证书并自动续期，完成基线后即可开始搭建自己的服务。

---

## 10. 我靠对着一台旧 Echo Dot 说话，把家乡做成了 144 平方公里的开放世界

**原文标题**: I turned my hometown into a 144 km² open world by talking to an old Echo Dot

**原文链接**: [https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/)

摘要：波兰库多瓦-兹德鲁伊小镇的一位作者，为了展示家乡美景，用约 100 美元的 Codex Pro 订阅，在三轮多业余时间中让 AI 帮他做出覆盖 144 平方公里的可玩 3D 城镇地图，与 Meta 逾 800 亿美元的元宇宙投入形成鲜明对比。项目起因是女儿想在游戏里走到外婆家，后来加入骑行、开车换电台等玩法，最终地图从波兰spa公园延伸到捷克境内的滑翔机机场。他改造十年前的 Echo Dot，用自定义 Alexa 技能经 Cloudflare Tunnel 连接 Mac Studio，由 OpenClaw 调度 Codex（GPT-6.2 Sol/Astra），VoxCPM2 本地生成语音，实现"Alexa，打开 Jarvis"的全语音开发。地图基于 OpenStreetMap 与波兰县级激光雷达数据，用 Python 整合、Blender 导出、Three.js 加载；模型甚至从公共采购门户找到新健身步道的图纸。作者称第一周约 1000 人游玩，带动当地媒体报道、网球邀约等意外收获。11 月 19 日至 12 月 3 日的 370 个线程共处理 75.4 亿 token，按标准 API 价估算约 2791 美元。他呼吁想象力才是瓶颈，认为市政规划、博物馆与餐厅导览都可借用这种方式。

---

## 11. 为独自应诉者提供民事法庭指引

**原文标题**: A guide through civil court for people who show up alone

**原文链接**: [https://free.law/justice-initiatives/litigant-portal/](https://free.law/justice-initiatives/litigant-portal/)

摘要：Free Law Project 推出的“诉讼当事人门户”（Litigant Portal）是一项试点项目，并为 2025 年 AWS 想象 grants 获奖者，旨在帮助没有律师的当事人理解民事案件、准备法院所需材料并掌握后续步骤。数据显示，州法院 75% 以上的民事案件至少一方无律师，他们面对驱逐、债务催收、工资扣押等问题，常因错过期限或填错表格而败诉；许多用户仅通过手机上网，因此产品采用移动优先、WCAG 2.2 AA 无障碍标准与简明语言。门户按当事人实际路径分三阶段：评估（案件类型、法律、权利与救济）、准备（正确表格、引导式访谈、PDF 或 AI 辅助，信息可沿用）、行动（期限提醒、提交方式、法庭时间、何时寻求法律援助）。用户可自主浏览，也可用 AI 助手描述处境，两条路径共用法院提供的内容，关闭 AI 亦可完成流程。首批案件类型为驱逐、民事交通和成年人改名。各门户以合作法院名义发布，内容由该法院专家提供与审核，平台以 AGPL-3.0 开源。目前与北达科他州法院系统、亚利桑那州最高法院、俄亥俄州富兰克林县市政法院、弗吉尼亚州朴次茅斯地区法院四家试点合作，计划 2026 年末至 2027 年初上线。

---

## 12. Rust 需要去中心化

**原文标题**: Rust Needs to Decentralize

**原文链接**: [https://jyn.dev/rust-needs-to-decentralize/](https://jyn.dev/rust-needs-to-decentralize/)

摘要：作者认为 Rust 项目如今类似 2000 年的 GCC：作为事实标准高度集权，且文化上抗拒去中心化。自 2019 年起，工具链最大的改进反而是 rust-analyzer 这类绕开 rustc_driver 的独立前端；async-fn-in-trait、GATs 等主要语言特性推进缓慢，Never 类型与分配器历经十一年才稳定，build-std、稳定 ABI、特化、反射、Polonius、异步 drop 等仍遥遥无期，作者质疑这有违“稳定而不停滞”。数据显示 Rust 的 RFC 决策速度远慢于其他语言，2023 年近半数语言团队 RFC 等待超过三年，多份治理问题清单未获回应。同时 LLM 大幅降低了重写编译器的门槛，已出现多个原型，用户因长期未被满足的需求而转向自建分叉。作者主张与其追求提速，不如鼓励“软分叉”：推进库化（librarification），提供 rustc_private 稳定层、自定义 driver、MIR 变换、可注入元数据、librarified 名字解析与宏展开等；借助 Trustfall 实现可扩展 lint；并制定可执行规范以界定语言兼容性，从而留住资金与设计优势。

---

## 13. 开放权重模型的确定性 BitTorrent 信息哈希（Infohash）

**原文标题**: Deterministic BitTorrent Infohashes for Open-Weight Models

**原文链接**: [https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)

摘要：本文提出一套“规范打包标准（v1）”，让不同工具对同一模型目录生成完全相同、因而信息哈希一致的种子，避免因实现差异导致同一种子分裂成两个 swarm。核心约定：一律使用 v1+v2 混合多文件布局（meta version 2，即使只有一个文件）；info 仅含六个键，按字节序排序，分别以 SHA-1（btih）和 SHA-256（btmh）哈希；根名为文件夹或仓库名；文件按 UTF-8 逐组件字节序排序；分片大小仅由总字节数决定，范围 256 KiB 至 256 MiB；两个以上文件时按 BEP 47 补零使每个文件对齐分片边界；每个非空文件以 16 KiB 块构建 BEP 52 默克尔根。文件筛选依提交流程而异，符号链接按普通文件处理。填充路径存在“索引式”与“裸式”两种约定，须与原始种子一致才能复现哈希。文中还给出两个真实测试向量、分片大小对照表及可离线校验的黄金示例代码。

---

## 14. 校验和胜出：2026年末的 Btrfs、bcachefs、OpenZFS、XFS、NTFS 与 ReFS 横评

**原文标题**: Checksums Won: Btrfs, Bcachefs, OpenZFS, XFS, NTFS and ReFS in Late 2026

**原文链接**: [https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/](https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/)

2026年文件系统之争从速度转向数据完整性。modern-fs-benchmark在NVMe、SAS硬盘与SSD+HDD混合平台实测冗余布局、快照老化、压缩、fsync延迟、重建与注入静默损坏。核心结论是“校验和胜出”：ZFS、bcachefs、Btrfs在硬盘阵列上均3/3恢复受损文件，而XFS与ext4在普通md/LVM RAID上三次全部返回损坏数据且退出码为0；dm-integrity可修复但顺序写最高降97%。综合分ZFS领先（NVMe 122、HDD 139–159），fsync p99仅2.7毫秒，配SSD特殊vdev日志后HDD池达0.74毫秒；默认128K记录则拖慢小覆写与快照老化。Btrfs快照与reflink最快，但NVMe顺序写最慢、HDD延迟高、RAID5/6仍不稳定。bcachefs功能最全、重建最快、加密开销小，但只能以DKMS模块交付。此外XFS新增自愈守护进程，Linux获新NTFS驱动，Windows Server预览可从ReFS启动。

---

## 15. 古DNA显示：现代犬种直到中世纪才现身影

**原文标题**: Ancient DNA shows no sign of modern dog breeds until the Middle Ages

**原文链接**: [https://arstechnica.com/science/2026/12/europes-dog-breeds-can-be-traced-back-to-the-middle-ages/](https://arstechnica.com/science/2026/12/europes-dog-breeds-can-be-traced-back-to-the-middle-ages/)

摘要：巴塞罗那农业基因组研究中心的Botigué团队在《自然》发文：他们从西班牙、德国、匈牙利51只年代跨越5800年至127年的犬只岩骨（内耳岩骨保存DNA最佳）中提取基因组，并与300多个现代犬种比对；此前欧洲64个古代犬基因组中仅7个晚于4000年。结果显示，约4000年前青铜时代东西欧亚两大谱系混合后，欧洲犬趋于单一且缺乏地理分化；罗马时代（文献载约80种犬型）与中世纪早期（550—1200年）的犬仍处“系统树”基部，与任何现代犬种无特殊遗传关联，或因罗马帝国崩溃、贸易中断及地方性血统消失。1200年后抽样的10只中6只开始接近特定犬种：12—13世纪巴塞罗那两犬分别近西班牙视觉猎犬galgo与西班牙猎犬/指示犬；1534年德国城堡高瘦犬近苏格兰猎鹿犬类；约1600年Soest带项圈看门犬近英牛头犬。1522—1657年德国修女院一只小狗已携带短腿突变，遗传上近似腊肠犬，远早于该犬种18世纪形成。作者认为此类研究有助于区分犬种真实史与传说，如棍犬并非罗马战犬的特殊后裔。

---

## 16. 正在消失的“白色圣诞”

**原文标题**: Disappearing White Christmas

**原文链接**: [https://www.adriankrebs.ch/blog/white-christmas/](https://www.adriankrebs.ch/blog/white-christmas/)

摘要：文章统计了1951年以来美国28个都会区、德国/奥地利/瑞士22个大城市、波兰与捷克14个城市出现“白色圣诞”的比例。按NOAA定义，圣诞早晨地面积雪达1英寸（欧洲为3厘米）即算，不必当天降雪。数据显示占比长期剧烈波动，但近几十年明显下滑：欧洲2000年后多在0—20%区间；2010年德国有记录以来最冷的十二月使22城中18城积雪，成为最后一次全国性白色圣诞，次年仅剩1城；因2010年移出五年均值，2015年均值线骤降。1996—2025年估计值为莫斯科88%、蒙特利尔74%、明尼阿波利斯71%、盐湖城66%较高，巴黎、罗马、马德里、达拉斯仅1%。文章认为这与冬季转暖有关，并提到狄更斯《圣诞颂歌》的雪地描写塑造了人们对圣诞的想象。地图基于ERA5再分析数据，并用5861个站点校正海拔与地形；英美、瑞典等国因长期积雪数据缺口未纳入。

---

## 17. 新型工程织物在极端高温下可使皮肤降温达12℃

**原文标题**: Engineered fabric cools skin by up to 12°C in extreme heat

**原文链接**: [https://www.kaust.edu.sa/en/news/engineered-fabric-cools-skin-by-up-to-12-degrees-celsius-in-extreme-heat](https://www.kaust.edu.sa/en/news/engineered-fabric-cools-skin-by-up-to-12-degrees-celsius-in-extreme-heat)

摘要：沙特阿卜杜拉国王科技大学（KAUST）团队研发出一种名为“Anti-B”的功能性纺织材料，相关成果发表于《微系统与纳米工程》。该材料将抗菌功能直接嵌入全聚合物光子纤维中，无需耗电即可降温：以虾蟹外壳-derived的壳聚糖与聚甲醛（聚氧化亚甲基）通过氢键结合，兼具反射阳光、散热与水 repellency。采用可规模化的卷对卷静电纺丝制成米级幅面片材，并在KAUST户外实测：高温高湿下，模拟皮肤温度比棉低最多12.3℃，比常规防护面料低6.2℃；阴天与模拟出汗条件下仍保持降温效果。志愿者穿着带Anti-B贴片的T恤试验显示，其下方皮肤温度比另一侧商用降温面料低5.1℃。材料透气透湿，耐老化：屋顶曝晒60天反射率无明显下降，强化紫外测试相当于一年沙特日照。实验室中，对大肠杆菌、金黄色葡萄球菌等四种菌株的抑菌量比棉高最多7.6倍，热水浸泡12小时后仍保持抗菌性。研究获KACST、华南理工大学、芝加哥大学合作。未来将优化针织/ woven结构与透湿性，应用前景包括医用防护服、伤口敷料、食品包装、车罩、温室、建筑外表面与帐篷等。

---

## 18. Azure 全球服务中断

**原文标题**: Global Azure Outage

**原文链接**: [https://azure.status.microsoft/en-us/status](https://azure.status.microsoft/en-us/status)

微软通报，2026年12月13日约17:30 UTC 起，Azure Storage 在多个区域出现故障，部分存储资源不可用，依赖该存储的服务也受波及。调查发现是管理底层服务器的主机代理（RDAgent）出现内存损坏、异常退出或无法启动，致服务器进入不健康状态；无网络安全事件迹象，疑与近期软件或配置变更有关。微软已暂停部署以遏制影响，并验证了清除代理内部状态、重启代理并重置服务器健康标记的恢复方案，无需整机重启，正以手动与脚本方式推广并扩展自动化恢复。Azure SQL Database 等依赖服务已现初步恢复，但进度不均，完全恢复预计至少三小时。客户可在确认配对区域健康后主动发起 GRS/RA-GRS 故障转移（复制为异步，非计划转移可能丢数据），或使用 ZRS 的可用区冗余，但 ZRS 不支持客户指定可用区转移。受影响服务包括备份、容器镜像仓库、Cosmos DB、Key Vault、虚拟机、Web 应用等。信息更新于13日22:37 UTC。

---

## 19. 一门无人问津的语言

**原文标题**: A Language for Nobody

**原文链接**: [https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/)

作者认为，他年初预言的“智能体专用语言”仅十个月便大量涌现，如今已进入智能体为智能体造语言的阶段。Anthropic 在不懂 Rust 的情况下用它重写 Python API 服务；Rust 的类型系统与借用检查带来更多校验，但编译慢、占磁盘，在高并发智能体流程中成为痛点，于是出现 Relax、rustd、blaze 等“垃圾分叉”以及 Astral 的 Ohm 实验（编译快两倍、省一半磁盘）。Anomaly 的 Blood 语言称十二小时写成、已有三万余次提交，带效果类型、无 unsafe，用于替换 fd、du、jq、awk；因有 ripgrep 等参照实现和测试，智能体可持续“爬山”优化编译与 token 效率。作者指出 Astra 6.3 生成的代码人类看着难受却最契合智能体，并非训练缺陷。他更担忧语言共同体的消亡：Zig 禁止 LLM 贡献，Bun 转投 Rust，Rust 态度居中；未来企业或自造语言，或押注他人的“垃圾语言”，沦为“一个人的社区”，人类的联结可能转向 AI 软件工程圈子。

---

## 20. 在一块微型开源芯片上实现 FSK 无线电

**原文标题**: An FSK radio on a tiny open-source chip

**原文链接**: [https://zerotoasiccourse.com/fsk-radio/](https://zerotoasiccourse.com/fsk-radio/)

摘要：文章以“在一块微型开源芯片上实现 FSK 无线电”为主题，介绍开发者在资源极其受限的小尺寸开源芯片上构建频移键控（FSK）无线收发方案的尝试，思路通常包括利用芯片内部的射频/定时器外设完成调制与解调、精简固件与协议栈，以及配套的天线与匹配电路设计，从而以极低成本和低功耗实现短距离无线数据传输。需要说明的是，当前页面正文尚未加载出实际内容，仅显示“正在加载仿真数据……”，因此文中涉及的仿真波形、误码率、通信距离与功耗等具体测试结果和参数暂时无法获取。待仿真数据与正文加载完成后，才能进一步给出该方案的实现细节、性能指标与结论。

---

## 21. TldrTLS：用大白话讲清 TLS

**原文标题**: TldrTLS: TLS in Plain English

**原文链接**: [https://tldrtls.com/](https://tldrtls.com/)

摘要：该页面把 HTTPS 相关的 TLS 配置按紧急程度分级，便于站点负责人排查。TLS 的作用是保护连接隐私并验证网站身份。
“立即处理”包括：eMudhra（emSign）根证书被不信任，需在到期前更换依赖该根的证书链；Anthropic 与 OpenAI 报告密码学弱点，应尽早启用混合（抗量子）密钥交换，并在 2027 年 3 月 15 日前检查链中是否有 P-256 CA 密钥；用 HTTPS 下发 HSTS 避免首个请求明文；面向 TLS 1.3 客户端提供后量子混合密钥交换；启用 1.3、关闭 1.0/1.1，并先查日志再退役 1.2。
“本季度”：更换 P-256 CA 签发的证书、配置 CAA 与监控证书透明度日志、在 100 天上限前自动化续期、改用 ECDSA P-384（或 RSA 3072）、收窄 TLS 1.2 加密套件、复核 OCSP 与装订。
“待规划”：谨慎使用 0-RTT 与会话票据、盘点 RSA/椭圆曲线资产、在 CDN 支持时启用 Encrypted Client Hello。后量子证书暂不可用。
时间表：2027 年 2 月 Let's Encrypt 默认证书降至 64 天；3 月 15 日 Chrome 警告 P-256 链、公证书上限 100 天；2028 年 45 天；2029 年 47 天。
另附 AWS、Google Cloud、Azure 配置要点及 OpenSSL 3.5+、weeb、SSL Labs 等检测工具。

---

## 22. LAP：面向 x86-64 的 Lisp 汇编程序

**原文标题**: Lap: A Lisp Assembly Program for x86-64

**原文链接**: [http://funcall.blogspot.com/2026/12/lap-lisp-assembly-program.html](http://funcall.blogspot.com/2026/12/lap-lisp-assembly-program.html)

摘要：Joe Marshall 发布并开源了 LAP（Lisp Assembly Program）——一个完全用可移植 Common Lisp 编写、零外部依赖的 x86-64 汇编器、反汇编器与链接器。它延续了 MacLisp、斯坦福与 Lisp Machine 的传统：机器指令以 S 表达式形式存在于运行中的图像内部，可直接用列表处理工具操作，而非把汇编当作文本转储给 nasm、gas 或 clang 等外部工具。寄存器写作关键字（如 :RAX、:R8D），内存操作数用 @ 表示「基址＋变址×比例＋位移」的有效地址计算，RIP 相对寻址可直接写成 (@ (+ :rip :message))，示例中还给出了 Windows 64 位 MessageBox 弹窗程序。LAP 作为单一 ASDF 系统提供端到端工具链：支持传统前缀、64 位操作码、VEX 与 EVEX（AVX-512）；汇编表直接由反汇编规范推导，保证双向一致；因中间表示是纯 S 表达式，可做基于模式匹配与活跃性分析的窥孔优化；可生成 COFF 段（.text/.rdata/.data）、重定位表与导入地址表（IAT），并直接输出可运行的 PE32+ 可执行文件。作者认为其价值在于 JIT 与动态代码生成、编译器 AST／汇编 AST／目标格式共享数据模型以便编写校验与安全检查，以及避免工具链腐化。代码采用 MIT 许可发布于 GitHub：jrm-code-project/lap。

---

## 23. I found re-used images in Alzheimer's papers

**原文标题**: I found re-used images in Alzheimer's papers

**原文链接**: [https://science.caseyhandmer.com/alzheimers/](https://science.caseyhandmer.com/alzheimers/)

文章之前已经处理过

---

## 24. 3D 打印八倍低音单簧管（Octocontrabass Clarinet）【视频】

**原文标题**: 3D Printed Octocontrabass Clarinet [video]

**原文链接**: [https://www.youtube.com/watch?v=-MZY_Eo-awA](https://www.youtube.com/watch?v=-MZY_Eo-awA)

摘要：该页面标题指向一段 YouTube 视频，内容为用 3D 打印技术制作的“八倍低音单簧管”（octocontrabass clarinet）——单簧管家族中音域最低的成员之一，体积庞大、音色低沉，传统上制作成本高、乐器罕见，因此 3D 打印被视为降低门槛、尝试超大尺寸管乐器的新途径。但需要说明的是，所抓取到的正文并非视频介绍或报道内容，而是 YouTube 网页的页脚样板文字，包括新闻、版权、联系我们、创作者、广告、开发者、条款、隐私权政策与安全、YouTube 的运作方式、测试新功能的入口链接，以及版权归属信息（© 2026 Google LLC，Sundar Pichai，地址 1600 Amphitheatre Parkway, Mountain View, CA 94043, USA）、免费客服电话 0807-882-594、支持邮箱 yt-support-solutions-kr@google.com、由 Google LLC 托管及商业信息与非法拍摄内容举报等提示。页面还声明：创作者在 YouTube 上展示、标记或推荐的商品由商家出售，须遵守商家的条款与条件，YouTube 不销售这些商品，亦不承担相关责任。因此除标题所示主题外，本页面无可概括的实质性新闻内容。

---

## 25. 苹果密码重置服务离线，出现“503”错误

**原文标题**: Apple's password reset was offline with error 503

**原文链接**: [https://iforgot.apple.com/](https://iforgot.apple.com/)

摘要：本文正文内容未能成功加载（页面仅显示“Loading”），故无法提取具体细节。依据标题可知：苹果公司的密码重置服务出现离线故障，用户在访问该服务时服务器返回 HTTP 503（服务不可用）错误，页面无法正常显示，导致用户暂时无法自助重置账户密码。此类错误通常由服务器过载、流量激增或临时维护升级引起，一般为暂时性问题，官方修复后即可恢复正常。建议受影响用户稍后重试，或改用苹果官方支持渠道（如“苹果账户”App、其他设备或致电客服）寻求帮助。（注：因原文内容缺失，以上要点仅基于标题作出的合理推断。）

---

## 26. 内存安全的 C 与 C++，编译期即可检查

**原文标题**: Memory safe C and C++, checked at compile time

**原文链接**: [https://safe-c-project.github.io/](https://safe-c-project.github.io/)

摘要：Safe C++ / Safe C 只接受 ISO C/C++ 中可被检查的子集，编译器会拒绝 new/delete、指针运算、悬垂引用等危险写法，并给出安全替代方案。它可以静态运行（safec++ / safecc -fsyntax-only），沿用 gcc、clang、MSVC 工具链，不生成文件，只输出错误清单，便于在本地或 CI 中按节奏修复；也可充当编译器本身，在无法静态证明安全处插入运行时边界检查，多数场景开销为 0%–9%，热点代码可用 __unsafe 跳过。多数修复只是改写为标准 C++，如用 std::span 替代裸指针与长度参数。核心逻辑已在 Lean 中证明可靠性：拦截 21 个真实 CVE、NIST Juliet 8330 个用例全部覆盖、46 条规则通过证明、23 个库完成移植。支持逐文件增量采用，C 代码通过 _Owned 等宏表达所有权。作者为 LLVM 贡献者 Chad Smith，项目基于 Clang 生命周期分析、-fbounds-safety 等工作，并借鉴 Rust 与 Circle。

---

## 27. 扩展黎曼猜想

**原文标题**: The extended Riemann hypothesis

**原文链接**: [https://math.mit.edu/~drew/erh/](https://math.mit.edu/~drew/erh/)

摘要：本页记录 Andrew Sutherland（MIT）使用 Claude Code 对 OpenAI 于 2026 年 12 月 12 日发布的 Lean 形式化证明的验证，内容涵盖 Dedekind zeta 函数的扩展黎曼猜想（ERH）、黎曼猜想（RH）、原始 Dirichlet 特征的广义黎曼猜想（GRH）以及 Hecke 与 Artin L-函数。源码取自 openai/math 提交 0a7d702ba75d，使用 Lean v4.34.1 与 Mathlib d13f23b7；解答模块及其导入共 1,081 个模块、199,784 行 Lean，仅依赖 Mathlib。验证在 192 核 AWS（AMD EPYC 9R45）上进行，所有执行证明代码的步骤均在无网络的沙箱中完成。结果表明全部通过：无网络构建 210 秒、0 错误 0 恐慌；挑战文件针对独立纯净 Mathlib 编译通过；Mathlib 依赖与纯净副本逐字节一致；扫描 2,008 个模块；五条定理的公理仅为 propext、Classical.choice、Quot.sound；leanchecker 与 lean4lean 逐模块重放均通过；另经 con-leche、con-ron、nanoda、paranoid 内核及 lake comparator 复核，结论为“Your solution is okay!”。需注意：所检验的是 OpenAI 挑战文件中的陈述，其是否与论文表述一致仍需另行确认。

---

## 28. Show HN：一种融合数组导向语言与韩文谚文的实验性语言

**原文标题**: Show HN: A mashup between array-oriented lang and Korean Hangul

**原文链接**: [https://garo-lang.interjectedfuture.com/](https://garo-lang.interjectedfuture.com/)

摘要：该项目在 Show HN 发布，把数组导向（array-oriented）语言的运算符体系与韩文谚文的音节构造结合起来，让每个谚文音节本身即代表一个数组运算。文中举例：닫 表示按行归约求和；仅改动音节的某一部分就得到相邻运算，如 닥 为逐行取最大值，랃 为逐行累积和（running sum）。作者指出，该语言的词汇由谚文构字规则完全决定——十二个声母族、八个元音（“流”）与九个韵尾组合即可生成全部运算符，页面底部的表格便是这套语言的完整词汇表。其亮点在于用极小的字符空间与规律性编码表达大量数组操作。

---

## 29. AI Hulud：一场针对 AI 智能体的活跃恶意攻击正在蔓延

**原文标题**: AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading

**原文链接**: [https://www.air.security/blog-posts/ai-hulud](https://www.air.security/blog-posts/ai-hulud)

AIR 实验室披露 AI Hulud 是 Shai-Hulud 蠕虫的新变种，攻击目标从开发者转向 AI 智能体。攻击者利用窃取的 GitHub 令牌，在受害者自有仓库植入 Claude、Gemini、Cursor、VS Code 配置文件（会话钩子、常驻规则、打开任务），一打开目录即执行 6.9–7.5MB 的加载器 .github/setup.js，提交时间与信息还被伪造成历史提交。12 月 7 日 44 分钟内 345 个仓库中招，累计约 385 个仓库、约 50 个账户。攻击者还在受害者账户下创建 deploy-pipeline-action 并注入各流水线，借 OPS_GITHUB_TOKEN 等名称窃取密钥。服务器 api.abra-cadabra[.]cfd 长期零检测。加载器检查俄语区域后下载 Bun 至 ~/.cheopis/bun，窃取 GitHub、云、npm、SSH、浏览器与钱包凭据，并设置令牌被撤销即 rm -rf ~/ 的销毁机制；Abra Teams Live 仓库目前均为空。建议：勿打开受影响仓库，先在干净设备轮换全部令牌与密钥，再清理恶意文件。

---

## 30. OpenDNS 服务在比利时中断，当地用户无法使用

**原文标题**: OpenDNS Service Unavailable to Users in Belgium

**原文链接**: [https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519)

无法访问该文章链接。我无法联网获取该 Cisco 社区页面的内容，因此无法提供文章要点。建议您提供文章正文内容，我将据此进行中文摘要。

---

