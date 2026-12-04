# Aesthetic Director

**把「这里有点像 PPT」变成能交付的修改。**

你说「清爽一点」，它先看读者进来要做什么。要开始练习，就让首屏的标题、留白和主按钮指向同一件事。要看同比变化，就用零线、柱子的方向和正负号，让图表印成黑白也读得懂。

Aesthetic Director 是一个给 Codex 用的 Agent Skill。它把九卷审美语料整理成一份工作流程和六份参考，涵盖界面、品牌、摄影、分镜、图表、3D 和中英文写作。你给任务、素材和必须保留的条件，Codex 按需查参数，并交付代码、提示词、规格或成稿。

> A Codex skill for turning creative feedback into concrete decisions across UI, photography, motion, charts, 3D, and Chinese or English writing.

## 安装与调用

下面两条命令会把仓库放进 Mac 或 Linux 上的 Codex 个人技能目录。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/gmmlforsk-bit/aesthetic-director.git "$HOME/.agents/skills/aesthetic-director"
```

装好后，可以把这条委托直接发给 Codex。

```text
$aesthetic-director 优化这个网站的手机端首屏。
保留品牌色、主图和现有功能，让「开始练习」成为唯一的主操作。
直接改代码，并检查 375px 宽时的标题换行和按钮位置。
```

也可以直接提需求，例如「把这段研究图注去掉 AI 味，保留结论的确定程度」。当任务与技能描述匹配时，Codex 可以自行调用。已有同名技能时可直接使用已有安装。 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 三条可以直接试的委托

| 你想做什么 | 可以这样提 |
|---|---|
| 让图表脱离颜色也能读 | `$aesthetic-director 用这份 CSV 做一张适合黑白打印的月度同比图。用零线和正负号表达变化，交付可运行的 Python 代码和一句中文图注。` |
| 让视频模型理解具体动作 | `$aesthetic-director 以这张笔记本照片为首帧，写一条英文 Runway 提示词。5 秒，固定机位，手轻轻合上笔记本，保留封面的烫银小字。` |
| 去套话并保留事实口径 | `$aesthetic-director 润色这段中英文图注。去掉铺垫，保留统计方法、归因和「可能相关」的语气。只交双语成稿。` |

同样可以用来定一套网站的色彩、字号和间距，给产品海报留下排字区，为模型写清焦段与灯位，或审查一张已经做完的图。评审会指出问题出现在哪里，以及下一步怎么改。

## 它怎么工作

1. **选方向。** 根据受众和交付物确定主焦点，沿用已有品牌、素材或作者声音。
2. **取参数。** 从对应参考找能落地的值，例如按钮的前景色与背景色、照片的焦段与柔光位置、图表的分母与编码。
3. **做自检。** 用评审参考检查成品。缺陷能定位到组件、镜头时间点、数据字段或具体句子时，就针对那个位置修订。

常规任务只读一份领域参考和一份评审参考。素材中的尺寸、品牌要求及事实口径优先。提示词可直接复制，渲染和生成由当前可用的工具完成。

| 参考手册 | 内容 |
|---|---|
| [UI 与品牌](references/ui-and-brands.md) | 23 个品牌视觉样本、色彩对比度、字阶、原生触控与动效 |
| [摄影与视频](references/visual-photo-video.md) | 镜头、布光、材质、分镜和模型提示词骨架 |
| [数据可视化](references/data-viz-and-dashboards.md) | 色盲友好色板、编辑图表、地图、金融与健康仪表盘 |
| [中英文写作](references/writing-en-zh.md) | 去套话、句长、UX 微文案、品牌语气与叙事 |
| [技术美术](references/tech-art-3d-shaders.md) | HUD、正交三视图、PBR 通道、TSL、GLSL 与非写实渲染 |
| [评审与反推](references/critique-and-rubric.md) | 快速自检、参考图反推 JSON 和带证据的修订流程 |

## 参考来源

本项目整理自九卷审美语料。品牌样本与工具版本用于参考，具体参数按正在使用的项目和工具核对。

- UI 和品牌参考了前端设计规则、品牌样本及原生交互指南。 [Impeccable](https://github.com/pbakaus/impeccable) · [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) · [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/)
- 图像、图表和着色器参考了示例、技术文档和实作。 [FLUX.2 提示词指南](https://docs.bfl.ml/guides/prompting_guide_flux2) · [Sora 摄影机简报](https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide) · [Observable 的 NYT 轴线示例](https://observablehq.com/@observablehq/plot-nyt-style-axes) · [The Book of Shaders](https://thebookofshaders.com/13/)
- 写作与评审参考了文本修订方法、提示词范例和相关研究。 [Humanizer-zh](https://github.com/op7418/Humanizer-zh) · [对白练习](https://github.com/mlnjsh/prompts-for-everything/blob/main/prompts/writing/writing.md) · [LayoutGPT](https://arxiv.org/abs/2305.15393) · [Idea2Img](https://arxiv.org/abs/2310.08541)

[查看技能入口](SKILL.md)
