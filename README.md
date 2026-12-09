# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-10.md)

*最后自动更新时间: 2026-12-10 06:42:36*
## 1. 互联网需要新锁，别让NSA来挑

**原文标题**: The internet needs new locks. Don't let NSA pick them

**原文链接**: [https://soghoian.net/blog/internet-needs-new-locks/](https://soghoian.net/blog/internet-needs-new-locks/)

摘要：2026年12月，OpenAI与Anthropic向美国政府通报AI发现现有加密体系的弱点，NSA随即建议立即转向后量子密码。NSA的批准清单只列入384位及以上的椭圆曲线，被广泛解读为256位曲线已失守或远弱于预期；Chrome计划于2027年3月停止信任使用该曲线的证书。此类突破不会是唯一一次，AI正持续加速破解。然而NSA选择封锁研究：要求各大实验室暂停AI密码学研究、拟定保密审查与预先审查制度，Anthropic甚至禁止客户用其模型改进破译方法。这可能把全球密码学家推向开放权重模型（多为中国所有），让其借训练数据获利，反损美国国家安全，盟友也不会坐等华盛顿。文章主张：AI使突破变得频繁难测，加密需要更大“碰撞吸能区”，应选最稳健而非“够用”的算法，避免反复昂贵迁移。历史上NSA惯于含糊暗示（如2015年悄然弃用256位曲线），还曾在Dual_EC_DRBG中植入后门。企业应参照独立密码学家的推荐，而非NSA清单。

---

## 2. Olo——承袭 BeOS 精神的 Linux 完整桌面

**原文标题**: Olo – A whole desktop for Linux, in the spirit of BeOS

**原文链接**: [https://olo-desktop.com/](https://olo-desktop.com/)

摘要：Olo 是面向 Linux（Fedora 44/45）的整套桌面环境，致敬 BeOS：黄色标签页、Deskbar（菜单、时钟、托盘、实时仪表）、每个窗口自带菜单栏，支持七种平铺布局（主副、对分、列、行、网格、螺旋、滚动）与浮动窗口，并提供五种经典外观、23 种配色与三种明暗模式。内置 Tracker 空间式文件夹与 Quick Look，⌘Space 命令面板由本地小模型排序。核心亮点是“可读的界面”：所有窗口都是具名结构树，智能体可通过 olo-screen 按名称点击操作，在独立屏幕运行，不占用用户键鼠，可回放或导出视频。Olo Agent Armada 支持 Claude Code、Codex、Antigravity、Pi 的持久多智能体编队，基于 CNSA 2.0 QUIC，具备恢复校验、fork 安全、限时作用域凭据库、Token Pool 配额池与远程主机管理，亦可作为 AppImage 在任意 Wayland 桌面独立运行。另有 24 个原生 Rust 应用（终端、密码、日历、待办、备份、监控等）。作者强调实测性能：静止时零帧、零轮询，每帧预算 8.3 毫秒，数据写入提交记录。安装时可与 GNOME 共存，升级在托盘中就地完成。

---

## 3. 奥克兰学校安装教室空气净化器后，学生因病缺课减少

**原文标题**: After Oakland installed classroom air purifiers, kids missed less school

**原文链接**: [https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/)

奥克兰联合学区（OUSD）与俄亥俄州Protect/ED公司合作开展配对研究：西奥克兰胡佛小学安装净化器，以马丁·路德·金小学为对照；东奥克兰全球家庭小学安装，以布里斯学院为对照。四所学校均为1960至1976年建成、通风系统升级成本高的老旧校舍。研究在2025年1至2月新冠、流感和RSV高发期进行，为期七周，技术人员每天采集一至五年级教室、公共区域及室外空气样本。结果显示，胡佛小学空气中细菌平均比对照校少41%，全球家庭小学少22%；与2024年同期相比，两所安装校因病缺勤基本持平，两所对照校反而上升，金小学的病假缺勤是胡佛的两倍，模型也显示感染风险更低。学区指出缺勤会带来教学和预算成本，校长也称教师士气有所提升。学区已用儿童专项基金为全区早教中心装净化器，今秋将扩展至特教班、TK班、校医室和前厅，并已安装空气监测仪、开放空气质量地图与教室温度实时看板；家长另发起筹款购置窗式空调。

---

## 4. HashiCorp 发现 HCP Terraform 遭未授权访问

**原文标题**: HashiCorp has identified unauthorized access to HCP Terraform

**原文链接**: [https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844)

摘要：HashiCorp 在编号 HCSEC-2026-64 的安全公告中通报，其于 2026 年 12 月 5 日发现持续集成（CI）系统存在恶意活动，并确认 HCP Terraform（原 Terraform Cloud／SaaS）环境遭未授权访问。事件调查仍在进行，已采取措施遏制，包括暂停 HCP Terraform 服务。自管与本地部署产品（Vault、Terraform、Packer、Boundary、Consul、Nomad）不受影响；Vault 与 Terraform 自托管客户未受影响。经核查，releases.hashicorp.com 及 IBM Passport Advantage 上的发行版、HashiCorp 官方维护的 Terraform 提供商（含 AWS、Azure、GCP）与 Vault 插件均验证为真实完整；第三方提供商不在范围内。12 月 8 日更新称：Signore1 签名密钥调查已完成，未发现泄露或被窃取；12 月 4 至 8 日无未授权签名活动；仓库提交与合并审查、Vault 发行二进制完整性验证均未发现问题，但整体调查尚未结束。官方建议：排查日志与已公布 IOC（如 154.192.25[.]245、euploading[.]com 等）、使用依赖锁文件固定 Terraform 依赖、仅通过官方渠道获取提供商、暂缓自动升级相关软件。若确认影响客户数据，将另行通知。

---

## 5. Theta——直接在神经网络权重上训练的基础模型

**原文标题**: Theta – A foundation model trained on neural network weights directly

**原文链接**: [https://weightspacelabs.ai/theta/](https://weightspacelabs.ai/theta/)

摘要：Weight Space Labs 发布 Theta，首个直接以神经网络权重为训练数据的基础模型。它从 Hugging Face 逾 320 万个模型中筛选 5 万个开放权重模型，训练出 30 亿参数模型：把权重矩阵按神经元逐行切成 256 维 token，用基于 SANE 的 Transformer 自编码器压成 128 维潜在向量（2 倍压缩），默认采用变分形式，辅以 LAPE（张量名称与形状的语言增强位置编码）和文本条件（AdaLN，10% 丢弃），以无监督重建损失预训练；置换对称性则让模型隐式学习。

开箱能力有三：嵌入——5 万模型的最近邻 94% 属同一领域；重建与精炼——重构未见过的 ResNet-50 达 ImageNet top-1 60.4%，经 10 步潜空间精炼升至 67.4%（原 76.3%）；潜空间优化——CIFAR-10 CNN 达 66% 精度所需步数比 Adam 少 2.8 倍，而 LLM 式“权重空间编程”耗约 3.8 万 token 仅达 31.8%。模型与代码已在 Hugging Face 和 GitHub 开源。

---

## 6. 免费的证明（Proofs for Free）

**原文标题**: Proofs for Free

**原文链接**: [https://elm-lang.org/news/proofs-for-free](https://elm-lang.org/news/proofs-for-free)

摘要：本页实际提供的信息仅有标题“Proofs for Free”及一条站内链接路径 news/proofs-for-free，没有附带任何正文、作者、来源或数据，因此无法概括文章的具体论点、方法与结论。从标题字面推测，主题可能与数学或计算机领域中的“零成本获得证明”相关，例如程序验证、依赖类型系统、自动定理证明（如 SMT 求解器、Coq/Lean 等形式化工具）或机器学习自动生成并验证数学证明等方向，即借助工具与自动化手段在不额外投入人工证明工作的情况下得到正确性证明。此类文章通常会介绍某项技术如何降低形式化验证成本、其适用范围与局限。若需准确了解文章要点，请点击该链接查看原文内容；仅凭现有标题与路径无法给出可靠的细节性总结。

---

## 7. 欧洲对美国科技疑虑加深，LibreOffice下载与捐款量激增

**原文标题**: LibreOffice downloads and donations surge as Europe grows wary of US tech

**原文链接**: [https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394)

摘要：所给正文仅包含“Are we human?”一句反爬虫验证提示，没有实际报道内容，因此只能依据标题作概要：文章聚焦开源办公套件 LibreOffice，指出随着欧洲用户与企业对美国科技巨头（数据掌控、隐私政策、地缘政治与关税不确定性等）的疑虑上升，该软件的下载量与用户捐款出现明显增长，反映出欧洲市场寻求数字工具自主可控、转向开源与本土解决方案的趋势。若需完整要点，请提供文章正文。

---

## 8. GPUI 拥有独立仓库

**原文标题**: GPUI Has Its Own Repository

**原文链接**: [https://zed.dev/blog/gpui-own-repository](https://zed.dev/blog/gpui-own-repository)

摘要：Zed 作者回顾了自己与 Electron 的复杂关系——他曾参与打造 Electron，让 Atom 得以跨三平台交付，但也限制了应用的性能上限。为让 Zed 在一次帧内响应每次键击，他不信任当时尚不成熟的 Rust UI 框架，于是与联合创始人 Antonio 从零学习图形编程，自建了类游戏引擎架构的 GPUI，Zed 的每一像素皆由其绘制。如今 GPUI 从 Zed 仓库中独立出来，采用 Apache 2.0 许可，并在 crates.io 发布新版本。团队将 GPUI 移植到 Web，使同一份 Rust 代码编译为 WebAssembly 在浏览器中运行 Delta。作者认为 Agents（尤其是 Opus 4.5 及更新模型）已能胜任 Rust 编写，降低了 Rust 门槛，吸引更多团队转向原生开发。GPUI 新举措包括：独立仓库供 Zed 与 Delta 引用、新文档与站点 gpui.rs、AGENTS.md 与编码代理技能。Zed 仍将维护核心并保留合并权，欢迎缺陷修复、文档、示例与性能改进等贡献，新核心特性需先讨论；上层库可由作者自行发布。Zed 正与其他采用者探讨共同治理，并计划在 delta.dev 上开放公开协作。

---

## 9. 最后一张枯燥的幻灯片

**原文标题**: Last Boring Slide

**原文链接**: [https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah)

摘要：无法访问该文章链接。

（说明：我无法打开或读取外部链接及 Claude artifact 页面内容，因此无法概括其实际要点。如果您将文章正文粘贴给我，我可以立即为您整理中文摘要。）

---

## 10. Anthropic首席执行官曾批准用BT下载盗版书籍用于AI训练

**原文标题**: Anthropic CEO Approved Torrenting Pirated Books for AI Training

**原文链接**: [https://twitter.com/i/trending/2130681329087906197](https://twitter.com/i/trending/2130681329087906197)

摘要：据国际网络资讯（IntCyberDigest）报道，音乐出版方在一场诉讼中称，Anthropic首席执行官达里奥·阿莫迪（Dario Amodei）承认曾亲自批准通过种子（ torrent ）下载盗版图书数据库LibGen。双方提交的书证回答显示，阿莫迪与联合创始人本杰明·曼恩（Benjamin Mann）均确认，阿莫迪“批准以 torrents 方式获取LibGen”。诉状还指称，曼恩于2021年6月下载了约500万本盗版书籍，用于模型训练所需的数据储备。此事再次将生成式人工智能训练数据的合法性问题推上焦点：LibGen是全球最大的盗版电子图书馆之一，包含大量受版权保护的图书与学术文献，其内容被广泛用于训练大语言模型。出版方与作者长期指控AI公司在未经授权的条件下大规模复制其作品，已引发多起集体诉讼与版权争议，案件走向或将对AI行业的数据获取方式与版权合规标准产生重要影响。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 2 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 3 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 4 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 5 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 6 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 7 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 8 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 9 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 10 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 11 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 12 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 13 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 14 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 15 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 16 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 17 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 18 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 19 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 20 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 21 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 22 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 23 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 24 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 25 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 26 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 27 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 28 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 29 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 30 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 31 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 32 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 33 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 34 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 35 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 36 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 37 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 38 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 39 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 40 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 41 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 42 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 43 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 44 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 45 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 46 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 47 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 48 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 49 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 50 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 51 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 52 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 53 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 54 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 55 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 56 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 57 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 58 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 59 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 60 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 61 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 62 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 63 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 64 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 65 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 66 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 67 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 68 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 69 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 70 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 71 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 72 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 73 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 74 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 75 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 76 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 77 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 78 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 79 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 80 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 81 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 82 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 83 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 84 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 85 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 86 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 87 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 88 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 89 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 90 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 91 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 92 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 93 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 94 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 95 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 96 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 97 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 98 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 99 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 100 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 101 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 102 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 103 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 104 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 105 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 106 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 107 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 108 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 109 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 110 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 111 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 112 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 113 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 114 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 115 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 116 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 117 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 118 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 119 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 120 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 121 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 122 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 123 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 124 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 125 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 126 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 127 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 128 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 129 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 130 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 131 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 132 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 133 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 134 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 135 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 136 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 137 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 138 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 139 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 140 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 141 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 142 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 143 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 144 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 145 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 146 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 147 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 148 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 149 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 150 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 151 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 152 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 153 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 154 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 155 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 156 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 157 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 158 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 159 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 160 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 161 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 162 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 163 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 164 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 165 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 166 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 167 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 168 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 169 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 170 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 171 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 172 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 173 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 174 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 175 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 176 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 177 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 178 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 179 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 180 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 181 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 182 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 183 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 184 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 185 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 186 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 187 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 188 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 189 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 190 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 191 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 192 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 193 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 194 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 195 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 196 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 197 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 198 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 199 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 200 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 201 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 202 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 203 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 204 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 205 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 206 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 207 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 208 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 209 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 210 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 211 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 212 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 213 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 214 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 215 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 216 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 217 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 218 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 219 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 220 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 221 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 222 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 223 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 224 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 225 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 226 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 227 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 228 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 229 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 230 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 231 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 232 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 233 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 234 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 235 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 236 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 237 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 238 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 239 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 240 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 241 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 242 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 243 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 244 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 245 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 246 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 247 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 248 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 249 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 250 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 251 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 252 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 253 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 254 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 255 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 256 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 257 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 258 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 259 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 260 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 261 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 262 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 263 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 264 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 265 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 266 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 267 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 268 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 269 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 270 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 271 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 272 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 273 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 274 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 275 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 276 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 277 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 278 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 279 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 280 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 281 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 282 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 283 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 284 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 285 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 286 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 287 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 288 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 289 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 290 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 291 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 292 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 293 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 294 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 295 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 296 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 297 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 298 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 299 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 300 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 301 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 302 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 303 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 304 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 305 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 306 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 307 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 308 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 309 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 310 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 311 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 312 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 313 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 314 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 315 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 316 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 317 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 318 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 319 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 320 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 321 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 322 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 323 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 324 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 325 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 326 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 327 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 328 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 329 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 330 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 331 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 332 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 333 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 334 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 335 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 336 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 337 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 338 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 339 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 340 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 341 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 342 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 343 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 344 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 345 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 346 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 347 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 348 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 349 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 350 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 351 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 352 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 353 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 354 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 355 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 356 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 357 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 358 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 359 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 360 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 361 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 362 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 363 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 364 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 365 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 366 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 367 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 368 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 369 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 370 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 371 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 372 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 373 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 374 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 375 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 376 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 377 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 378 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 379 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 380 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 381 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 382 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 383 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 384 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 385 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 386 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 387 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 388 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 389 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 390 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 391 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 392 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 393 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 394 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 395 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 396 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 397 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 398 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 399 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 400 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 401 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 402 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 403 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 404 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 405 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 406 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 407 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 408 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 409 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 410 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 411 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 412 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 413 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 414 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 415 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 416 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 417 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 418 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 419 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 420 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 421 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 422 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 423 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 424 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 425 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 426 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 427 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 428 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 429 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 430 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 431 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 432 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 433 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 434 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 435 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 436 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 437 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 438 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 439 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 440 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 441 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 442 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 443 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 444 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 445 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 446 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 447 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 448 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 449 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 450 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 451 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 452 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 453 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 454 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 455 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 456 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 457 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 458 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 459 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 460 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 461 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 462 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 463 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 464 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 465 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 466 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 467 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 468 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 469 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 470 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 471 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 472 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 473 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 474 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 475 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 476 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 477 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 478 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 479 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 480 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 481 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 482 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 483 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 484 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 485 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 486 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 487 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 488 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 489 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 490 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 491 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 492 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 493 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 494 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 495 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 496 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 497 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 498 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 499 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 500 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 501 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 502 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 503 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 504 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 505 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 506 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 507 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 508 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 509 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 510 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 511 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 512 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 513 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 514 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 515 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 516 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 517 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 518 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 519 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 520 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 521 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 522 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 523 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 524 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 525 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 526 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 527 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 528 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 529 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 530 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 531 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 532 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 533 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 534 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 535 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 536 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 537 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 538 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 539 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 540 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 541 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 542 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 543 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 544 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 545 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 546 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 547 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 548 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 549 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 550 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 551 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 552 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 553 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 554 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 555 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 556 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 557 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 558 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 559 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 560 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 561 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 562 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 563 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 564 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 565 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 566 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 567 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 568 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 569 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 570 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 571 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 572 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 573 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 574 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 575 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 576 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 577 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 578 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 579 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 580 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 581 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 582 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 583 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 584 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 585 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 586 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 587 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 588 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 589 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 590 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 591 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 592 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 593 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 594 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 595 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 596 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 597 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 598 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 599 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 600 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 601 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 602 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 603 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 604 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 605 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 606 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 607 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 608 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 609 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 610 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 611 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 612 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 613 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 614 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 615 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 616 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 617 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 618 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 619 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 620 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 621 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 622 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 623 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 624 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 625 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 626 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
