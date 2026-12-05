# Artwork / 插图说明

[中文说明](../README.md) · [English guide](../README.en.md)

## Sources / 来源

Created for this repository on 2026-12-05.

| Asset / 文件 | Origin / 来源 | Purpose / 用途 |
| --- | --- | --- |
| [hero.png](../assets/hero.png) | Built-in image_gen tool / 内置 image_gen 生成 | Cinematic README cover / 电影感封面 |
| [story-example.png](../assets/story-example.png) | Built-in image_gen tool / 内置 image_gen 生成 | Illustrative narrative beats / 剧情节点说明 |
| [workflow.zh-CN.svg](../assets/workflow.zh-CN.svg) | Hand-authored SVG / 代码绘制 | Chinese workflow diagram / 中文流程图 |
| [workflow.en.svg](../assets/workflow.en.svg) | Hand-authored SVG / 代码绘制 | English workflow diagram / 英文流程图 |

The generated PNGs are copied unchanged from the built-in tool output. No external photos or screenshots are used. The SVGs contain their own shapes and text, without external fonts, scripts, or network resources.

PNG 保留内置工具的原始输出，未作二次图像处理；未使用外部照片或软件截图。SVG 为可编辑图形与文字，不含外部字体、脚本或网络资源。

## Interpretation / 如何理解图片

These are documentation illustrations, not Seedance-generated video frames or evidence of a tested outcome. The narrative triptych explains story progression; it does not require three shots or a specific camera plan. The final handoff in the text prompt requires the coworker to release the cup; the illustration shows the handoff still in progress.

图片用于解释方法，不是 Seedance 实测视频帧或效果证明。三格对应叙事节点，不是强制三镜分镜。文字案例的结尾要求同事已松手，插图展示的是递杯过程。

## Generation prompts / 生图提示词

Both images were generated with the built-in image_gen tool, with `transparent_background: false`. No CLI/API fallback or reference images were used.

两图均使用内置 image_gen，非透明背景，无参考图；未使用 CLI/API 备用路线。

### Cover / 封面

```text
Use case: stylized-concept. Asset type: GitHub README hero image for an independent Agent Skill named HDR-seedance-2-5 about narrative video prompt writing. Create a polished cinematic editorial cover in wide 2:1 landscape composition. A real writer/director's dark desk with a gently curved unspooling strip of photographic frames, a notebook with abstract illegible notes, and a softly glowing cinema lens; photographic scenes on the film subtly connect into a continuous narrative. Restrained warm practical lighting, charcoal neutrals, subtle silver, tactile photographic grain and premium contemporary film magazine art direction. Balanced and legible at GitHub width. Include only this exact headline, large and beautifully typeset: "HDR-seedance-2-5". Under it the exact English subtitle "Narrative prompts. Cinematic freedom." No other text, no fake platform UI, no badges, no claims of generated video results, no logos, no watermark. The visual should communicate that story and performance are preserved while filmmaking choices stay open. This is an illustrative cover, not an actual Seedance output.
```

### Narrative illustration / 剧情示意

```text
Use case: illustration-story. Asset type: illustrative narrative triptych for documentation of a video-prompt writing skill. Create a wide landscape 3:1 contact sheet with three equal panels separated by slim neutral gutters, photorealistic understated office comedy with cinematic texture. Same two fictional adult Chinese coworkers, same natural daylight office kitchenette, identical wardrobe in all panels: technician has short black hair, black rectangular glasses, a gray overshirt, serious restrained expression; colleague has tied-back black hair and a cream shirt, calm expression. Panel 1: colleague quietly presses a plain unbranded coffee machine button while technician watches, shoulders slightly tense, no broad mugging. Panel 2: colleague lifts a plain white ceramic coffee mug, technician watches intently with mildly furrowed brows. Panel 3: colleague offers the same white mug across the counter to technician; he accepts it with subtle relief, no exaggerated smile. Credible ordinary behavior, consistent faces clothing spatial layout mug geometry and material. Contemporary neutral grading, real skin and fabric texture, soft sunlight and subtle grain. No text anywhere, no panel numbers, no captions, no logos, no watermark, no fake software interface. These panels illustrate narrative beats, not required camera shots and not video generation results.
```

## Editing / 维护

Edit workflow text in the SVG source, keeping the two languages aligned. If changing the story or examples, update the image caption so it does not imply that illustration details are verified video results.

修改流程图时直接编辑 SVG 源文件，并保持双语内容对应；故事变化时同步修改图注，不把示意图当作已验证的成片。

