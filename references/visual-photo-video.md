# 摄影、生图、平面与分镜
卷 04–05。先选媒介，再选镜头或版式。模型名称、开关和样例对应原卷版本；在执行生成时，以目标界面实际支持的参数为准。

## 单张图的提示词装配
`[主体与数量] + [动作/用途] + [位置与留白] + [机位、焦段与焦平面] + [主光器材、方位、反射] + [表面微细节] + [载体/画幅]`
从可见的光形指导布光，例如用镜头左侧的大柔光箱在玻璃上塑出连续条状反射。检查成图时对照可见结果。色值绑定具体物体；同一主色留给同一个角色。

### FLUX.2 原文 JSON 骨架
```json
{
  "scene": "overall scene description",
  "subjects": [
    {
      "description": "detailed subject description",
      "position": "where in frame",
      "action": "what they're doing",
      "color_match": "exact"
    }
  ],
  "style": "artistic style",
  "color_palette": ["#hex1", "#hex2", "#hex3"],
  "lighting": "lighting description",
  "mood": "emotional tone",
  "background": "background details",
  "composition": "framing and layout",
  "camera": {
    "angle": "camera angle",
    "lens": "lens type",
    "depth_of_field": "focus behavior"
  }
}
```
将色板占位替换成真实六位 Hex，并在主体描述中明确颜色归属。JSON 可作为结构化简报，调用时按具体端点要求序列化。多参考素材沿用以下原文角色分工。

```text
Multi-reference isolation:
Image 1 controls identity and wardrobe only. Image 2 controls environment, time of day, and palette only. Clip 1 controls camera path and movement timing only. Do not import people, text, logos, or props from style and motion references.

Three-layer motion decoupling:
Camera: track backward at walking speed, chest height, never cross the action axis.
Subject: walk forward, open the umbrella once, then keep it open.
Environment: rain falls at a constant angle; trees and coat respond to the same crosswind.

Effective Avoid List (physical failure modes instead of vague quality words):
Avoid: duplicate bottle, changing liquid level, cap drift, invented label, warped reflection, extra copy, logo, watermark.
```

## 摄影与物理布光
| 画面任务 | 镜头、动作与光源 | 读片标准 |
|---|---|---|
| 小家电悬浮主图 | 120mm 中画幅，略高三分之四角，单一顶部定向光，1:1 | 边缘高光勾出厚度，主体外有均匀可裁切留白 |
| 磨砂精华瓶 | 100mm macro，镜头左侧大型八角柔光箱，白色 Carrara 大理石 | 瓶壁柔反射，泵头哑黑；台面倒影与灯位同向 |
| 宝石 | f/8；单根光纤从侧面打到切面；白瓷碟边支撑 | 折射出现在切面；爪镶与接触位置清楚 |
| 影棚人像 | 左上 45° 单柔光箱；若需更硬的颧骨轮廓，改 beauty dish | 眼中反光与脸部明暗方向一致；皮肤保留细纹 |
| 纪实人像 | 35mm 视平，窗侧光，Tri-X 400 黑白；彩色雨天可选 Portra 400 | 步态和脚尖轻微运动模糊，近脸与环境都有空间关系 |
| 窗边特写 | 85mm f/1.8，单侧窗光，焦平面过近眼 | 前后景分层，避免把睫毛与远背景一起锐化 |
| 饮品与食物 | 冰饮用逆光照冰块、侧后轮廓光照水滴；甜品选 45° 冷柔侧光、4:5 | 凝露受重力作用，巧克力呈哑光，阴影保留细节 |
| 汽车 | 移动车位用 35mm、1/60s 同速跟车；棚拍用顶置大柔光箱描车顶线 | 轮胎接地，道路沿行进方向模糊，反光顺车身曲面连续 |
| 时装 | 单色服装分离于背景；逆光照薄绸边缘，正面保留织物起伏 | 模特、风向、衣摆惯性一致；高反差画面仍能读出剪裁 |

