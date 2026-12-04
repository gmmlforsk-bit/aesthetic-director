# 技术美术、材质与着色器
卷 08。先确定目标是美术设定图、贴图集、引擎材质节点还是屏幕空间效果。输出的单位、通道与代码入口要能接入指定管线。

## HUD 与设定表
| 路线 | 信息附着位置 | 验收画面 |
|---|---|---|
| 世界内 HUD（Dead Space 坐标） | 状态条附着角色背部装置，交互面板位于世界空间 | 在亮/暗场、移动、遮挡时都能辨认状态；必要信息有替代读法 |
| 图形化 HUD（Persona 5 坐标） | 平涂色块、硬切轮廓、黑影、网点；文字与动作方向呼应 | 按钮与读数清晰，画面中心留给正在执行的动作 |
| 分区遥测 | 顶区方向、边缘状态、角落地图；按任务取舍 | 所有数值有单位，准星附近无重复装饰框 |
| 工业载具设定 | 正侧视对齐车轴、接地线与舱体；三分之四展示图独立 | 转动件有间隙，磨损出现在接触面，人物剪影提供尺度 |

三视图锁 FRONT / SIDE / BACK，一张图内同姿势、同正交比例、同一地面线。用头顶、肩、胯、足底四条线对齐；标出前后不对称部位。动作图独立成格。四个全身并排可用 21:9；三视图加局部可用 16:9。
角色或生物用灰底、均匀柔光、真实比例关系。金属材质样与关节细节另列；正交设定删除会造成矛盾的高角度透视词。

### 生物设定原文骨架
```text
Create a creature turnaround sheet for [SUBJECT]. Show the same beast in front, side, and back orthographic views plus one dynamic action pose, all against a flat neutral background with consistent proportions and anatomy. Clean painterly rendering, soft even lighting to read form clearly, small callouts for skin texture and key features. AAA creature concept art for 3D modeling reference, sharp detail, 16:9 landscape.
```

## PBR 材质管线
源 Albedo 模板：

```text
photorealistic [material type] texture, [key details], flat lighting, even light, no shadows, seamless, tileable, pbr material, 4k texture, top-down view
```

加入物理尺度，如 `stones about 20 cm across`。正交正视、平漫射，切除侧射阴影、高光、文字、边框与暗角。把深色颜料和凹槽投影区分开；后者进 AO 或几何。
| 贴图 | 色彩空间 | 输入与检查 |
|---|---|---|
| Base Color / Albedo | sRGB ON | 固有色，平光，无烘焙阴影；旋转主灯时暗部应随光走 |
| Normal | Linear / Non-Color | 切线空间；源例 Unity/Godot Y+、UE Y−；检查目标导入约定，凸凹反转时只翻一次 G |
| Roughness | Linear | 白粗糙、黑光滑；同位置裂缝与尘土通常更粗糙。smoothness = 1 − roughness |
| Metallic | Linear | 裸金属与涂层按可见表层区分，普通介电层接近 0、裸金属接近 1 |
| AO | Linear | 缝和接触区域遮蔽，开阔表面趋白；分离于底色 |
| Height | Linear | 高度连续；由高度导 normal 时用 (x+w)%w、(y+h)%h 跨边采样 |

| 目标 | R | G | B | A |
|---|---|---|---|---|
| UE / Godot ORM 工作流 | AO | Roughness | Metallic | 未用 |
| Unity URP metallic 工作流 | Metallic | 未用 | 未用 | Smoothness |
| Unity HDRP Mask Map | Metallic | AO | Detail Mask | Smoothness |

合并前检查所有通道的 UV、朝向、物理覆盖面积与像素尺寸。分别在平面上 2×2 拼接、球面上转灯测试边缝、凸凹与反射响应。
原文 roughness 派生句：`generate a grayscale roughness map from this image, areas with cracks and dirt should be rough (white), flat stone areas should be smoother (dark gray)`。

## WebGPU / Three.js TSL
查项目所装版本的节点名与材质类型。以 Fn、Loop、If、Break、toVar 表示图中控制流；用 JS 在构建期组装节点。只在实际后端编译与测帧后声称支持回退。
薄膜材质示例（需已安装支持这些节点的 Three.js；厚度 400 对应薄膜 nm，实体厚度按几何尺度另调）：

```js
import { MeshPhysicalNodeMaterial } from 'three/webgpu';
import { float, vec2 } from 'three/tsl';

const film = new MeshPhysicalNodeMaterial();
film.iridescenceNode = float(1.0);
film.iridescenceIORNode = float(1.3);
film.iridescenceThicknessNode = float(400);
film.iorNode = float(1.5);
film.dispersionNode = float(0.5);
film.transmissionNode = float(1.0);
film.thicknessNode = float(1.2);
film.anisotropyNode = vec2(0.8, 0.0);
```

