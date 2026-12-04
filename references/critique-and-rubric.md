# 风格反推、证据评分与二次迭代
卷 09。常规制作先读「快速自检」。评审委托从「领域验收」找证据。反推委托直接读「从参照物反推」。

## 快速自检

1. 对齐交付物。提示词可粘贴，代码接得上宿主，文案保留事实；用户指定的格式、语言、数量均满足。
2. 只选本次媒介的一项可观察检查。UI 查实际主操作，照片查主光与反射，视频查跨镜连续，图表查数据编码，文字查归因与语气，材质查颜色空间与通道。
3. 达标即交付。有缺陷则针对一个位置修订，回看同一位置并确认原约束仍成立。没有渲染时只评提示词或源码中能观察的属性。

这三步在内部完成。对未生成的图像不打视觉分；数值扣分仅在用户明确要给实际插画或渲染评分时启用。

## 从参照物反推
1. 图像逐项辨认 subject、setting、camera、lighting、style、composition。先记录画面中可以指出位置的物体、材质、边缘与阴影。
2. 由遮挡次序推构图，由反射形状推光源面积，由阴影边界推软硬。仅凭图像通常无法确定镜头型号、精确焦距或灯具；将估计标为 inferred。
3. 颜色可采样时填 Hex 和 RGB，指出取样区域；无像素采样时只给估计色。区分高光、中间调和暗部，记录综合色偏与对比。
4. 将观察落到一个可生成的 prompt。负向字段只列能定位的失败模式；目标模型只吃正向描述时，将约束正写进 prompt。

卷内四个顶层字段保留如下。示例是一张假想纸样的填表示范；替换为当前参照物的证据。technical_parameters 是视觉简报，调用模型前映射到它支持的请求字段。

```json
{
  "prompt": "One folded rust-red paper strip on warm white stock, lower left of a square frame. A broad light from camera left casts a soft shadow to the right. Keep the upper half clear.",
  "negative_prompt": "duplicate strip, disconnected contact shadow",
  "style_notes": {
    "subject": "single folded paper strip",
    "setting": "paper tabletop",
    "composition": "lower-left subject, clear upper half",
    "material": "visible uncoated paper fibres",
    "grading": {
      "highlights": "warm white",
      "midtones": "rust red",
      "shadows": "neutral, open",
      "contrast": "soft shoulder",
      "saturation": "one muted accent"
    }
  },
  "technical_parameters": {
    "aspect_ratio": "1:1",
    "camera": {"angle": "slightly elevated", "lens_mm": null, "depth_of_field": "fold in focus"},
    "lighting": {"direction": "left", "modifier": "broad source, inferred"},
    "palette": [{"region": "strip", "hex": "#9E4937", "rgb": [158, 73, 55], "basis": "illustrative"}],
    "texture": {"sharpness": "fold edge resolved", "grain": "fine", "dynamic_range": "shadow detail retained"}
  }
}
```

文本反推保留可换的槽位：`[角色] 给 [读者] 写 [体裁]；用 [观察到的句式与节奏]；保留 [证据/限制]；以 [成稿格式] 输出。`
有品牌样稿时分词汇、句法、语域、结构、受众五栏提取，明确不确定处。只有要交品牌手册时才展开 3 组改前/改后样例。

## 严厉艺术总监扣分表
以下数值针对实际看见的插画与渲染。先独立看图，再看创作说明；每项扣分附区域和可见证据。未见成图只能评提示词及约束的完备性。
| 项目 | 原卷扣分尺度 | 定位例 |
|---|---|---|
| 构图普通、重心无意图 | −0.50 至 −1.00 | 左右留白与两组等大高光让主商品失去焦点 |
| 塑料般统一的光泽 | −0.50 | 布料和抛光金属都出现同样窄亮的镜面反射 |
| 空间或配件逻辑错误 | 每处 −0.30 | 把手在壶身边缘断开，地面投影指向主光 |
| 角色轮廓融合 | −0.30 | 发梢与衣领连成同一块实心面 |
| 显著默认生成构图 | 评分上限 4.20 | 各元素漂亮但无法指出本任务独有的视觉选择 |