### 可直接替槽的工业原型
外壳写制造方式、表面处理和功能布局。旋钮应留有手指空间；透明剖面应有共用中轴和装配顺序。Rams 坐标以功能、留白和单枚操作色区分控制件；Teenage Engineering 坐标用模块节距、字标与按键分组。

```text
Straight-on product study of [device]. [Material and finish] enclosure,
[control] aligned with [functional seam]. A single [accent] marks [action].
Three-quarter detail inset of [joint]. Broad side softbox; the highlight
breaks at the machined edge. Keep [required marking] legible at [crop].
```

## 建筑、平面与插画
| 类型 | 锁定的几何或介质 | 验收时看哪里 |
|---|---|---|
| 现浇混凝土 | 把模板接缝、对拉孔、入射日光写进同一面墙；35mm 略低机位 | 模数跨面连续，窗洞投影方向一致 |
| 砖墙洞口 | 手工灰砖、12 inch 深窗洞，阳极氧化青铜框置于洞底；掠射晨光 | 阴影显出窗洞深度，窗框位置可见 |
| 预制立面 | 竖肋深 1.5 inch、中心距 5 inch，酸洗浅灰；仅入口开间打断节奏 | 肋可数；卷内规格例 1536×1024，quality high |
| 日式室内 | 24mm 眼平，低矮胡桃木家具、纸灯、大窗漫射光；16:9 | 保留柱线与材质交界；暗色室内可换 35mm、黄铜壁灯 |
| 瑞士网格 | 非对称栏网、无衬线字、单色强调；先锁定标题与主图的对齐轴 | 缩成缩略图仍能读出阅读起点 |
| 包豪斯 / Art Deco / Memphis | 三选一：基本形体与原色／轴对称、阶梯与金属线／平面图案与跳色 | 字形、图案与留白都服从所选系统 |
| 包装、书封、字标 | 明确前封、书脊或刀模面；逐字提供品名；单色字标先测轮廓与字腔 | 凹凸压印仅在掠光下显形；小尺寸仍可读 |
| Riso / 木版画 | Riso 选两种专色，如珊瑚与绿，写套印偏移；木版写平面色版、墨线、纸纤维 | 阴影、叠色来自同一种制版工艺 |
| 微缩剖面 / 盲盒 | 首选正交等距剖面展示房间连接；模型感可加展柜边与中央清晰焦带；玩具区分亮乙烯与哑 PVC | 比例、支撑、接地可信；区分实体边缘和景深 |
| 动态排印 | 逐字锁定文案、每拍出现一组，最后一个关键词停留；源例 15s、9:16 | 每词可读、配乐重拍落在排印变化上 |

## 生图与视频模型参数表
| 目标 | 正文组织 | 放入设置或按版本核对 |
|---|---|---|
| Midjourney | 主体 + 光学 + 材料 + 位置；精确几何用 raw、低 stylize | 原例 `--ar 16:9 --raw --s 50`；风格参考 `--sref 3977800492 --sw 500`；语料中 sw 范围 0–1000、默认 100，代码表现随版本改变 |
| FLUX.2 | 使用上方 JSON 或自然语言，色板逐项绑定；用正向句表明画面状态 | 尺寸与种子按实际端点设置；不要把 MJ 后缀写进正文 |
| GPT-Image 建筑细节 | 材料 → 洞口/肋尺寸 → 灯位 → “Non-negotiable”几何 → “Leave out”干扰项 | 从实际支持项选择画幅与 quality；将不可妥协的构造放到正文 |
| Veo 3.1 | 原文 `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`；另行写 Dialogue、SFX、Ambient noise | 时间段如 [00:00-00:02]；语料样例为 24fps，时长和画幅通过支持的设置传入 |
| Sora 2 | 按下方六栏简报；每个节拍一项可见变化，对白与收音另列 | 秒数和画幅在界面/API 指定；180° shutter 属画面意图；32/40/50mm 可做镜头组 |
| Runway Gen-4/4.5 | 原文 `Subject motion + Camera motion + Scene motion + Style descriptors`；图生视频聚焦输入图之后的变化 | 静机写 `Locked camera. The camera remains still.`；避免用否定句重述静态外观 |
| Kling 3.0 | Custom Multi-Shot 用 Shot 1…N 指明景别、动作、衔接；连续镜头写明无切点 | 源例 3–15s；角色对白绑定说话者；一镜到底只保留可连续走完的路径 |
| Seedance 2.5 | 整秒段 + 明确 Hard cut；首出顺序绑定 @Image1、@Video1、@Audio1 | 卷内例至 30s；`<音效> {对白} (音乐) 【字幕】` 分轨，引用编号须对应真实上传资产 |

