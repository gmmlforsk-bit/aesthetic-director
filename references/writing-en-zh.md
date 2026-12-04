# 中英文写作与微文案
卷 06。先锁作者、受众、文体、事实和编辑幅度，再选一套文体预算。以下计数用于找出要复读的句子；不得用它们判定文本作者。交付时沿用用户语言。

## 事实与声音
- 核对独立信息、否定、时间、数字、比较对象、范围、归因和确定程度。把“可能有关”改为“导致”就是改错事实。
- 有样稿时取句式、词汇密度、叙述距离与标点惯例；保留作者立场。第一人称经历、实测、访谈和引语必须来自材料。
- 标记最重的结构问题再逐句改。删除一段前，记下其唯一信息放在哪里。引用、技术术语和必需的法律或产品名保留原义。

## 英文词表与计数
| 分层 | 触发与动作 |
|---|---|
| Tier 1A | 每次审查 delve / delve into、抽象 landscape、tapestry、beacon、embark、testament to、game-changer、harness。引述原句或字面物体可保留 |
| Tier 1B | 等义时压缩 in order to → to，utilize → use，commence → start，ascertain → find out，endeavor → try，leverage → use |
| Tier 2 | 同段 ≥2 个聚集标记就连读上下文。删夸大与重复，再看句子还剩什么可验证信息 |
| Tier 3 | 令 N 为英文总词数；命中数达到 max(3, floor(N × 0.03))，或 ≥3 个套语堆叠，重写该段。例：200 词阈值为 6 |
| 新写文案 | 无信息的 “in today’s world”, “it’s worth noting”, “stands as a testament”, “evolving landscape”, “Let that sink in.” 目标 0 次 |

卷内常见词串，供全文搜索：

```text
delve, tapestry, testament, underscore, pivotal, intricate, meticulous, garner,
vibrant, bolstered, enduring, interplay, crucial, valuable, exemplify, renowned,
groundbreaking, boasts, nestled, realm, embark, leverage, elevate, unlock,
unleash, harness, robust, seamless, holistic, myriad, plethora, cornerstone,
paradigm, synergy
```

不要把 robust regression 等领域术语误删。把 “a seamless experience” 换成材料支持的具体动作；写不出动作就删。
七种改稿失败分别是虚构亲历、制造紧迫、强设反方、表演坦诚、破折号造势、碎句造势、编造细节。逐项回读改动处。

### 最小改写示例

| 输入 | 可以交付的改稿 | 守住的事实 |
|---|---|---|
| 值得注意的是，该方案可能缩短等待时间，效果尚未验证。 | 这项方案可能缩短等待时间，效果尚未验证。 | 保留“可能”及验证状态 |
| We used robust regression in order to estimate the trend. | We used robust regression to estimate the trend. | 保留统计方法，压缩目的表达 |
| 专家说：“此外，两种方案都还在测试。” | 原样保留引语，必要时仅编辑引语外的衔接。 | 逐字引语不受禁词配额约束 |

## 中文禁词与文体预算
| 用途 | 审稿尺度 |
|---|---|
| 空转的引导词 | 扫描「此外、然而、值得注意的是、需要强调的是、不可忽视」；删除纯铺垫，保留确有必要的转折关系 |
| 借词拔高 | 摘出「彰显、诠释、赋能、映射、折射、标志着」；换成谁做了什么。技术语境的“映射”可直接保留 |
| 代演情绪 | 检查「不禁、油然而生、心潮澎湃、这一刻、仿佛、宛如」；以叙述者能观察到的动作替代 |
| 全文套语 | 新写文案中空泛「综上所述、未来充满无限可能、让我们共同期待、不是 A 而是 B」目标 0 次 |
| 通常散文 | 原卷编辑阈值：必要对照整篇 ≤1 次；破折号每 300–500 字 ≤1 次。超量先读语义 |
| 采用白描规则的小说 | 同句“的”≤2 个；连续成语≤2 个；短动作句可收在 10 字内；一章起伏 2–3 次 |
| 长篇小说的重复母题 | 单意象每千字 ≤1 次，全书核心意象 ≤3 个，标志小动作全书 ≤8 次；原卷对照句上限每章 2 处 |
| 章尾 | 格言收尾全书 ≤3 次，连续两章不重复；最后一个有效动作写完就停 |

