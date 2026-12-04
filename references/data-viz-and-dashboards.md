# 数据图表、地图与遥测
卷 07。查阅顺序为读图问题、数据编码、样式、应用场景。先写单位、分母、时间窗口和来源，图题中的数值须能由数据复算。

## Tufte 去图表垃圾清单
| 问题 | 改动 | 验收 |
|---|---|---|
| 读者要查精确值 | 约 20 项以内先试紧凑表；趋势配 sparkline | 同列单位统一，按读者要比较的量排序 |
| 排名或数量比较难 | 选排序条形/点图；数量条从零起 | 等长差对应等量差 |
| 时间序列互相遮挡 | 末端直标并给文字预留空间，拥挤时用 small multiples | 各分面共享尺度；缺失值留断点 |
| 读数要反复折返图例 | 直接在数据旁写系列名；地图或无法直接标全时保留解码图例 | 黑白阅读仍能认出关键系列 |
| 轴、网格抢眼 | 去上右轴脊、外框与纵网格；精读用水平网格 alpha 0.08–0.12 | 网格轻于数据；重要零点或阈值可见 |
| 数据重复编码 | 删 3D 柱、立体饼、厚阴影与重复标签；双轴改上下对齐图 | 仍然读得到分母、单位、时间与误差 |
| 全部系列抢焦点 | 一色强调一个结论，其余降对比；一般起始图幅约 1.5:1 | 数据标记对比约 3:1，普通文字 4.5:1 |
| 大数字无上下文 | 并列基期、绝对值或变化值；图题写数据支持的发现 | 去掉颜色后能说清何时、与谁比较 |

Cairo 的五项判断可落在这五个问题上：数据真实吗，编码适合问题吗，读者能辨认吗，图中出现了什么规律，这个规律能回答起初的问题吗？

### 渲染器的最小改动
- Recharts 用 `<Line dot={false} strokeWidth={1.5} />`，`<YAxis axisLine={false} tickLine={false} />`；直标就位后移除 Legend。
- ECharts 用 `endLabel`，隐藏多余 splitLine；matplotlib 隐藏 top/right spines；D3/SVG 可取 `stroke-opacity="0.1"` 的辅助线。
- 工具提示用纯文字；动态图过渡 200–500ms ease-out，可直接切换到最终状态。给屏幕阅读器提供单位与数值。

## 三套编辑样式
| 坐标 | 颜色与排版 | 轴和注记 |
|---|---|---|
| Financial Times | 纸 #FFF1E5、墨 #000000、claret #990F3D、Oxford #0F5499、teal #0D7680；标题 Newsreader / Noto Serif SC，标签 Source Sans 3 / Noto Sans SC | 从偏差、相关、排名、分布、时序、构成、数量、空间、流动九种问题中选图形 |
| The Economist | 顶线与左上标记 #E3120B；数据色例 #DB444B、#006BA2、#3EBCD2、#379A8B | 水平主网格 #758D99，y 标签在线上方；来源列左下，原例 75% opacity |
| NYT / Observable Plot | 中性底、数据线优先，数轴文字嵌在图内 | `insetLeft: 36`，`tickSize: 0`，`dx: 38`，`dy: -6`；末值点和零线按内容选用 |

NYT 源骨架（宿主需提供 Observable Plot 及含 Date、Close 字段的 aapl 数据）：

```js
Plot.plot({
  round: true,
  marginLeft: 0, // no left-margin since labels are inset
  x: { label: null, insetLeft: 36 }, // reserve space for inset labels
  marks: [
    Plot.gridY({
      strokeDasharray: "0.75,2", // dashed
      strokeOpacity: 1 // opaque
    }),
    Plot.axisY({
      tickSize: 0, // don't draw ticks
      dx: 38, // offset right
      dy: -6, // offset up
      lineAnchor: "bottom", // draw labels above grid lines
      tickFormat: (d, i, _) => (i === _.length - 1 ? `$${d}` : d)
    }),
    Plot.ruleY([0]),
    Plot.line(aapl, { x: "Date", y: "Close", markerEnd: "dot" })
  ]
})
```

## 色盲友好色板
色板按数据类型选择；有效对比还取决于背景、字号和线宽。类别再加文字、点形或线型。发散色中心对应可解释的零点或基准；缺失值单列。