### 从同一镜头意图导出不同交付

假设用户给了一张白色瓶身的产品首帧，要求单镜头 6 秒，标签拼写、反光与背景固定。静物细节已由输入图决定。

| 输入 | 可直接拿走的结果 |
|---|---|
| 通用分镜 | 0–5s，机位从瓶盖高度匀速降至标签中央，瓶身静止，左侧柔光位置固定。5–6s，停稳读标签。 |
| Runway 图生视频提示词 | The bottle remains stationary. The camera pedestals down from the cap to the centre of the label over five seconds, then holds for one second. The soft reflection stays fixed on the bottle. |
| 用户只要正文 | 只交对应语言的一段提示词；输入图、时长、比例通过实际支持的界面设置。 |

模型缺少对应时长时，保留动作与停顿的相对节奏，按用户可用时长调整或裁切。需逐字准确的字标，使用给定素材或独立文字层校对。

### Sora 摄影机简报原文节录
1. Format & Look: shutter angle (e.g., 180-degree shutter), film stock emulation (65mm / 35mm Kodak), contrast, subtle halation & gate weave.
2. Lenses & Filtration: focal length (32mm / 40mm / 50mm spherical primes), Black Pro-Mist 1/4 diffusion filter, shallow DOF.
3. Grade / Palette: Highlights / Mids / Blacks color bias (e.g., amber lift in highlights, slight teal cast in shadows).
4. Lighting & Atmosphere: key light, bounce (4x4 ultrabounce silver), negative fill, practical lights, mist/haze.
5. Sound: diegetic ambient audio only (train brakes, footsteps, rooftop wind) or isolated `Dialogue:` block.
6. Optimized Shot List: precise second beats (e.g., `0.00–2.40` slow shoulder-mounted dolly left -> `2.40–6.00` 50mm OTS slow arc-in).

### 分镜交付示例 · 六秒片段
| 时间 | 机位与动作 | 画面锚点与声音 |
|---|---|---|
| 0.00–2.40s | 32mm 肩扛向左平移，晨雾中露出站台 | 右手一直握住车票；同期刹车声由远及近 |
| 2.40–6.00s | 切 50mm 过肩，沿同一侧缓慢向内环绕 | 抬眼一次，车票仍在右手；脚步停止，留下风声 |

Dolly 移动会改变透视；zoom 改变画角。先说明起幅与落幅，再选其一。若需长镜头，动作要能在片长内完成；若需硬切，检查轴线、衣着、手中物与光向。只生成提示词时将这些写成条件。

## 声音
- Suno 样例把流派写在首位，再写乐器、速度和人声：100 BPM 合成波配 gated reverb drums；72 BPM 抒情歌让段落从 [Whispered] 经过 [Soft] 到 [Belted]。
- Udio 环境段可用 soft violin、ambient piano、ocean waves 区分前后层。给每段一个可听见的变化。
- Lyria 源例的时间锚为 00:00 合唱、00:15 鼓与 808、00:30 主唱、01:10 副歌、01:50 Hammond B3、02:10 回归、03:00 收束。
- UI SFX 以「事件、起音、声源、尾音」装配。装备确认可取源句 `Inventory item equip, sharp mechanical click and energy pulse`。频繁操作让尾音在下次触发前收尽。