### 句长方差
按自然句切分，英文数词、中文数文字字符，标点不计。单段有 n≥3 句时比较长度序列，若需要统计则用 `Σ(Lᵢ−L̄)²/n`。连续三句同长或同构就读出声，调整承载转折或重点的那一句。
示例长度 8、9、8 的总体方差约 0.22；8、18、5 约 30.89。方差只是观察值，原卷没有通用合格线。步骤列表、对仗或刻意复沓可以等长。
检查首词、谓语位置与段尾。即使句长不同，整段反复以“这意味着……”落句仍然单调。语义转折决定停顿，勿为扩大方差拆碎句子。

## UX 与品牌
| 状态 | 必需信息 | 交付例 |
|---|---|---|
| 错误 | 发生了什么、用户结果、可执行恢复动作 | 上传超时。请重新上传文件。按钮「重新上传」 |
| 空状态 | 区分首次为空和搜索无结果；写具体动作 | 「没有匹配的文件」「清除筛选」 |
| 确认 | 对象、影响、能否恢复；按钮写动作 | 确认按钮「删除草稿」，退出按钮「取消」 |
| 加载与成功 | 仅陈述系统已知的状态 | 「正在保存…」与「已保存」由真实状态切换 |

控件为本地化留约 +30% 文字空间。错误原因未知时不要猜；恢复路径必须真实存在。
卷内错误消息骨架：

```text
Write an error message for [describe the scenario].
- Error type: [validation / system / network / permission / not-found]
- Severity: [blocking / degraded / informational]
- User was trying to: [action]
- Recovery options: [what user can do next]
```

品牌声音需要样本时，卷内练习取 5 份好样本与 5 份反例，收敛成 3 条用词/行为规则、10 个宜用/慎用词、3 份带场景的样稿（120–220 个英文词）。实际项目按已有材料提炼。产品发布与错误页可以同一声音、不同情绪强度。

## 小说、对话与诗
- 写场景先选人物当下会注意到的物体。用握力、呼吸、动作中断或视线方向承载情绪。把抽象主题移到有代价的行动中。
- 英文小说修饰词编辑预算是每个名词 1–2 个以内；中文白描样式每句至多一个修饰语。去掉修饰再读，恢复影响事实的词。
- 对话写各自目标与没说出口的要求。遮住人名仍应听出身份；用手边动作改变关系，删双方已知的背景说明。
- 写作坐标由技法构成：省略解释、用物件清单递进、以精确观察做叙事跳接等。选 3–5 个适合本篇的特征即可。
- 诗行的首尾承重。跨行制造迟读，句末停顿提供落脚处。试删首节和末两行；保留造成语义或听感变化的部分。
- 演讲按说话速度与停顿计时，开头 60 秒内呈现具体场景或冲突。把重音留给关键词，最终行动应可被听众复述。

### 英文对白练习原文
```text
Write a dialogue scene between [Character A] and [Character B].
Situation: [describe the conflict or topic]
Subtext: [what they really mean but aren't saying]
Rules:
- No dialogue tags beyond "said" (show emotion through action beats)
- Each character should have a distinct speech pattern
- Include what characters are DOING while talking (body language)
- Build tension — it should escalate
- End on a line that changes everything
Write 15-20 lines of dialogue.
```

## Fountain 与中文特稿
剧本动作行用可拍摄的现在时，列出角色做了什么。晚进早出；对照开场与结尾的关系或价值变化。摄影执行进分镜简报。
Fountain 用 `.` 强制中文场景标题、`@` 标识中文角色、`>` 强制转场、`^` 表示同时对白。英文场景用 INT. 或 EXT.。美式样张 Courier 12pt，动作区左边距 1.5in，对白区 2.5in。

```fountain
.内 修表铺 夜

秒针停在十二。师傅把表推回柜台。

@阿禾
再走一分钟。
```

中文特稿用已有材料中的时地、物件或动作切入，把事实、推断、评论分别归因。背景变化重要时保留年月；“业内认为”找不到来源就收回该断言。编辑已有非虚构时不补现场。
长文选择人物特稿、实测记录、行业解释或评论中的一种结构；每段留一个新事实或推进一步推论。末段停在最后一项发现、行动或有出处的细节上。