| 用途 | 色板与精确 Hex | 用法 |
|---|---|---|
| 无序类别 | Okabe–Ito 橙 #E69F00、天蓝 #56B4E9、蓝绿 #009E73、黄 #F0E442、蓝 #0072B2、朱 #D55E00、紫红 #CC79A7、黑 #000000 | 两类先橙/蓝；第三加蓝绿，第四加朱。白底上的黄用于带清楚轮廓的大标记 |
| 无序类别 | Paul Tol Bright：#4477AA #EE6677 #228833 #CCBB44 #66CCEE #AA3377 #BBBBBB | 线图配直标；黑白打印可试 High-Contrast：#004488 #DDAA33 #BB5566 |
| 无序类别 | Dark2：#1b9e77 #d95f02 #7570b3 | 三组配套类别，顺序不携带强度 |
| 连续有序 | Viridis 5：#440154 #3B528B #21918C #5EC962 #FDE725 | 深到浅编码低到高；对数变换必须标出 |
| 连续有序 | Cividis 从 #00224E 到 #FEE838 | 细分档调用完整色标插值；不要拿两端之间的 RGB 直线冒充原曲线 |
| 有序分级 | YlGnBu：#ffffd9 #edf8b1 #c7e9b4 #7fcdbb #41b6c4 #1d91c0 #225ea8 #0c2c84 | 从浅到深；地图按需要另选合适档数 |
| 双向偏差 | RdBu：#b2182b #ef8a62 #fddbc7 #f7f7f7 #d1e5f0 #67a9cf #2166ac | 标出中点；PuOr 五档可取 #e66101 #fdb863 #f7f7f7 #b2abd2 #5e3c99 |

### 白底与黑白打印
- 白底上 #0072B2 的对比度为 5.19:1，#E69F00 为 2.25:1，#F0E442 为 1.32:1。色相可区分与小文字可读是两项独立检查。细线对比不足时加深线色，标签可统一用深墨色。
- 两条趋势可用实线＋圆点、虚线＋方点，并在末端直标名称。没有空间时标在各自距邻线最远的可读点。跨越零点的柱图用方向和正负号编码。
- 检查打印尺寸下的最小点、文字与线宽。只有字段时先交字段映射和中性图题；趋势结论等到能从实际数据计算后再写。

## 制图编码
- 分级设色地图用比例、每人值或每平方千米密度。用 4–7 档标明区间，分母为零或缺失单列；分面共享断点、图例、色标。
- 绝对量用符号面积。半径 `r = rMax × sqrt(value / max)`；两倍数量对应两倍面积。所有时点固定 max 与 rMax。
- 底图道路细化、标签降密，边界只保留解读所需层级。DEM hillshade 样例主光方位 315°、exaggeration 0.5；叠色之后重看数据能否被分辨。

## 金融与长时值守
- 数字右对齐、`font-variant-numeric: tabular-nums`；ID 可用 slashed-zero。涨跌写 +12.5% / -0.86%，配当地市场语义与方向符号。
- 指标层级例：标签 11px/500、主值 28px/600、变化量 12px/500。列头给单位与时区；价格更新不改变列宽。
- pro-terminal 圆角 0–2px、行高 24–28px；modern-pro-dark 行高 28–32px，盘口 24–28px；AlphaSpace 灰蓝底 #0E111A。选一套。
- 八小时工作面板的语义色 chroma ≤0.15。源值如下，实际前背景仍须成对测量。

```css
:root {
  --semantic-success: oklch(60% 0.12 150);
  --semantic-warning: oklch(72% 0.13 75);
  --semantic-danger: oklch(58% 0.15 25);
  --semantic-info: oklch(62% 0.12 240);
}
```

## 健康与活动遥测
- 单人的 Move、Exercise、Stand 才配活动三环。卷内采样：底 #000000，卡 #1C1C1E，环 #FA114F / #92E82A / #1EEAEF；轨道 alpha 0.22。外边距至少等于环间距。
- 图前给时段与总量或均值；VoiceOver 标签读出指标、数值、单位与日期。训练、睡眠与缺测天用明确文字区分。
- WHOOP 坐标用 #0A0A0A 底、#00FF7B 主色、DIN 2014 标签。仅对其 Recovery 分数使用 0–33、34–66、67–100% 三档；这是产品分级，不能外推为临床阈值。
- HRV 按设备、采样窗口与个人 7–30 天滚动基线呈现。不同采样协议分面显示；注明样本不足，切勿把无读数画成零。

## 可复用出图简报
```text
读者在[场景]需要比较[变量]。输入字段为[字段、单位、分母、缺失]。
用[编码]回答[问题]，时间窗为[起止]，比较基准为[基期]。
将[系列]标在[位置]，以[色值与备用形状]强调[有依据的发现]。
保留[单位/来源/必要网格]，交付[代码/静态图/可读表]。
```
