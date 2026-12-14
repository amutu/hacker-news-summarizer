# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-15.md)

*最后自动更新时间: 2026-12-15 06:43:45*
## 1. Skydive——用思维的速度操控电脑

**原文标题**: Skydive

**原文链接**: [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)

OpenAI于2026年12月14日发布Skydive，集成于macOS版ChatGPT桌面应用，用语音或文字即可实时操控电脑：它能看见屏幕并执行点击、输入与导航，默认档响应速度比现有电脑操作功能快17倍，最快档快26倍。它可在屏幕上叠加文字、图形与标注，边做边教；用户可随时打断或夺回鼠标（用户输入优先），发送消息、永久删除文件等敏感操作会先暂停确认。技术上重写了推理与控制系统，向模型持续传输实时视频与音频流，画面与录音不予存储；安全系统可实时拦截风险行为，仅在标记异常时保留文字记录。基于GPT-6系列模型，在OSWorld 2.1基准上准确率相当，但每任务约2分钟（此前为11分钟，人类中位数为1.6小时）。目前已面向欧洲经济区、英国、瑞士以外的Pro用户及全球Business Premium用户开放，Windows版稍后推出；各计划每周可用额度从2.7小时到25小时不等。

---

## 2. DeepSeek-V4.1-Flash-1214 模型更新日志

**原文标题**: DeepSeek-v4.1-Flash-1214

