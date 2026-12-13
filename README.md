# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-14.md)

*最后自动更新时间: 2026-12-14 06:43:23*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 2 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 3 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 4 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 5 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 6 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 7 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 8 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 9 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 10 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 11 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 12 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 13 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 14 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 15 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 16 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 17 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 18 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 19 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 20 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 21 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 22 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 23 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 24 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 25 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 26 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 27 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 28 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 29 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 30 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 31 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 32 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 33 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 34 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 35 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 36 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 37 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 38 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 39 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 40 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 41 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 42 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 43 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 44 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 45 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 46 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 47 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 48 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 49 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 50 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 51 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 52 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 53 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 54 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 55 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 56 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 57 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 58 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 59 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 60 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 61 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 62 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 63 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 64 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 65 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 66 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 67 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 68 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 69 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 70 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 71 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 72 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 73 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 74 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 75 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 76 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 77 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 78 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 79 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 80 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 81 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 82 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 83 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 84 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 85 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 86 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 87 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 88 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 89 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 90 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 91 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 92 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 93 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 94 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 95 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 96 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 97 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 98 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 99 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 100 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 101 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 102 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 103 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 104 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 105 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 106 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 107 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 108 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 109 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 110 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 111 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 112 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 113 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 114 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 115 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 116 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 117 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 118 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 119 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 120 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 121 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 122 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 123 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 124 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 125 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 126 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 127 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 128 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 129 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 130 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 131 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 132 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 133 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 134 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 135 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 136 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 137 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 138 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 139 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 140 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 141 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 142 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 143 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 144 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 145 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 146 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 147 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 148 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 149 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 150 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 151 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 152 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 153 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 154 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 155 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 156 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 157 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 158 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 159 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 160 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 161 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 162 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 163 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 164 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 165 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 166 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 167 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 168 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 169 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 170 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 171 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 172 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 173 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 174 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 175 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 176 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 177 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 178 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 179 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 180 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 181 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 182 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 183 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 184 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 185 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 186 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 187 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 188 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 189 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 190 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 191 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 192 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 193 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 194 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 195 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 196 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 197 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 198 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 199 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 200 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 201 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 202 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 203 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 204 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 205 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 206 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 207 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 208 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 209 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 210 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 211 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 212 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 213 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 214 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 215 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 216 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 217 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 218 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 219 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 220 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 221 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 222 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 223 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 224 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 225 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 226 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 227 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 228 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 229 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 230 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 231 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 232 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 233 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 234 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 235 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 236 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 237 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 238 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 239 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 240 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 241 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 242 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 243 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 244 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 245 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 246 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 247 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 248 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 249 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 250 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 251 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 252 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 253 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 254 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 255 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 256 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 257 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 258 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 259 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 260 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 261 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 262 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 263 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 264 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 265 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 266 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 267 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 268 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 269 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 270 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 271 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 272 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 273 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 274 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 275 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 276 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 277 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 278 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 279 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 280 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 281 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 282 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 283 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 284 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 285 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 286 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 287 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 288 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 289 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 290 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 291 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 292 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 293 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 294 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 295 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 296 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 297 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 298 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 299 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 300 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 301 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 302 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 303 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 304 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 305 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 306 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 307 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 308 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 309 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 310 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 311 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 312 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 313 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 314 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 315 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 316 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 317 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 318 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 319 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 320 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 321 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 322 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 323 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 324 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 325 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 326 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 327 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 328 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 329 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 330 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 331 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 332 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 333 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 334 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 335 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 336 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 337 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 338 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 339 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 340 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 341 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 342 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 343 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 344 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 345 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 346 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 347 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 348 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 349 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 350 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 351 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 352 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 353 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 354 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 355 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 356 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 357 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 358 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 359 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 360 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 361 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 362 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 363 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 364 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 365 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 366 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 367 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 368 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 369 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 370 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 371 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 372 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 373 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 374 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 375 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 376 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 377 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 378 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 379 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 380 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 381 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 382 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 383 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 384 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 385 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 386 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 387 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 388 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 389 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 390 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 391 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 392 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 393 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 394 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 395 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 396 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 397 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 398 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 399 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 400 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 401 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 402 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 403 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 404 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 405 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 406 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 407 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 408 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 409 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 410 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 411 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 412 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 413 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 414 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 415 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 416 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 417 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 418 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 419 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 420 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 421 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 422 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 423 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 424 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 425 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 426 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 427 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 428 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 429 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 430 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 431 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 432 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 433 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 434 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 435 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 436 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 437 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 438 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 439 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 440 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 441 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 442 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 443 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 444 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 445 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 446 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 447 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 448 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 449 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 450 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 451 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 452 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 453 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 454 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 455 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 456 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 457 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 458 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 459 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 460 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 461 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 462 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 463 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 464 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 465 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 466 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 467 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 468 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 469 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 470 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 471 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 472 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 473 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 474 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 475 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 476 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 477 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 478 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 479 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 480 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 481 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 482 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 483 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 484 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 485 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 486 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 487 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 488 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 489 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 490 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 491 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 492 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 493 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 494 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 495 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 496 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 497 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 498 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 499 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 500 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 501 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 502 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 503 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 504 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 505 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 506 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 507 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 508 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 509 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 510 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 511 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 512 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 513 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 514 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 515 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 516 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 517 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 518 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 519 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 520 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 521 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 522 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 523 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 524 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 525 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 526 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 527 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 528 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 529 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 530 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 531 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 532 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 533 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 534 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 535 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 536 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 537 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 538 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 539 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 540 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 541 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 542 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 543 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 544 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 545 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 546 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 547 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 548 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 549 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 550 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 551 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 552 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 553 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 554 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 555 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 556 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 557 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 558 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 559 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 560 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 561 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 562 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 563 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 564 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 565 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 566 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 567 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 568 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 569 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 570 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 571 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 572 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 573 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 574 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 575 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 576 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 577 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 578 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 579 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 580 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 581 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 582 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 583 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 584 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 585 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 586 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 587 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 588 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 589 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 590 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 591 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 592 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 593 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 594 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 595 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 596 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 597 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 598 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 599 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 600 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 601 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 602 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 603 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 604 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 605 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 606 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 607 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 608 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 609 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 610 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 611 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 612 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 613 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 614 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 615 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 616 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 617 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 618 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 619 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 620 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 621 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 622 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 623 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 624 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 625 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 626 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 627 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 628 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 629 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 630 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