从 5.00 起扣，同一缺陷只记一次，最低 1.00；默认外观的上限在扣分后应用。四项观察维度为结构逻辑、渲染特征、背景完整性、独特性。
| 区间 | 评语尺度 |
|---|---|
| 4.80–5.00 | 罕见，逻辑、叙事和形式同时成立 |
| 4.30–4.79 | 完成度高，少数局部问题 |
| 3.80–4.29 | 初看顺眼，缺少独特构图或材料证据 |
| 3.00–3.79 | 可直接指出默认外观或逻辑错误 |
| 1.00–2.99 | 用具体失败项排序修复；原卷仅给量表下界 |

## 领域验收
UI 用 DG01–DG05；每项记录 yes/no 与 where：具体页面、区域、组件状态。声称已看见的证据才能填 yes。无渲染时记录“未验证”，可检查源码中的对应约束，不能算像素验收通过。
| 门项 | 二值问题 | 可定位证据 |
|---|---|---|
| DG01 色彩 | 主行动和背景是否形成清楚的语义与对比？ | 实际前景/背景对、focus 或禁用状态 |
| DG02 排版 | 缩小后标题与数据是否仍有层级？ | 首屏标题与次要说明的字号、字重和断行 |
| DG03 布局 | 分组和对齐能否说明元素为何相邻？ | 列边界、组内外间距、缩窄后的顺序 |
| DG04 动线 | 第一眼能否找到本屏要读或操作的对象？ | 首个焦点和下一步动作的位置 |
| DG05 工艺 | 同角色组件的行为与外观是否一致？ | 两个实例在键盘焦点、加载或错误态的表现 |

| 媒介 | 优先复核 | 证据单位 |
|---|---|---|
| 图表 | 分母、尺度、缺失与编码能否支撑图题 | 字段、单位、端点标签、具体数据行 |
| 写作 | 原意、确定程度、归因是否完整；抽象话是否仍有必要 | 原文短句与改后短句 |
| 视频 | 每镜一个主动作；光向、道具、视线和轴线能否跨镜连续 | 时间码与相邻起落幅 |
| 3D / HUD | 物理尺度、贴图空间、法线方向、焦点与数值可读性 | 材质通道、节点、具体视图 |
| 提示词 | 每项必需内容是否有对应槽位；参数是否属于目标接口 | 字段、引用资源、设置项 |

## 修订与停止条件
原文自检骨架的核心判定：

```text
# Step 1: Generate
[Your generation prompt and output constraints/schema]
# Step 2: Critique
Quote the exact part of the output for each issue found.
- PASS: no significant issues, or
- REVISE: <one-sentence summary of what to fix>
# Step 3: Revise (only if REVISE)
Given the original task, your previous output, and the critique above, produce a revised output addressing every issue named.
```

- 对照用户要求给出内部判定。先修影响准确性或可用性的错误，再修主焦点及局部质感。将同一原因造成的现象归为一项。
- UICrit 三句法保留 `The expected standard is that […] / In the current design, […] / To fix this, […].` 每项指出一个位置和一个可执行改动。
- 若修订损坏已经正确的属性，BACKTRACK 到原稿，再做局部修补。比较改前/改后同一区域，达标 STOP。普通任务一轮评审，出现问题时产出二稿即收口。
- 纯审稿可以交付「位置 → 证据 → 修法」；只要成品的任务，把修改落实在成品中。缺少渲染、设备或数据时仅标出影响使用的未验证项。

## 需要反推复杂布局时
- LayoutGPT 用 64×64 归一画布先定物体框：`object { width: ?px; height: ?px; left: ?px; top: ?px; }`。再映射到目标尺寸。需要可编辑文字时独立保留文字层。
- Idea2Img 初稿练习每条英文 ≤50 词，先检数量、位置、关系，再挑一个偏差给反馈。Promptist 原文骨架为 `[Source] Rephrase:[Target]`。
- 精确复刻对照「参考图、当前画面、当前实现、必需内容」，先比区块和位置。局部放大验证小字、连接、材质边界。原图没有透露的数值保留推断标签。