**原文链接**: [https://api-docs.deepseek.com/zh-cn/updates/](https://api-docs.deepseek.com/zh-cn/updates/)

本文汇总 DeepSeek API 更新日志。2026年12月14日发布 DeepSeek-V4.1-Flash-1214，由英伟达 GPU 与昇腾 950DT 联合训练，仍以 deepseek-flash 调用且价格不变；其 Terminal Bench 4.1 达 61.1、THU-ResearchMath 65.7，借助并行工具调用大幅缩短端到端耗时，并强化自动电脑操作（可在 DeepSeek Harness、Codex、Claude Code 等框架调用）、从零构建项目与自我改进能力。2026年11月13日开放“全家桶”应用 API：deepseek-flash 在 Messages、Responses、Chat Completions 下支持联网搜索、深度思考搜索、文件输入、阅读链接与安全校验，并提供 Search、Fetch、OCR、ASR、TTS 独立接口及开源演示客户端。日志还记录自研搜索 API、V4.1-Flash-1017、原生多模态 V4.1-Flash 发布与降价，以及 V4-Pro、Responses API、三档思考强度、峰谷定价和 V3.2、V3.1、R1 等更早版本演进。

---

## 3. MacBook能“感受”你敲的字：用内置运动传感器读取键盘输入

**原文标题**: MacBooks can feel what you type: read keystrokes from the built-in motion sensor

**原文链接**: [https://github.com/ds-kimi/keytremor](https://github.com/ds-kimi/keytremor)

摘要：keytremor是一个开源项目，表明Apple Silicon MacBook内置的加速度计与陀螺仪（800Hz）在macOS 26上可被任意App无提示、无root读取。每次敲键都会使机身产生极微小的振动与扭转，不同键位扭转各异；用小型残差神经网络训练几分钟（推荐15分钟），即可从每次按键约130毫秒的振动中猜出按键，再由语言模型还原成词。在一台MacBook Air M5上采集17458个标注按键、12次会话并做留一交叉评测：双传感器首轮猜对67.9%、前三命中88.3%，经语言模型后字符恢复87.9%；仅用加速度计为38.4%，盲猜仅3.2%。陀螺仪带来的增益经错位与打乱审计确认为真实。数据全部本地保存、不上传；工具还提供record/eval/live等命令、检测占用传感器进程的防御功能，以及用触控板触觉马达干扰的实验性方案。攻击需同一人同一台机器的标注打字，跨人效果未知；该攻击源自BRUTUS论文的独立开源复现，仅限在自己的电脑上研究使用。

---

## 4. 没有家

**原文标题**: No home

**原文链接**: [https://ethanmarcotte.com/wrote/no-home/](https://ethanmarcotte.com/wrote/no-home/)

摘要：作者在做客户网站的界面设计时，屏幕上突然弹出一个此前从未出现的模态窗口，其中亮起蓝色的麦克风图标，令他一时不知所措。他先是本能地排查操作失误，随后涌起不满与恐慌：音频存在哪里？谁能访问？是否被用于模型训练？为何设计软件在录音？他索性合上电脑出门散步。回来后确认那只是权限请求，并未真正录音，虚惊一场。但他由此感慨：每个产品功能都是组织优先级与取舍的故事，值得追问团队中是否有人质疑过“监控用户”的设计。他更厌倦了长期以来的“三重博弈”——读许可协议、为关闭AI而谎称居住地、不断被索取相机、定位、局域网等权限。他说，过去几十年用电脑就像有人擅自往自己家里搬家具，现在还得检查每把椅子有没有藏麦克风。他并不只想避免一次录音，而是希望整个行业根本不会考虑这种选项。

---

## 5. Gemini 智能体

**原文标题**: Gemini Agent

**原文链接**: [https://gemini.google/overview/agent/](https://gemini.google/overview/agent/)

摘要：谷歌推出全新 Gemini 智能体（Agent），主打“个人化、主动式、强大”，将所有互动整合进一段连续对话中。用户可用语音或文字倾诉需求，通过摄像头或屏幕分享内容，并把任务交给它在后台完成，随后即可离开。快速提问、长期计划与后台任务集中在同一个聊天界面，可同时推进多件事；Gemini 会主动推送晨间简报，汇总日程及 Gmail、日历重点，并在出现日程冲突、未付账单或紧急邮件时及时提醒。它能跨应用与网页代劳：从邮件提取信息加入日历、在 Gmail 起草回复、比价找优惠。全程透明可控，用户可随时查看进度、介入或中断，发送消息、修改日历、预订或付款前均需确认。该功能免费，支持 Android、iOS、网页、macOS 和 Windows，移动端覆盖 70 多种语言；目前面向美国、加拿大、澳大利亚和韩国 18 岁以上个人谷歌账户逐步开放。原生连接 Gmail、日历、云端硬盘，在部分国家还能致电本地商家，美国可用 Google Pay 结账。原有独立对话与 Notebook 均保留，可在左侧菜单点击“Agent”启用。

---

## 6. Oxide 的技术评审

**原文标题**: Technical Review at Oxide

**原文链接**: [https://rfd.shared.oxide.computer/rfd/0801](https://rfd.shared.oxide.computer/rfd/0801)

Oxide 认为“要走得远，须一起走”，评审贯穿早期想法、RFD、架构框图、原理图到逐行代码。公司坚持“产物至上”：代码、原理图、布图、供应链都值得人亲自审视。产物形态多样，故不存在统一评审机制。价值观（按优先序）：责任（对客户与未来负责，始于自我评审）、协作（分担认知负荷、共同拥有成果、传播工程规范）、严谨（发现缺陷、边缘性能、遗漏的同类问题、过度复杂）、同理心（产物须可被读懂，最终由负责工程师决定改法）、跨领域的好奇与广博。考量因素：复杂性（区分本质与偶发，LLM 常不削减复杂性）、可理解性（避免依赖 LLM 理解自身系统、防止复杂度失控）、风险（含可逆性与失效模式）、健壮性、可验证性（警惕“表演式严谨”）。机制：自我评审（最重要，必须有人亲自读过）、RFD 评审（早期定方向）、结对评审（须注明）、异步评审（最常见）、同步走查评审（适合高风险场景如原理图评审）。反模式：直接粘贴 LLM 生成的评审意见、代码注释或回复（属个人写作），以及评审规模失当。

---

## 7. 我把《GTA Online》的加载时间缩短了 70%（2021）

**原文标题**: I cut GTA Online loading times by 70% (2021)

**原文链接**: [https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/)

作者重装《GTA Online》后发现，在线模式仍需约 6 分钟加载，而故事模式仅 1 分 10 秒，远超其他玩家反馈。在其老旧的 FX-8350 平台上测量，加载时有单个 CPU 核心被占满约 4 分钟，磁盘、网络、显卡和内存占用却几乎为零，说明瓶颈在单线程 CPU。他先用 Luke Stackwalker 做栈采样定位两处热点，再用反汇编并 dump 内存绕过代码混淆，查出原因：启动时要解析约 10MB、含 6.3 万条目的“网络商店目录”JSON，解析用的 sscanf 内部会反复调用 strlen；同时每插入一条记录都会线性遍历整个数组做哈希去重，产生近 20 亿次无意义比较。于是他编写 DLL 注入游戏，钩取 strlen（缓存长字符串的起止与长度）并跳过重复检查直接插入，加载时间从 6 分钟降到 1 分 50 秒，提速约 69.4%。文章在 Hacker News 走红后，R 星确认将修复，作者还意外获得 1 万美元悬赏奖励；更新后加载问题被彻底解决。

---

## 8. 美国网络安全公司Kryptos Logic为“捕食者”间谍软件提供代码

**原文标题**: US cybersecurity firm Kryptos Logic provided code which powered Predator spyware

**原文链接**: [https://www.lighthousereports.com/investigation/hidden-exploits/](https://www.lighthousereports.com/investigation/hidden-exploits/)

摘要：2017年WannaCry勒索软件席卷全球时，洛杉矶网安公司Kryptos Logic凭发现“停止开关”被誉为互联网救星，创始人Salim Neino还赴美国会作证，警示漏洞武器化的危险。但调查发现，该公司同时是全球零日漏洞产业的重要供应商。2020年，以色列前军情81部队指挥官Tal Dilian创办的Intellexa因安卓漏洞被谷歌修补而无法履行巨额合同，经以色列漏洞经纪人Maor Shwartz牵线，与Neino在洛杉矶达成漏洞供应与分成合作；相关内情来自股东Avraham Rubinstein在以色列提起的诉讼。其“捕食者”间谍软件借伪装新闻链接等入侵多国目标：埃及流亡政客Ayman Nour、希腊记者Thanasis Koukakis、希腊反对派高层、报人及Meta员工Artemis Seaford等，多伦多公民实验室确认了感染。文章指出，美欧监管忽视了本国漏洞供应链这一源头。

---

## 9. 已获Arm授权，本站将继续运营

**原文标题**: Permission received from Arm to keep running this site

**原文链接**: [https://arm.jonpalmisc.com/?date=20261214](https://arm.jonpalmisc.com/?date=20261214)

摘要：作者Jon宣布，因社区对下架通知的强烈反响，他已成功联系到Arm方面相关负责人，并获得许可继续运行“Jon's Arm®指令集架构参考”网站，并向广大支持者致谢，同时送上节日祝福。该站点是面向Armv8-A与Armv9-A架构文档的社区资源，原始官方文档仍可在Arm官网查阅。网站提供搜索功能（需浏览器支持WebAssembly，若在苹果“锁定模式”等被禁用环境下则无法显示搜索框，仅显示提示信息），可快速查询任意指令或系统寄存器，也可手动浏览完整列表：指令分为Base、SIMD、SVE、SME，寄存器分为AArch64与AArch32。页面注明版权为1995—2026年Arm Limited所有，Arm®、AMBA®、CoreSight®为其注册商标，本站为社区资源，与Arm Limited无关联且未获其背书。当前版本为2026.09。

---

## 10. 模拟 iOS 与 Android

**原文标题**: Simulating iOS and Android

**原文链接**: [https://peachsim.com/why](https://peachsim.com/why)

Peach 是清洁室实现的 iOS/Android 模拟器：不模拟内核与硬件，而是把未修改的应用源码编译到自研的 UIKit、SwiftUI、Foundation 等 139 个框架，再由跨平台 C++ 引擎渲染，覆盖桌面原生与浏览器（WebAssembly+WebGPU）。项目始于 2026 年 3 月，源自 React Native 模拟器，现已原样运行 130 个第三方应用，展示 305 个界面，与 iOS 27 像素差异均在 1% 内、平均 0.20%，UI 测试快 7 倍。此外：采用 64 位 WebAssembly 对齐 iOS；按动态可达性裁剪链接，二进制从 14.48MB 降到 5.49MB；React Native 原生模块由上游源码编译；Android 端用 Kotlin 与 Compose，并翻译 Android 17 的 View 框架；SDK 拆成启动模块与 160 多个延迟模块，运行时下载从 98MB 降至 9.49MB 以加速冷启动。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 2 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 3 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 4 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 5 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 6 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 7 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 8 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 9 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 10 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 11 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 12 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 13 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 14 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 15 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 16 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 17 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 18 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 19 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 20 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 21 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 22 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 23 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 24 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 25 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 26 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 27 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 28 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 29 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 30 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 31 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 32 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 33 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 34 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 35 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 36 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 37 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 38 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 39 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 40 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 41 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 42 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 43 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 44 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 45 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 46 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 47 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 48 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 49 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 50 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 51 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 52 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 53 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 54 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 55 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 56 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 57 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 58 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 59 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 60 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 61 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 62 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 63 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 64 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 65 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 66 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 67 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 68 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 69 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 70 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 71 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 72 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 73 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 74 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 75 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 76 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 77 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 78 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 79 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 80 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 81 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 82 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 83 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 84 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 85 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 86 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 87 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 88 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 89 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 90 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 91 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 92 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 93 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 94 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 95 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 96 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 97 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 98 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 99 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 100 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 101 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 102 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 103 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 104 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 105 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 106 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 107 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 108 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 109 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 110 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 111 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 112 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 113 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 114 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 115 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 116 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 117 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 118 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 119 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 120 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 121 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 122 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 123 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 124 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 125 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 126 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 127 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 128 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 129 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 130 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 131 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 132 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 133 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 134 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 135 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 136 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 137 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 138 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 139 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 140 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 141 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 142 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 143 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 144 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 145 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 146 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 147 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 148 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 149 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 150 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 151 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 152 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 153 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 154 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 155 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 156 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 157 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 158 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 159 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 160 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 161 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 162 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 163 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 164 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 165 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 166 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 167 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 168 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 169 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 170 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 171 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 172 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 173 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 174 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 175 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 176 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 177 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 178 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 179 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 180 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 181 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 182 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 183 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 184 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 185 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 186 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 187 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 188 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 189 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 190 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 191 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 192 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 193 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 194 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 195 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 196 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 197 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 198 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 199 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 200 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 201 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 202 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 203 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 204 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 205 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 206 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 207 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 208 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 209 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 210 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 211 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 212 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 213 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 214 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 215 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 216 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 217 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 218 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 219 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 220 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 221 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 222 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 223 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 224 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 225 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 226 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 227 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 228 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 229 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 230 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 231 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 232 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 233 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 234 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 235 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 236 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 237 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 238 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 239 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 240 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 241 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 242 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 243 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 244 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 245 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 246 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 247 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 248 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 249 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 250 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 251 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 252 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 253 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 254 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 255 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 256 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 257 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 258 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 259 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 260 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 261 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 262 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 263 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 264 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 265 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 266 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 267 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 268 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 269 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 270 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 271 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 272 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 273 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 274 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 275 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 276 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 277 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 278 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 279 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 280 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 281 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 282 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 283 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 284 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 285 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 286 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 287 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 288 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 289 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 290 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 291 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 292 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 293 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 294 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 295 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 296 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 297 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 298 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 299 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 300 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 301 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 302 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 303 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 304 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 305 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 306 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 307 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 308 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 309 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 310 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 311 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 312 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 313 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 314 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 315 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 316 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 317 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 318 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 319 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 320 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 321 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 322 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 323 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 324 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 325 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 326 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 327 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 328 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 329 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 330 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 331 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 332 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 333 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 334 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 335 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 336 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 337 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 338 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 339 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 340 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 341 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 342 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 343 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 344 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 345 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 346 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 347 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 348 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 349 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 350 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 351 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 352 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 353 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 354 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 355 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 356 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 357 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 358 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 359 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 360 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 361 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 362 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 363 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 364 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 365 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 366 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 367 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 368 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 369 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 370 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 371 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 372 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 373 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 374 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 375 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 376 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 377 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 378 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 379 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 380 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 381 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 382 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 383 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 384 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 385 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 386 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 387 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 388 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 389 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 390 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 391 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 392 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 393 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 394 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 395 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 396 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 397 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 398 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 399 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 400 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 401 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 402 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 403 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 404 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 405 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 406 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 407 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 408 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 409 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 410 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 411 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 412 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 413 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 414 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 415 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 416 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 417 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 418 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 419 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 420 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 421 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 422 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 423 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 424 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 425 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 426 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 427 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 428 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 429 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 430 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 431 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 432 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 433 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 434 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 435 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 436 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 437 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 438 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 439 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 440 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 441 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 442 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 443 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 444 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 445 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 446 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 447 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 448 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 449 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 450 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 451 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 452 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 453 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 454 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 455 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 456 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 457 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 458 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 459 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 460 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 461 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 462 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 463 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 464 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 465 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 466 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 467 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 468 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 469 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 470 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 471 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 472 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 473 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 474 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 475 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 476 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 477 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 478 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 479 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 480 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 481 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 482 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 483 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 484 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 485 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 486 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 487 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 488 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 489 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 490 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 491 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 492 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 493 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 494 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 495 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 496 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 497 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 498 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 499 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 500 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 501 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 502 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 503 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 504 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 505 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 506 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 507 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 508 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 509 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 510 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 511 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 512 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 513 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 514 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 515 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 516 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 517 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 518 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 519 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 520 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 521 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 522 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 523 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 524 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 525 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 526 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 527 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 528 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 529 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 530 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 531 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 532 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 533 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 534 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 535 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 536 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 537 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 538 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 539 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 540 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 541 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 542 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 543 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 544 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 545 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 546 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 547 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 548 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 549 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 550 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 551 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 552 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 553 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 554 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 555 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 556 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 557 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 558 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 559 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 560 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 561 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 562 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 563 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 564 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 565 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 566 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 567 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 568 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 569 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 570 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 571 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 572 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 573 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 574 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 575 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 576 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 577 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 578 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 579 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 580 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 581 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 582 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 583 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 584 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 585 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 586 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 587 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 588 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 589 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 590 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 591 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 592 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 593 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 594 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 595 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 596 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 597 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 598 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 599 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 600 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 601 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 602 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 603 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 604 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 605 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 606 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 607 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 608 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 609 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 610 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 611 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 612 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 613 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 614 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 615 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 616 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 617 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 618 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 619 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 620 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 621 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 622 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 623 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 624 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 625 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 626 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 627 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 628 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 629 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 630 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 631 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
