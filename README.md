# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2027-01-02.md)

*最后自动更新时间: 2027-01-02 06:44:10*
## 1. TRELLIS.3：以智能体编排三维生成工作流

**原文标题**: TRELLIS.3

**原文链接**: [https://microsoft.github.io/TRELLIS.3/](https://microsoft.github.io/TRELLIS.3/)

摘要：TRELLIS.3 将三维生成统一为“在指定区域内生成几何”这一类问题：模型只学习在给定目标域 Ω（可覆盖整体体积、表面薄壳、编辑区、部件区或外扩区域）内，依据语义参考（视图、黏土渲染、局部特写、部件掩膜与裁剪）、空间线索（三维锚定的图像特征与点云）以及几何上下文（相邻区块）输出几何场。通过更换目标域与条件，同一套权重即可完成整形状生成、局部编辑、细节精修与独立部件制作，并支持由粗到细的分级网格。模型采用无 VAE 的显式几何表示，每个体素存储到最近表面的位移，可表达开放与非流形结构，位移以单位球面 S³ 上的四维向量编码并直接施加流匹配；生成结果可直接写回并被下一步复用。架构为 3.88B 稀疏 Transformer，结合 Qwen3-VL 与 DINOv3 语义/空间编码、双流交叉注意力、分层打包、局部跳跃连接与内部引导头。推理时创作者或智能体可查看结果、抽取点云、渲染参考视图，从而串联出精修、修复、外扩与部件并行组装等工作流。项目展示 210 例 2048³ 单图生成，并与 TRELLIS.2 等方法对比。

---

## 2. Show HN：OoOpsie——乱序执行流水线模拟器与交互式浏览器

**原文标题**: Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer

**原文链接**: [https://ooopsie.dev/](https://ooopsie.dev/)

摘要：该页面展示了一个名为 OoOpsie 的 CPU 乱序执行（out-of-order）流水线模拟工具，可在浏览器中交互式地探索处理器工作过程。文中多为界面提示文案：模拟器需先“加载处理器”，体积约 2MB，并依赖 JavaScript，若未启用则会提示开启。由于可能在没有显卡加速的情况下用浏览器绘制 3D 视图，画面会变慢并损失部分效果，建议在浏览器设置中开启硬件加速，若已开启则尝试重启浏览器。可切换的查看方式包括“逐周期查看”“流水线示意图”以及下钻到芯片晶体管层面的视图，并提供“填满页面”显示。另有“颜色含义说明”“与……对比”功能，可通过加减号调整对比项，便于用户比较不同配置或指令在流水线中的行为。

---

## 3. 1931年版《烹饪圣经》EPUB 上线，可在手机与电子阅读器阅读

**原文标题**: The 1931 Joy of Cooking’s ePub is ready for your phone or e-reader

**原文链接**: [https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/](https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/)

摘要：互联网档案馆（Internet Archive）为提升馆藏可及性，精选五十部新进入公有领域的文献制作高质量 EPUB，其中包括伊尔玛·S·伦鲍尔所著1931年初版《烹饪圣经》。该版本保留原书龙虾、蒲公英等插图，并提供字号缩放、按禽类或甜点分类的目录导航、与原版印刷一致的页码标记及可点击索引等功能。入选作品既有《大地》（赛珍珠）、《幕间》（伍尔夫）、《一切 passion 已耗尽》（萨克维尔-韦斯特）、《爱的精神》（杜穆里埃）等历来热门之作，也有《诺斯克利夫日记》、《黑无更多》、《M·R·詹姆斯鬼故事集》等档案馆精选的趣味版本。有印刷障碍的合格读者还可申请 DAISY 3.0 有声格式及使用馆藏阅读器阅读；档案馆同时欢迎服务残障人士的组织与专业机构加入资格认证机构计划。文末列出全部五十部新入公有领域并配有 EPUB 的书目，涵盖勃朗特以外的多位作家，如阿加莎·克里斯蒂、多萝西·塞耶斯、Upton Sinclair、弗吉尼亚·伍尔夫等。

---

## 4. 如果瓶颈在于软件需求，而非供给？

**原文标题**: What if the bottleneck is software demand, not supply?

**原文链接**: [https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/)

摘要：作者指出，几十年来人们一直认为软件开发受制于供给侧瓶颈——开发成本高、周期长、不确定性大，只要能把软件做得更快更便宜，被压抑的需求就会自然填补这些产能。但2027年的应用商店数据显示，一场有趣的实验正在发生：应用上架数量增速不断加快，用户需求却几乎没有变化，用户的下载量和使用量并未增长。

这说明真正的瓶颈或许一直在需求侧：可支配的用户注意力有限，所有产品都在争夺这部分有限的受众。因此，即便代码生成速度再快，若需求本身不存在也无济于事，大语言模型再强大也无法凭空创造需求。

作者由此发问：2027年会不会成为业界减少折腾智能体、执行框架和各类“工厂”这些无人需要的东西，转而更多地去理解哪些需求尚未被满足的一年？我们或许不是在寻找解决方案，而是在寻找真正有价值的问题去解决。

---

## 5. localhost 自带自动子域名

**原文标题**: localhost has automatic subdomains

**原文链接**: [https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/)

摘要：作者分享了一个近期才发现的实用小知识：localhost 支持自动解析任意子域名，无论是 anything.localhost，还是更深层的 many.nested.subdomains.localhost，都会统一解析到 127.0.0.1。这一特性对于开发涉及多个域名的非小型 Web 应用、站点或服务尤为方便：一方面无需修改 /etc/hosts 等系统配置来逐一添加域名映射；另一方面，现代浏览器将这些 .localhost 域名视为安全上下文，即使不启用 HTTPS 也能正常使用依赖安全环境的功能（如 Service Worker、Cookie 安全属性、部分新 API 等），开发者不必再为本地 HTTPS 证书而折腾。也就是说，本地多域名调试可以像在生产环境的 HTTPS 下一样直接运行。文章最后附上新年祝福。

---

## 6. 1983年的意大利电台：一次技术对谈

**原文标题**: Italian Radio 1983: A technical discussion

**原文链接**: [https://nihilarity.com/reconstructing-rock-time/](https://nihilarity.com/reconstructing-rock-time/)

摘要：1983年夏，一名十岁加拿大男孩在佛罗伦萨用Radio Shack收录机把一小时意大利电台歌曲录进磁带，中途停切121次，还用麦克风录下自己说话。约2000年他把唯一磁带用CoolEdit转成CD，降噪去了嘶声却留下“咕哝”伪影，原带随后遗失。2016年他重新辨认曲目并晒到Reddit，遂决定复刻：保留1983年的原始时序（哪怕电台转盘走快），让干净的数字副本变速去迎合磁带，并追求“最大抵消”级同步。AI助手Claude协助测量与制作：以反相抵消检验同步，发现部分数字副本相位反转或有缺陷；借神经网络分离人声与音乐以削弱伪影，并重新加入嘶声；用高低通滤波、压缩与统一音色，让现代音源贴近FM收音机质感。识别曲目时因速度偏差超4%而多次变速重试。片尾更发现DJ同时叠放两首歌（Steel Mind《Bad Passion》与Chas Jankel《Glad to Know You》）。项目历时五周，成果发布于italianradio1983.com，可在词句中无缝切换1983与2026两版。

---

## 7. 仅用18 KiB的C代码，不用AI也能检测语音

**原文标题**: Detecting speech without AI in just 18 KiB of C

**原文链接**: [https://arxiv.org/abs/2612.49265](https://arxiv.org/abs/2612.49265)

code-vad是一个用1532行C99实现的纯代码、完全可审查的16 kHz流式语音活动检测器，不含神经网络、外部运行时和逐帧堆分配。库体仅17.9 KiB，约为Silero v5权重的0.79%，比TEN VAD小17.1倍、比WebRTC VAD小2.8倍；按10 ms帧因果运行，纯C实时率0.00125（单核801倍实时）。全部可学习状态压缩为857个闭式高斯参数（1.29 KiB）：8维Fisher子空间中的13类正则化QDA评分器，配合白化音高运动、8次谐波相位声码器与最小统计噪声线索，外接两状态HMM。在冻结开发集上（基线未调参），FA@5%为0.0777，远低于TEN VAD（0.2508）与WebRTC（0.5624/0.4991）；FA@5%与ROC-AUC（0.9764对0.9684）与Silero v5相当，FA@1%优于一倍以上，歌声误报低2.7倍，起止延迟70/60毫秒。借助2244段外部消融，作者用声学不变性、快慢时间尺度解耦与多模态几何（13个球面高斯即可恢复72.5%的LDA→QDA增益）解释流式VAD原理，并指出神经模型仍领先之处（真实场景AUC 0.850对0.902，babble 0.724对0.779）。

---

## 8. Helios（YC F26）在波士顿招聘创始工程师

**原文标题**: Helios (YC F26) Is Hiring a Founding Engineer in Boston

**原文链接**: [https://www.heliosinc.ai/engineer](https://www.heliosinc.ai/engineer)

Helios是聚焦健康与长寿的“人类增强”公司，由三位哈佛医学院医生科学家（两位曾开创CRISPR诊断）创立，种子轮获Y Combinator与Formation投资。其居家检测一次采血可测逾1000项生物标志物，数据用于训练Helios基础模型（HFM），年内将推出首批干预产品。

现招聘唯一全职的创始工程师，常驻波士顿（可远程）。职责包括：会员产品与官网（下单、试剂盒寄送、结果解读、LLM智能体与评估）、后端与可观测性、HIPAA级数据安全、模型规模化推理、数据与训练基础设施及模型训练验证。

要求4年以上生产系统经验，有消费级健康产品经历者优先，至少一项深度专长；需具备Python后端、LLM工程、React/TypeScript与数据安全实操能力，善用AI工具、学习快、执行力强。待遇为薪资加可观股权；面试含三位创始人面谈与一周带薪试工，作品与简历发至hello@heliosinc.ai。

---

## 9. 新版 Claude 似乎更愿意实现用户追踪

**原文标题**: Newer Claude seems more willing to implement user tracking

**原文链接**: [https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking)

摘要：无法访问该文章链接。

---

## 10. BigTime——大规模时间服务提供商的特征刻画

**原文标题**: BigTime – Characterizing Large Time Service Providers

**原文链接**: [https://dl.acm.org/doi/abs/10.1145/3856960](https://dl.acm.org/doi/abs/10.1145/3856960)

无法访问该文章链接

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2027-01-02](output/hacker_news_summary_2027-01-02.md) |
| 2 | [2027-01-01](output/hacker_news_summary_2027-01-01.md) |
| 3 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 4 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 5 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 6 | [2026-12-28](output/hacker_news_summary_2026-12-28.md) |
| 7 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 8 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 9 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 10 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 11 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 12 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 13 | [2026-12-21](output/hacker_news_summary_2026-12-21.md) |
| 14 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 15 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 16 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 17 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 18 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 19 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 20 | [2026-12-14](output/hacker_news_summary_2026-12-14.md) |
| 21 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 22 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 23 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 24 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 25 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 26 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 27 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 28 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 29 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 30 | [2026-12-04](output/hacker_news_summary_2026-12-04.md) |
| 31 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 32 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 33 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 34 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 35 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 36 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 37 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 38 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 39 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 40 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 41 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 42 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 43 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 44 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 45 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 46 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 47 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 48 | [2026-11-16](output/hacker_news_summary_2026-11-16.md) |
| 49 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 50 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 51 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 52 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 53 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 54 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 55 | [2026-11-09](output/hacker_news_summary_2026-11-09.md) |
| 56 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 57 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 58 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 59 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 60 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 61 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 62 | [2026-11-02](output/hacker_news_summary_2026-11-02.md) |
| 63 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 64 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 65 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 66 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 67 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 68 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 69 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 70 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 71 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 72 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 73 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 74 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 75 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 76 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 77 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 78 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 79 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 80 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 81 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 82 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 83 | [2026-10-12](output/hacker_news_summary_2026-10-12.md) |
| 84 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 85 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 86 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 87 | [2026-10-08](output/hacker_news_summary_2026-10-08.md) |
| 88 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 89 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 90 | [2026-10-05](output/hacker_news_summary_2026-10-05.md) |
| 91 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 92 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 93 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 94 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 95 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 96 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 97 | [2026-09-28](output/hacker_news_summary_2026-09-28.md) |
| 98 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 99 | [2026-09-26](output/hacker_news_summary_2026-09-26.md) |
| 100 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 101 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 102 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 103 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 104 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 105 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 106 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 107 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 108 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 109 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 110 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 111 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 112 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 113 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 114 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 115 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 116 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 117 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 118 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 119 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 120 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 121 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 122 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 123 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 124 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 125 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 126 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 127 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 128 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 129 | [2026-08-27](output/hacker_news_summary_2026-08-27.md) |
| 130 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 131 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 132 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 133 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 134 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 135 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 136 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 137 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 138 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 139 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 140 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 141 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 142 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 143 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 144 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 145 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 146 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 147 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 148 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 149 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 150 | [2026-08-06](output/hacker_news_summary_2026-08-06.md) |
| 151 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 152 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 153 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 154 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 155 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 156 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 157 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 158 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 159 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 160 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 161 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 162 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 163 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 164 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 165 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 166 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 167 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 168 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 169 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 170 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 171 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 172 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 173 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 174 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 175 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 176 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 177 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 178 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 179 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 180 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 181 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 182 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 183 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 184 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 185 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 186 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 187 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 188 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 189 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 190 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 191 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 192 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 193 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 194 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 195 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 196 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 197 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 198 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 199 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 200 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 201 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 202 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 203 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 204 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 205 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 206 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 207 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 208 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 209 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 210 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 211 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 212 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 213 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 214 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 215 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 216 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 217 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 218 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 219 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 220 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 221 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 222 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 223 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 224 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 225 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 226 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 227 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 228 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 229 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 230 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 231 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 232 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 233 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 234 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 235 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 236 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 237 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 238 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 239 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 240 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 241 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 242 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 243 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 244 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 245 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 246 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 247 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 248 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 249 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 250 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 251 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 252 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 253 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 254 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 255 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 256 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 257 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 258 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 259 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 260 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 261 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 262 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 263 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 264 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 265 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 266 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 267 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 268 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 269 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 270 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 271 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 272 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 273 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 274 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 275 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 276 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 277 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 278 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 279 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 280 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 281 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 282 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 283 | [2026-03-24](output/hacker_news_summary_2026-03-24.md) |
| 284 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 285 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 286 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 287 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 288 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 289 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 290 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 291 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 292 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 293 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 294 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 295 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 296 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 297 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 298 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 299 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 300 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 301 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 302 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 303 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 304 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 305 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 306 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 307 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 308 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 309 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 310 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 311 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 312 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 313 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 314 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 315 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 316 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 317 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 318 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 319 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 320 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 321 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 322 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 323 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 324 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 325 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 326 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 327 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 328 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 329 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 330 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 331 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 332 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 333 | [2026-02-02](output/hacker_news_summary_2026-02-02.md) |
| 334 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 335 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 336 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 337 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 338 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 339 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 340 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 341 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 342 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 343 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 344 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 345 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 346 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 347 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 348 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 349 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 350 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 351 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 352 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 353 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 354 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 355 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 356 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 357 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 358 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 359 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 360 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 361 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 362 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 363 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 364 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 365 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 366 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 367 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 368 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 369 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 370 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 371 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 372 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 373 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 374 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 375 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 376 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 377 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 378 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 379 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 380 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 381 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 382 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 383 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 384 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 385 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 386 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 387 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 388 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 389 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 390 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 391 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 392 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 393 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 394 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 395 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 396 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 397 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 398 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 399 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 400 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 401 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 402 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 403 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 404 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 405 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 406 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 407 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 408 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 409 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 410 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 411 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 412 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 413 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 414 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 415 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 416 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 417 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 418 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 419 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
| 420 | [2025-11-05](output/hacker_news_summary_2025-11-05.md) |
| 421 | [2025-11-04](output/hacker_news_summary_2025-11-04.md) |
| 422 | [2025-11-03](output/hacker_news_summary_2025-11-03.md) |
| 423 | [2025-11-02](output/hacker_news_summary_2025-11-02.md) |
| 424 | [2025-11-01](output/hacker_news_summary_2025-11-01.md) |
| 425 | [2025-10-31](output/hacker_news_summary_2025-10-31.md) |
| 426 | [2025-10-30](output/hacker_news_summary_2025-10-30.md) |
| 427 | [2025-10-29](output/hacker_news_summary_2025-10-29.md) |
| 428 | [2025-10-27](output/hacker_news_summary_2025-10-27.md) |
| 429 | [2025-10-26](output/hacker_news_summary_2025-10-26.md) |
| 430 | [2025-10-25](output/hacker_news_summary_2025-10-25.md) |
| 431 | [2025-10-24](output/hacker_news_summary_2025-10-24.md) |
| 432 | [2025-10-23](output/hacker_news_summary_2025-10-23.md) |
| 433 | [2025-10-22](output/hacker_news_summary_2025-10-22.md) |
| 434 | [2025-10-21](output/hacker_news_summary_2025-10-21.md) |
| 435 | [2025-10-20](output/hacker_news_summary_2025-10-20.md) |
| 436 | [2025-10-19](output/hacker_news_summary_2025-10-19.md) |
| 437 | [2025-10-18](output/hacker_news_summary_2025-10-18.md) |
| 438 | [2025-10-17](output/hacker_news_summary_2025-10-17.md) |
| 439 | [2025-10-16](output/hacker_news_summary_2025-10-16.md) |
| 440 | [2025-10-15](output/hacker_news_summary_2025-10-15.md) |
| 441 | [2025-10-14](output/hacker_news_summary_2025-10-14.md) |
| 442 | [2025-10-13](output/hacker_news_summary_2025-10-13.md) |
| 443 | [2025-10-12](output/hacker_news_summary_2025-10-12.md) |
| 444 | [2025-10-11](output/hacker_news_summary_2025-10-11.md) |
| 445 | [2025-10-10](output/hacker_news_summary_2025-10-10.md) |
| 446 | [2025-10-09](output/hacker_news_summary_2025-10-09.md) |
| 447 | [2025-10-08](output/hacker_news_summary_2025-10-08.md) |
| 448 | [2025-10-07](output/hacker_news_summary_2025-10-07.md) |
| 449 | [2025-10-06](output/hacker_news_summary_2025-10-06.md) |
| 450 | [2025-10-05](output/hacker_news_summary_2025-10-05.md) |
| 451 | [2025-10-04](output/hacker_news_summary_2025-10-04.md) |
| 452 | [2025-10-03](output/hacker_news_summary_2025-10-03.md) |
| 453 | [2025-10-02](output/hacker_news_summary_2025-10-02.md) |
| 454 | [2025-10-01](output/hacker_news_summary_2025-10-01.md) |
| 455 | [2025-09-30](output/hacker_news_summary_2025-09-30.md) |
| 456 | [2025-09-29](output/hacker_news_summary_2025-09-29.md) |
| 457 | [2025-09-28](output/hacker_news_summary_2025-09-28.md) |
| 458 | [2025-09-27](output/hacker_news_summary_2025-09-27.md) |
| 459 | [2025-09-26](output/hacker_news_summary_2025-09-26.md) |
| 460 | [2025-09-25](output/hacker_news_summary_2025-09-25.md) |
| 461 | [2025-09-24](output/hacker_news_summary_2025-09-24.md) |
| 462 | [2025-09-23](output/hacker_news_summary_2025-09-23.md) |
| 463 | [2025-09-22](output/hacker_news_summary_2025-09-22.md) |
| 464 | [2025-09-21](output/hacker_news_summary_2025-09-21.md) |
| 465 | [2025-09-20](output/hacker_news_summary_2025-09-20.md) |
| 466 | [2025-09-19](output/hacker_news_summary_2025-09-19.md) |
| 467 | [2025-09-18](output/hacker_news_summary_2025-09-18.md) |
| 468 | [2025-09-17](output/hacker_news_summary_2025-09-17.md) |
| 469 | [2025-09-16](output/hacker_news_summary_2025-09-16.md) |
| 470 | [2025-09-15](output/hacker_news_summary_2025-09-15.md) |
| 471 | [2025-09-14](output/hacker_news_summary_2025-09-14.md) |
| 472 | [2025-09-13](output/hacker_news_summary_2025-09-13.md) |
| 473 | [2025-09-12](output/hacker_news_summary_2025-09-12.md) |
| 474 | [2025-09-11](output/hacker_news_summary_2025-09-11.md) |
| 475 | [2025-09-10](output/hacker_news_summary_2025-09-10.md) |
| 476 | [2025-09-09](output/hacker_news_summary_2025-09-09.md) |
| 477 | [2025-09-08](output/hacker_news_summary_2025-09-08.md) |
| 478 | [2025-09-07](output/hacker_news_summary_2025-09-07.md) |
| 479 | [2025-09-06](output/hacker_news_summary_2025-09-06.md) |
| 480 | [2025-09-05](output/hacker_news_summary_2025-09-05.md) |
| 481 | [2025-09-04](output/hacker_news_summary_2025-09-04.md) |
| 482 | [2025-09-03](output/hacker_news_summary_2025-09-03.md) |
| 483 | [2025-09-02](output/hacker_news_summary_2025-09-02.md) |
| 484 | [2025-09-01](output/hacker_news_summary_2025-09-01.md) |
| 485 | [2025-08-31](output/hacker_news_summary_2025-08-31.md) |
| 486 | [2025-08-30](output/hacker_news_summary_2025-08-30.md) |
| 487 | [2025-08-29](output/hacker_news_summary_2025-08-29.md) |
| 488 | [2025-08-28](output/hacker_news_summary_2025-08-28.md) |
| 489 | [2025-08-27](output/hacker_news_summary_2025-08-27.md) |
| 490 | [2025-08-26](output/hacker_news_summary_2025-08-26.md) |
| 491 | [2025-08-25](output/hacker_news_summary_2025-08-25.md) |
| 492 | [2025-08-24](output/hacker_news_summary_2025-08-24.md) |
| 493 | [2025-08-23](output/hacker_news_summary_2025-08-23.md) |
| 494 | [2025-08-22](output/hacker_news_summary_2025-08-22.md) |
| 495 | [2025-08-21](output/hacker_news_summary_2025-08-21.md) |
| 496 | [2025-08-20](output/hacker_news_summary_2025-08-20.md) |
| 497 | [2025-08-19](output/hacker_news_summary_2025-08-19.md) |
| 498 | [2025-08-18](output/hacker_news_summary_2025-08-18.md) |
| 499 | [2025-08-17](output/hacker_news_summary_2025-08-17.md) |
| 500 | [2025-08-16](output/hacker_news_summary_2025-08-16.md) |
| 501 | [2025-08-15](output/hacker_news_summary_2025-08-15.md) |
| 502 | [2025-08-14](output/hacker_news_summary_2025-08-14.md) |
| 503 | [2025-08-13](output/hacker_news_summary_2025-08-13.md) |
| 504 | [2025-08-12](output/hacker_news_summary_2025-08-12.md) |
| 505 | [2025-08-11](output/hacker_news_summary_2025-08-11.md) |
| 506 | [2025-08-10](output/hacker_news_summary_2025-08-10.md) |
| 507 | [2025-08-09](output/hacker_news_summary_2025-08-09.md) |
| 508 | [2025-08-08](output/hacker_news_summary_2025-08-08.md) |
| 509 | [2025-08-07](output/hacker_news_summary_2025-08-07.md) |
| 510 | [2025-08-06](output/hacker_news_summary_2025-08-06.md) |
| 511 | [2025-08-05](output/hacker_news_summary_2025-08-05.md) |
| 512 | [2025-08-04](output/hacker_news_summary_2025-08-04.md) |
| 513 | [2025-08-03](output/hacker_news_summary_2025-08-03.md) |
| 514 | [2025-08-02](output/hacker_news_summary_2025-08-02.md) |
| 515 | [2025-08-01](output/hacker_news_summary_2025-08-01.md) |
| 516 | [2025-07-31](output/hacker_news_summary_2025-07-31.md) |
| 517 | [2025-07-30](output/hacker_news_summary_2025-07-30.md) |
| 518 | [2025-07-29](output/hacker_news_summary_2025-07-29.md) |
| 519 | [2025-07-28](output/hacker_news_summary_2025-07-28.md) |
| 520 | [2025-07-27](output/hacker_news_summary_2025-07-27.md) |
| 521 | [2025-07-26](output/hacker_news_summary_2025-07-26.md) |
| 522 | [2025-07-25](output/hacker_news_summary_2025-07-25.md) |
| 523 | [2025-07-24](output/hacker_news_summary_2025-07-24.md) |
| 524 | [2025-07-23](output/hacker_news_summary_2025-07-23.md) |
| 525 | [2025-07-22](output/hacker_news_summary_2025-07-22.md) |
| 526 | [2025-07-21](output/hacker_news_summary_2025-07-21.md) |
| 527 | [2025-07-20](output/hacker_news_summary_2025-07-20.md) |
| 528 | [2025-07-19](output/hacker_news_summary_2025-07-19.md) |
| 529 | [2025-07-18](output/hacker_news_summary_2025-07-18.md) |
| 530 | [2025-07-17](output/hacker_news_summary_2025-07-17.md) |
| 531 | [2025-07-16](output/hacker_news_summary_2025-07-16.md) |
| 532 | [2025-07-15](output/hacker_news_summary_2025-07-15.md) |
| 533 | [2025-07-14](output/hacker_news_summary_2025-07-14.md) |
| 534 | [2025-07-13](output/hacker_news_summary_2025-07-13.md) |
| 535 | [2025-07-12](output/hacker_news_summary_2025-07-12.md) |
| 536 | [2025-07-11](output/hacker_news_summary_2025-07-11.md) |
| 537 | [2025-07-10](output/hacker_news_summary_2025-07-10.md) |
| 538 | [2025-07-09](output/hacker_news_summary_2025-07-09.md) |
| 539 | [2025-07-08](output/hacker_news_summary_2025-07-08.md) |
| 540 | [2025-07-07](output/hacker_news_summary_2025-07-07.md) |
| 541 | [2025-07-06](output/hacker_news_summary_2025-07-06.md) |
| 542 | [2025-07-05](output/hacker_news_summary_2025-07-05.md) |
| 543 | [2025-07-04](output/hacker_news_summary_2025-07-04.md) |
| 544 | [2025-07-03](output/hacker_news_summary_2025-07-03.md) |
| 545 | [2025-07-02](output/hacker_news_summary_2025-07-02.md) |
| 546 | [2025-07-01](output/hacker_news_summary_2025-07-01.md) |
| 547 | [2025-06-30](output/hacker_news_summary_2025-06-30.md) |
| 548 | [2025-06-29](output/hacker_news_summary_2025-06-29.md) |
| 549 | [2025-06-28](output/hacker_news_summary_2025-06-28.md) |
| 550 | [2025-06-27](output/hacker_news_summary_2025-06-27.md) |
| 551 | [2025-06-26](output/hacker_news_summary_2025-06-26.md) |
| 552 | [2025-06-25](output/hacker_news_summary_2025-06-25.md) |
| 553 | [2025-06-24](output/hacker_news_summary_2025-06-24.md) |
| 554 | [2025-06-23](output/hacker_news_summary_2025-06-23.md) |
| 555 | [2025-06-22](output/hacker_news_summary_2025-06-22.md) |
| 556 | [2025-06-21](output/hacker_news_summary_2025-06-21.md) |
| 557 | [2025-06-20](output/hacker_news_summary_2025-06-20.md) |
| 558 | [2025-06-19](output/hacker_news_summary_2025-06-19.md) |
| 559 | [2025-06-18](output/hacker_news_summary_2025-06-18.md) |
| 560 | [2025-06-17](output/hacker_news_summary_2025-06-17.md) |
| 561 | [2025-06-16](output/hacker_news_summary_2025-06-16.md) |
| 562 | [2025-06-15](output/hacker_news_summary_2025-06-15.md) |
| 563 | [2025-06-14](output/hacker_news_summary_2025-06-14.md) |
| 564 | [2025-06-13](output/hacker_news_summary_2025-06-13.md) |
| 565 | [2025-06-12](output/hacker_news_summary_2025-06-12.md) |
| 566 | [2025-06-11](output/hacker_news_summary_2025-06-11.md) |
| 567 | [2025-06-10](output/hacker_news_summary_2025-06-10.md) |
| 568 | [2025-06-09](output/hacker_news_summary_2025-06-09.md) |
| 569 | [2025-06-08](output/hacker_news_summary_2025-06-08.md) |
| 570 | [2025-06-07](output/hacker_news_summary_2025-06-07.md) |
| 571 | [2025-06-06](output/hacker_news_summary_2025-06-06.md) |
| 572 | [2025-06-05](output/hacker_news_summary_2025-06-05.md) |
| 573 | [2025-06-04](output/hacker_news_summary_2025-06-04.md) |
| 574 | [2025-06-03](output/hacker_news_summary_2025-06-03.md) |
| 575 | [2025-06-02](output/hacker_news_summary_2025-06-02.md) |
| 576 | [2025-06-01](output/hacker_news_summary_2025-06-01.md) |
| 577 | [2025-05-31](output/hacker_news_summary_2025-05-31.md) |
| 578 | [2025-05-30](output/hacker_news_summary_2025-05-30.md) |
| 579 | [2025-05-29](output/hacker_news_summary_2025-05-29.md) |
| 580 | [2025-05-28](output/hacker_news_summary_2025-05-28.md) |
| 581 | [2025-05-27](output/hacker_news_summary_2025-05-27.md) |
| 582 | [2025-05-26](output/hacker_news_summary_2025-05-26.md) |
| 583 | [2025-05-25](output/hacker_news_summary_2025-05-25.md) |
| 584 | [2025-05-24](output/hacker_news_summary_2025-05-24.md) |
| 585 | [2025-05-23](output/hacker_news_summary_2025-05-23.md) |
| 586 | [2025-05-22](output/hacker_news_summary_2025-05-22.md) |
| 587 | [2025-05-21](output/hacker_news_summary_2025-05-21.md) |
| 588 | [2025-05-20](output/hacker_news_summary_2025-05-20.md) |
| 589 | [2025-05-19](output/hacker_news_summary_2025-05-19.md) |
| 590 | [2025-05-18](output/hacker_news_summary_2025-05-18.md) |
| 591 | [2025-05-17](output/hacker_news_summary_2025-05-17.md) |
| 592 | [2025-05-16](output/hacker_news_summary_2025-05-16.md) |
| 593 | [2025-05-15](output/hacker_news_summary_2025-05-15.md) |
| 594 | [2025-05-14](output/hacker_news_summary_2025-05-14.md) |
| 595 | [2025-05-13](output/hacker_news_summary_2025-05-13.md) |
| 596 | [2025-05-12](output/hacker_news_summary_2025-05-12.md) |
| 597 | [2025-05-11](output/hacker_news_summary_2025-05-11.md) |
| 598 | [2025-05-10](output/hacker_news_summary_2025-05-10.md) |
| 599 | [2025-05-09](output/hacker_news_summary_2025-05-09.md) |
| 600 | [2025-05-08](output/hacker_news_summary_2025-05-08.md) |
| 601 | [2025-05-07](output/hacker_news_summary_2025-05-07.md) |
| 602 | [2025-05-06](output/hacker_news_summary_2025-05-06.md) |
| 603 | [2025-05-05](output/hacker_news_summary_2025-05-05.md) |
| 604 | [2025-05-04](output/hacker_news_summary_2025-05-04.md) |
| 605 | [2025-05-03](output/hacker_news_summary_2025-05-03.md) |
| 606 | [2025-05-02](output/hacker_news_summary_2025-05-02.md) |
| 607 | [2025-05-01](output/hacker_news_summary_2025-05-01.md) |
| 608 | [2025-04-30](output/hacker_news_summary_2025-04-30.md) |
| 609 | [2025-04-29](output/hacker_news_summary_2025-04-29.md) |
| 610 | [2025-04-28](output/hacker_news_summary_2025-04-28.md) |
| 611 | [2025-04-27](output/hacker_news_summary_2025-04-27.md) |
| 612 | [2025-04-26](output/hacker_news_summary_2025-04-26.md) |
| 613 | [2025-04-25](output/hacker_news_summary_2025-04-25.md) |
| 614 | [2025-04-24](output/hacker_news_summary_2025-04-24.md) |
| 615 | [2025-04-23](output/hacker_news_summary_2025-04-23.md) |
| 616 | [2025-04-22](output/hacker_news_summary_2025-04-22.md) |
| 617 | [2025-04-21](output/hacker_news_summary_2025-04-21.md) |
| 618 | [2025-04-20](output/hacker_news_summary_2025-04-20.md) |
| 619 | [2025-04-19](output/hacker_news_summary_2025-04-19.md) |
| 620 | [2025-04-18](output/hacker_news_summary_2025-04-18.md) |
| 621 | [2025-04-17](output/hacker_news_summary_2025-04-17.md) |
| 622 | [2025-04-16](output/hacker_news_summary_2025-04-16.md) |
| 623 | [2025-04-15](output/hacker_news_summary_2025-04-15.md) |
| 624 | [2025-04-14](output/hacker_news_summary_2025-04-14.md) |
| 625 | [2025-04-13](output/hacker_news_summary_2025-04-13.md) |
| 626 | [2025-04-12](output/hacker_news_summary_2025-04-12.md) |
| 627 | [2025-04-11](output/hacker_news_summary_2025-04-11.md) |
| 628 | [2025-04-09](output/hacker_news_summary_2025-04-09.md) |
| 629 | [2025-04-08](output/hacker_news_summary_2025-04-08.md) |
| 630 | [2025-04-07](output/hacker_news_summary_2025-04-07.md) |
| 631 | [2025-04-06](output/hacker_news_summary_2025-04-06.md) |
| 632 | [2025-04-05](output/hacker_news_summary_2025-04-05.md) |
| 633 | [2025-04-04](output/hacker_news_summary_2025-04-04.md) |
| 634 | [2025-04-03](output/hacker_news_summary_2025-04-03.md) |
| 635 | [2025-04-02](output/hacker_news_summary_2025-04-02.md) |
| 636 | [2025-04-01](output/hacker_news_summary_2025-04-01.md) |
| 637 | [2025-03-31](output/hacker_news_summary_2025-03-31.md) |
| 638 | [2025-03-30](output/hacker_news_summary_2025-03-30.md) |
| 639 | [2025-03-29](output/hacker_news_summary_2025-03-29.md) |
| 640 | [2025-03-28](output/hacker_news_summary_2025-03-28.md) |
| 641 | [2025-03-27](output/hacker_news_summary_2025-03-27.md) |
| 642 | [2025-03-26](output/hacker_news_summary_2025-03-26.md) |
| 643 | [2025-03-25](output/hacker_news_summary_2025-03-25.md) |
| 644 | [2025-03-24](output/hacker_news_summary_2025-03-24.md) |
| 645 | [2025-03-23](output/hacker_news_summary_2025-03-23.md) |
| 646 | [2025-03-22](output/hacker_news_summary_2025-03-22.md) |
| 647 | [2025-03-21](output/hacker_news_summary_2025-03-21.md) |
| 648 | [2025-03-20](output/hacker_news_summary_2025-03-20.md) |
| 649 | [2025-03-19](output/hacker_news_summary_2025-03-19.md) |
