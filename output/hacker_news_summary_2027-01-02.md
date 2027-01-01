# Hacker News 热门文章摘要 (2027-01-02)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. 我们获得了一份诈骗分子电脑硬盘的完整拷贝

**原文标题**: We got a copy of a scammer's computer drive

**原文链接**: [https://techxplore.com/news/2026-12-scammer-revealed.html](https://techxplore.com/news/2026-12-scammer-revealed.html)

摘要：无法访问该文章链接。（说明：我无法联网，未能读取该网页内容，因此无法提供文章要点与关键信息的摘要；以上仅根据您给出的英文标题进行的翻译，非文章内容概括。）

---

## 12. 如何将一支芭蕾“塞进”64KiB

**原文标题**: How to squeeze a ballet into 64KiB

**原文链接**: [https://arnaud-carre.github.io/2026-12-30-64K-Silhouette/](https://arnaud-carre.github.io/2026-12-30-64K-Silhouette/)

摘要：作者为2026年Revision的Amiga 64KiB Intro竞赛制作了演示《64K-Silhouette》，把代码、rotoscope动画、音乐、字体全部装进一个64KiB的可执行文件，在7MHz的Amiga 500上运行。灵感来自一段旧芭蕾视频，并获作者授权。音乐由Virgill用软合成器AmigaKlang创作，大部分乐器样本在演示启动时由68000实时合成（约17秒），先生成首个样本以便立即开场；采用自研Light Speed Player的micro模式，197KiB的MOD最终仅占不到8KiB。动画用rotoscoping制作：先手工勾勒耗时过长，后改用OpenCV自动提取轮廓，再人工清理噪点。画面为320x180，每帧2个VBL，共1003帧，帧率25Hz。顶点采用增量（delta）编码，超出有符号字节范围时插入顶点。为提升压缩率，作者把数据重排成7条独立字节流，使体积从48,126字节降至46,662字节。其余图形则借鉴SVG的少量绘图命令与贝塞尔曲线构建矢量字体。渲染使用Amiga blitter的线模式与XOR填充，无需判断孔洞归属。

---

## 13. Fil-C 的旧版能力模型

**原文标题**: Fil-C's Legacy Capability Models

**原文链接**: [https://fil-c.org/legacy_capability_models](https://fil-c.org/legacy_capability_models)

摘要：Fil-C 已推出第四代能力模型 InvisiCaps，本文回顾被淘汰的三代。PLUT：256 位指针携带指针、下界、上界与类型，借助 libpas isoheaps 防释放后使用，类型对象可描述柔性数组；缺陷是竞争下不安全（撕裂即失效）、指针臃肿、每次访问都要做类型检查。SideCaps：为解决线程安全，用两个 128 位原子字实现无锁——能力字存指针、上界、类型，边车字存指针、下界、类型；读取时总是信任能力字，若边车字的指针与类型匹配则采信，否则由上界与类型保守推断下界；再用两个额外位处理柔性数组、越界指针与整数装箱等特例；代价是慢约 200 倍、须分配时确定类型、union 直接 panic。MonoCaps：因 SideCaps 过慢而替换，后又因无法处理指针与整数互变的 union 而被 InvisiCaps 取代。PLUT 与 SideCaps 基于 isoheaps 并支持子对象能力，MonoCaps 与 InvisiCaps 改用 GC 并放弃该特性；除 PLUT 到 SideCaps 是巨大退步外，每次迭代都提速。文末还展望了其他可能的能力模型，说明 C 内存安全方案远未被穷尽。

---

## 14. 2026年信

**原文标题**: 2026 Letter

**原文链接**: [https://danwang.co/2026-letter/](https://danwang.co/2026-letter/)

作者以年度回顾的形式探讨AI对个人的洞察力。他参与苏黎世联邦理工学院的一项研究，AI代理汇编出26页个人档案，含住址、电话、家人信息与十年行程；他又以匿名模式提交未刊文稿与日记，AI在250字内、不到一分钟便凭文风认出作者，可见风格即标识，作家必须持续保持出人意料。作者进而借用韦伯《农民成为法国人》中城市精英对乡民“愚昧”的轻蔑，以及詹姆斯·Scott笔下赞米亚山地农民的“不可读性”与“弱者的武器”（拖延、装傻、嘲弄、恶意服从），提出人应当像农民一样面对AI：取其所用、藏其所恶，而非将权力“移交”给AI。他自称四分之三拥护国家与文明、四分之一同情山地农民；更担心的不是AI毁灭人类，而是它被企业、政府或恶人利用，使人变得更蠢，且AI统治未必免于另一种强制。文末以佛教“六根”（视、嗅、声、味、触、意）为框架逐一试论，先谈“视觉”：文化守门人拒用AI，因而无力辨识AI文本，导致劣文充斥媒体与学界。

---

## 15. 冷聚变的梦想中还剩下什么？

**原文标题**: Is there anything left in the dream of cold fusion?

**原文链接**: [https://www.quantamagazine.org/is-there-anything-left-in-the-dream-of-cold-fusion-20261102/](https://www.quantamagazine.org/is-there-anything-left-in-the-dream-of-cold-fusion-20261102/)

摘要：文章回顾1989年冷聚变闹剧——两位化学家宣称常温下实现氢核聚变并释放多余能量，但因无法重复、数据造假而被科学界否定。剑桥哲学家休·普赖斯认为学界对这类“低概率、高后果”议题过于轻率地排斥，并由此推动重新审视。风险投资机构Leitmotif联合创始人马特·特雷维蒂克曾在谷歌主导重估冷聚变，2019年《自然》论文虽未发现核异常，却带动28篇论文，让曾被污名化的“氢化金属”研究去标签化。作者进而发现真正活跃且合法的研究方向：奇异原子。用缪子（质量为电子207倍）、反质子（1800倍）、介子等替代电子，可造出比正常原子小数百至上千倍的“基因改造原子”，内部库仑场增强百万倍，突破施温格极限，用于检验量子电动力学、测量质子半径与中子皮、寻找超出标准模型的新物理。CERN的反质子减速器与ELENA负责慢化粒子；日本中部大学团队首次直接测到缪素氢分子的X射线，形成“套娃分子”。文章还介绍了缪子催化聚变这一“冷聚变”的原本含义——前景有限但拓展物理边界。

---

## 16. 他们在游戏里迷上了种田，如今想把它变成现实

**原文标题**: They got hooked on farming in videogames. Now they're trying to do it for real

**原文链接**: [https://www.wsj.com/business/they-got-hooked-on-farming-in-videogames-now-theyre-trying-to-do-it-for-real-f6dd7474](https://www.wsj.com/business/they-got-hooked-on-farming-in-videogames-now-theyre-trying-to-do-it-for-real-f6dd7474)

摘要：无法访问该文章链接。（该报道为《华尔街日报》付费内容，我无法打开或读取正文。仅从标题判断，文章大致讲述一些玩家受农场经营类电子游戏（如《星露谷物语》《模拟农场》等）吸引，进而在现实中转向农业、尝试真实 farming 的现象；但具体人物、细节和数据无法核实，故不作概括。）

---

## 17. 祝大家2027新年快乐——超级素数年

**原文标题**: Happy Super Prime 2027 New Year to All

**原文链接**: [https://t5k.org/curios/page.php?number_id=6053386](https://t5k.org/curios/page.php?number_id=6053386)

摘要：该文汇集2027年的趣味数论性质。2027是质数，为21世纪首个“安全素数年”，且同时兼具安全、超级与孪生三重身份：2027、2029、(2027−1)/2=1013及π(2027)=307皆为质数；上次出现为179年，下次将到4787年。其他要点：2027年是世界最长实验室实验Pitch Drop Experiment（滴沥青实验）的百年纪念；2027=3²+13²+43²，即三个末位为3的素数平方和；2027=√(1973²−60³)=√(677³−17498²)；九进制表示为2702，是自身的换位数；2^k+0^k+2^k+7^k对k=1、3、5、7均为质数；它是唯一满足n=2^S(n)−2S(n)+1的四位数；作为第307个质数，删去其中的零后得227与37仍为质数；它是最小既能写成15个连续质数之和（101+…+173）又能写成25个连续质数之和（29+…+139）的质数；2027与2029构成孪生素数年。资料来自PrimePages（G. L. Honaker与Reginald McLean）。

---

## 18. 6K 显示器

**原文标题**: 6K Monitors

**原文链接**: [https://etbe.coker.com.au/2027/01/01/6k-monitors/](https://etbe.coker.com.au/2027/01/01/6k-monitors/)

摘要：作者现用 Kogan 40 英寸 5120×2160 显示器，一直想升级，曾考虑 8K 电视当显示器但价格不划算。如今市场上出现多款 32 英寸 6K（6144×3456）显示器：Centrecom 的三星 Odyssey 32 英寸 6K 售 1399 澳元，性价比高；Scorptec 的 LG 同规格售 1999 澳元，主要多了雷电接口，但 USB-C 扩展坞仅约 25 澳元，差价 600 元故选三星更值；华硕同款售 2249 澳元。作者回顾 2017 年以来 4K、5K2K 显示器由贵变廉的过程，希望 6K 成为趋势，两三年内出现类似 4K 的尺寸与价位选择。分辨率方面，32 英寸 6K 的像素密度仅比其旧笔记本高 5%，而现用 ThinkPad T14 的 14 英寸 4K 屏比 6K 高 43%，已接近可用上限。8K 相关的线材、显卡、KVM 等设备已普及，向下兼容 6K 应无问题。ThinkPad T14 Gen1 仅支持 4096×2304@60Hz，Gen2 支持雷电 5K@60Hz，2024 年的 Gen5 才支持 8K@60Hz，作者盼其降价或公司配备时选购。

---

## 19. 铃铛：一款可探测μ子的圣诞挂饰

**原文标题**: The Bell: A Muon Detecting Christmas Ornament

**原文链接**: [https://github.com/idlehandsdev/the-bell](https://github.com/idlehandsdev/the-bell)

摘要：作者自制了一款开源圣诞挂饰，内含两层塑料闪烁体棒与SiPM探测器，每当宇宙线μ子同时穿过两层时，LED闪蓝光并由舵机敲响铜铃。μ子由宇宙线与大气作用产生，寿命仅约2.2微秒，因时间膨胀才能到达地面。电路采用OPA2356放大、TLV3502比较器与峰值保持，将约100纳秒脉冲展宽至20微秒，ESP32-S3在固件中做符合判断（15微秒内双通道同时触发），可过滤背景辐射（多为单通道命中，仅亮红灯提示）。台面速率约每分钟1–2次。仓库含KiCad v1.0与v2.0电路、自制元件库、固件、3D打印CAD及文档。v1.0已制成可用，但存在通道串扰、共用偏置滤波与共用阈值等问题；v2.0加宽2.5毫米，改善串扰、独立阈值与偏置滤波、偏置监测、充电检测与P-FET软开关，但尚未打样测试。设计基于CosmicWatch桌面μ子探测器项目，采用GPL-3.0许可，配有Web仪表盘（http://muonbell.local）支持OTA固件升级。

---

## 20. 赛博朋克35mm胶片下的重庆

**原文标题**: Chongqing on Cyberpunk 35mm

**原文链接**: [https://shellzine.net/chongqing-on-cyberpunk-35mm/](https://shellzine.net/chongqing-on-cyberpunk-35mm/)

摘要：本文为摄影师XEONIQ的重庆影像随笔。重庆原属四川，现为直辖市，人口逾3000万，是全国重要的摩托车与笔记本电脑生产基地，近年因社交媒体营销成为热门旅游城市。作者带着一台Canon T90胶片相机、两支Tokina AT-X变焦镜头和数卷Cyberpunk 800T电影卷（钨丝灯平衡、去除感光保护层）拍摄，记录了当地风貌：高层酒店俯瞰的雾霾江景，嘉陵江与长江交汇、群山环抱的地理格局，雾中若托马斯·利戈蒂小说般的诡异气质；放晴后现代建筑与造型独特的重庆国泰大戏院；夜间高速片颗粒较粗但呈超现实光晕。作者亦提到软性老变焦镜头赋予画面更主观的城市表情、江对岸山间废弃的水泥楼群、单轨交通带来的复古未来感、并存的传统寺庙教堂（如仍在举行弥撒的若瑟堂）与摩天楼群，以及商场内多层“科技有机”园林装置。他还特别介绍南滨路“萤火虫港湾猫猫主题乐园”这一为流浪猫设立的收容公园，收费用于喂养照护，多数猫可领养，希望其他城市借鉴。作者认为旅游噱头之外，只要愿意深入探索，重庆仍有真实有趣之处；偏好步行随走随探而非依赖线上攻略。

---

## 21. Weirdstuff 仓库重新开业

**原文标题**: Weirdstuff Warehouse Reopens

**原文链接**: [https://weirdstuff.com/](https://weirdstuff.com/)

无法访问该文章链接

---

## 22. Show HN：我排版了2.7万本书，做出一个新的文学档案馆

**原文标题**: Show HN: I typeset 27,000 books to make a new literature archive

**原文链接**: [https://whimsy.fm/archive](https://whimsy.fm/archive)

摘要：作者自主完成约2.8万册公版文学作品的排版，建成一个可检索的在线文学档案库，并以此发布Show HN项目。站点支持按书名、作者或合集搜索，也提供A–Z浏览与65部精选经典。内容按题材分类并标注数量，涵盖历史（5,598种）、冒险（3,187种）、文学小说（3,009种）、传记回忆录、经典文学、儿童文学、哲学、浪漫小说、奇幻、诗歌、悬疑等，另设哥特恐怖、时代恐怖、时代小说、时代剧、西部、时代浪漫等细分小众类别。每部作品可“发送到电子阅读器”，并提供OPDS订阅源，便于导入各类阅读设备；部分条目附带音频版本。展示的收录书目包括《小熊维尼》《绿野仙踪》系列、《大卫·科波菲尔》双城记、《白鲸》、《简·爱》、《傲慢与偏见》、《化身博士》、《克马拉佐夫兄弟》、《瓦尔登湖》等公版名作，以及不少中文读者较陌生的英语作家作品。

---

## 23. 闲谈太阳磁通周期

**原文标题**: Rambling about solar flux cycles

**原文链接**: [https://doctorsensei.com/rambling-about-solar-flux-cycles.html](https://doctorsensei.com/rambling-about-solar-flux-cycles.html)

摘要：作者Adam M. Gaweda（自称数学教授、常年画网络漫画）以戏谑口吻写道：2025年发生的种种荒诞事件让他不得不为“世界”思考一个值得集体关注的议题。他提到自己在让学生用人工智能复现快速傅里叶变换时注意到，太阳每隔约十一年会释放更多太阳辐射通量（太阳黑子周期）。他怀疑太阳活动减弱是否与社会上的“世界改变型事件”有关，并质疑太阳黑子周期叠加现代人过度使用屏幕时间，是否引发群体性集体 hysteria，以及新闻热点是否总会在这些“末日霸权”叙事中汇聚。文中还调侃互联网被大公司（如扎克伯格）掌控、对“被取消”的担忧，以及对道格拉斯·亚当斯、特里·普拉切特式英式喜剧的偏爱，并坚持仍称Twitter为Twitter。他呼吁有人研究太阳黑子周期与文化事件的相关性，认为到2032年下一个“扳手事件”时会很重要。文末自嘲滥用商标符号是“新品牌经济”的产物。

---

## 24. 本福特定律

**原文标题**: Benford's Law

**原文链接**: [https://en.wikipedia.org/wiki/Benford%27s_law](https://en.wikipedia.org/wiki/Benford%27s_law)

摘要：本福特定律（又称新组合—本福特定律、异常数定律、首位数字定律）指出，许多真实数据中首位数字更可能是较小的数字：以1开头的约占30.1%，而9仅约4.6%，远低于均匀分布的11.1%。其计算公式为P(d)=log₁₀(1+1/d)，可推广至任意整数底数b≥2，也有关于第n位数字及前n位联合分布的形式。该定律可理解为数据在对数尺度上近似均匀分布：首位为1对应的区间宽于为9的区间。数据显示其适用于电费、街道地址、股价、房价、人口、死亡率、河流长度及各类常数等，且在跨越多个数量级、服从幂律的数据中最准确；而正态分布类数据（如智商、身高）则不满足。定律最早由纽科姆于1881年从对数表磨损现象中发现，1938年本福德用20领域共20229个观测数据加以验证并因此得名（属斯特格勒定律的例证），1995年希尔证明了混合分布情形。解释包括位置记数法结构、克列格尔—卡弗里熵解释、乘法涨落导致的对数正态分布、多重概率分布混合，以及尺度不变性——首位数字分布与所用单位无关，而这恰好唯一对应本福特定律。

---

## 25. 2027年公有领域日：17部新进入公有领域的文学佳作

**原文标题**: Public Domain Day 2027 in Literature

**原文链接**: [https://standardebooks.org/blog/public-domain-day-2027](https://standardebooks.org/blog/public-domain-day-2027)

摘要：每年1月1日是“公有领域日”，部分旧作版权到期后进入公有领域。美国最初依宪法设定版权期限仅28年，但因企业长期游说，现须等95年才解禁，2019年起才重新出现大批作品自由化。2027年1月1日，1931年出版的图书进入美国公有领域，任何人可自由阅读、使用、改编与再创作。Standard Ebooks 网站志愿者已提前制作并推出17部免费电子书，涵盖当年重要作品：伍尔夫意识流集大成之作《波浪》、福克纳突破作《避难所》、赛珍珠普利策奖作《大地》、哈米特代表作《玻璃钥匙》、雷马克战争 sequel《回归》、凯瑟《檐下石影》、克里斯蒂《西塔福德之谜》、塞耶斯《五条红鲱鱼》、沃德豪斯《如果我是你》，以及侦探俱乐部成员接力合著的首部 novels《漂浮的 Admiral》；另有《人猿泰山》《南希·朱弗》《哈迪男孩》等系列作品。公共领域评论网与互联网档案馆也介绍了本年其他进入公有领域的作品。

---

## 26. 漫谈太阳磁通周期

**原文标题**: Rambling about solar flux cycles

**原文链接**: [https://doctorsensei.com/rambling-about-solar-flux-cycles.html](https://doctorsensei.com/rambling-about-solar-flux-cycles.html)

摘要：数学教授亚当·加维达在个人网页上以调侃笔调写道：他布置学生做快速傅里叶变换作业时偶然发现，太阳大约每十一年会经历一次太阳磁通（黑子）活动高峰。他自嘲只是画网络漫画的普通人，既无时间也无资金掌控世界，但若这些涂鸦能让人心平静下来就好；他还坚持只叫“Twitter”，并调侃自己难免会因用错荧光笔颜色而被“取消”。接着他提出疑问：太阳活动减弱是否会与各种“改变世界的现象”、集体性焦虑或歇斯底里相关？媒体热点是否总在周期性地汇聚成“末日叙事”，而过度屏幕时间是否加剧了这一切？他戏称人类是否正走向扎克伯格的《 hyperion 》，并更偏爱《Carrion Comfort》，认为道格拉斯·亚当斯与特里·普拉切特才是科技界真正的精神主宰。他呼吁学界研究黑子周期与文化事件的关联，因为2032年前后或又将出现“变数”。文末自嘲频繁使用™，并称欢迎来到“品牌（新）经济”，附带打赏与反馈说明。

---

## 27. Show HN：用乐高积木探索纽约市

**原文标题**: Show HN: Explore New York City in Lego

**原文链接**: [https://brandonbarker.me/brick-nyc/](https://brandonbarker.me/brick-nyc/)

摘要：这是开发者在 Hacker News 上发布的一个项目展示（Show HN），主题是以乐高积木的风格在网页中呈现纽约市，让用户以“积木版”视角浏览和探索这座城市。帖子正文内容极为简短，只有“NYC NYC”字样与“Loading”（加载中）提示，表明页面主体需先加载模型或图形资源，之后才能显示可交互的乐高纽约场景。作者未附上更多技术实现说明、数据来源或链接，因此除“乐高风格的纽约”这一核心创意外，可获取的公开信息有限；评论区与后续讨论才是了解其实现方式和体验效果的主要途径。

---

## 28. Show HN 项目：数学技能树

**原文标题**: Show HN: Math Skill Trees

**原文链接**: [https://mathy.game/skill-trees](https://mathy.game/skill-trees)

摘要：这是一个名为“数学技能树”的在线学习导航项目（Show HN 展示）。它把庞杂的数学知识拆分成一条条可视化的“技能树”，用户可以按需选择想要学习的方向，既能清楚看到该主题下要学哪些知识点、按什么顺序推进，也能了解这些数学知识在实际场景中的用途与落脚点。项目首页还提供“数学地图”作为总览入口，并按应用领域与知识门类划分路径，包括：机器人（6 条路径）、物理科学（5 条）、机器学习（5 条）、概率与统计（6 条）、微积分（4 条）、代数（6 条）、算术（6 条）、几何（6 条）。其价值在于把“该学什么数学、为什么学、学完能用在哪”这一问题结构化，帮助学习者、工程师和爱好者根据自身目标（如转向机器人或机器学习）快速定位所需数学基础，避免漫无目的地零散学习。

---

## 29. Show HN：Big Wide——一个基于 RSS 构建的社交网络

**原文标题**: Show HN: Big Wide – A social network built on RSS

**原文链接**: [https://bigwide.net/](https://bigwide.net/)

摘要：Big Wide 提出“给 RSS 加上回复按钮”的构想，希望打造去中心化的社交网络：内容托管在个人网站上，没有中间平台，自建服务器简单可行。它在 RSS 基础上扩展了回复、点赞、个人资料、讨论组以及图片和视频源，可直接在阅读器中使用。

现状：Downread 是首个支持 Big Wide 的阅读器，可关注站点、发帖、回复、互动并接收通知，支持卡片与操作，并提供免费托管账号或自有域名（PUPS）；rssmention 实现评论、反应和讨论组；WordPress 插件已可测试；开发者规范和指南已起草完成。尚缺的是更多支持它的阅读器与播客应用、Ghost/Hugo 等 CMS 插件、更多可参与的站点以及代客部署的托管服务。

理念：作者引用 Anil Dash 2012 年“失去的网络”，批评 Twitter 2023 年关闭免费 API、Facebook 对链接收费、Reddit 今年 11 月关闭 RSS，认为 Big Wide 能把控制权交还发布者。相比 Bluesky 与 Mastodon 围绕应用和账号构建，Big Wide 直接建立在已有数百万站点和订阅源的 Web 之上。

参与方式：发布者可开启评论、设置个人资料或卡片式信息流；开发者可为阅读器、播客播放器或 CMS 添加支持；读者可在 Downread 中体验并浏览示例站点，FAQ 亦有解答。

---

## 30. 《奥法尼姆（轮天使）；或，一块电路板上能跳几个天使？》（2025）

**原文标题**: Ophanim; or, How many angels can dance on a circuit board? (2025)

**原文链接**: [https://christianmoe.com/en/blog/2025/Ophanim.html](https://christianmoe.com/en/blog/2025/Ophanim.html)

摘要：所给材料实际并未包含文章正文，页面仅显示“Bot Verification（机器人验证）——正在验证您不是机器人”的提示，属于网站为拦截自动化抓取而设置的人机验证中间页。因此无法获知作者、发布日期之外的任何实质性信息，也无法概括其论点、论据或结论。

从标题本身可作的有限推断是：该文以2025年为背景，借犹太神秘主义（喀巴拉）中的“奥法尼姆”（Ophanim，即“轮天使”，常被视为神的战车之轮、阶级次序中较高位的天使）这一意象，套用西方经典哲学趣题“多少个天使能站在一根针尖上”，并将其置换为“电路板上能跳几个天使”，从而以反问方式引出对天使、意识、灵魂与人工智能、计算、数字生命等议题之间关系的探讨，可能涉及心灵哲学、神学与科技伦理的交叉思考。若需确切要点，须提供通过人机验证后可正常读取的正文内容。

---