- MRT 常用 `output`、`packNormalToRGB(normalView)`、`velocity` 分附件写出。只申请下游通道；检查存储格式与采样空间。
- 源例 anamorphic 阈值 0.9、scale 3、samples 32，rgbShift amount 0.005；先单独调一个效果。在低采样预算下关掉昂贵通道。
- SSR 需要 color、depth、normal、metalness；SSGI 需要 beauty、depth、normal 与 camera。没有深度信息时改用适合当前输入的路径。

## GLSL · 噪声与焦散
fBm 源配方 5 个 octave，lacunarity 2.0，gain 0.5；每层旋转 0.5 rad、平移 vec2(100.0)，打散方格方向。下面是可直接粘贴到 Shadertoy Image 的完整片段。宿主提供 iResolution、iTime 与 mainImage 调用；颜色只是演示用配色。

```glsl
float cellValue(vec2 cell) {
    vec3 q = fract(vec3(cell.xyx) * 0.1031);
    q += dot(q, q.yzx + 33.33);
    return fract((q.x + q.y) * q.z);
}

float valueNoise(vec2 p) {
    vec2 cell = floor(p);
    vec2 f = fract(p);
    vec2 blend = f * f * (3.0 - 2.0 * f);
    float lower = mix(cellValue(cell), cellValue(cell + vec2(1.0, 0.0)), blend.x);
    float upper = mix(cellValue(cell + vec2(0.0, 1.0)), cellValue(cell + vec2(1.0)), blend.x);
    return mix(lower, upper, blend.y);
}

float fbm(vec2 p) {
    float value = 0.0, amplitude = 0.5;
    mat2 rotation = mat2(cos(0.5), sin(0.5), -sin(0.5), cos(0.5));
    for (int octave = 0; octave < 5; ++octave) {
        value += amplitude * valueNoise(p);
        p = rotation * p * 2.0 + vec2(100.0);
        amplitude *= 0.5;
    }
    return value;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord) {
    vec2 p = (2.0 * fragCoord - iResolution.xy) / iResolution.y;
    p = p * 2.0 + vec2(0.06 * iTime, 0.0);
    vec2 warp = vec2(fbm(p), fbm(p + vec2(1.0)));
    float density = fbm(p + warp);
    vec3 color = mix(vec3(0.07, 0.12, 0.14), vec3(0.80, 0.87, 0.84), density);
    fragColor = vec4(color, 1.0);
}
```

- Domain warp：先以 `q = vec2(fbm(p), fbm(p + vec2(1.0)))` 生成位移场，再取 `fbm(p + q)`。二次扭曲用独立偏移 (1.7,9.2) / (8.3,2.8) 和 0.15t / 0.126t。
- 湍流累加 abs(noise) 形成谷；ridge 取 n = offset − abs(n)，再平方收紧脊线。屏幕尺寸变化时维持纹理纵横比。
- 水焦散源例 TAU 6.28318530718、MAX_ITER 6、inten 0.005、time = 0.5 × iTime + 23.0。空间取模建立周期；若用于平铺贴图，检查两对边的采样与过滤。

## Lumen 与手绘 NPR
| 路线 | 关键参数 | 验收点 |
|---|---|---|
| Lumen GI / reflections | 源例 1080p 内部、TSR 到 4K；High 60fps 为 GI/反射留约 4ms，Epic 30fps 约 8ms | 在目标机上测该子系统耗时；镜面特写才考虑 Hit Lighting |
| Lumen 室内 | Diffuse Color Boost <2.0；主光、反弹、负补光分开校正 | 避免高反射区炸白与人为补光漂浮 |
| 漫画网点 | 底色分阶 → 轮廓 → CMYK 网点 → 径向套印偏移 | 缩放与镜头移动时阴影不闪；中心文字与脸保持清楚 |
| 手绘动画 | Arcane 坐标按 24fps on ones，平面转折由笔触 albedo 与定向光描述 | 轮廓由明暗和笔触交界形成，舍弃全局黑描边 |

漫画坐标的源例：outline thickness 1、threshold 0.16；halftone scale 1.4；misregister strength 1.6、focus [0.5,0.5]、falloff 1.4。
网点半径与 sqrt(coverage) 成正比，边缘用 fwidth() 抗锯齿；CMYK 网角按 15° / 75° / 0° / 45° 排列。颜色错位向画面边缘增加。动作可按角色 12fps、相机 24fps 分离。
运行时调 uniform strength 或 blend。逐帧挂载/卸载后处理会引起重新编译与卡顿。
