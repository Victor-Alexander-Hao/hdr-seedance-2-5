---
name: hdr-seedance-2-5
description: Write Seedance 2.5 narrative video prompts that retain plot, performance, product continuity, and sound requirements while allowing Seedance to autonomously choose shots, camera language, pacing, and transitions. Use for Chinese short dramas, product-placement videos, and brand-story prompts unless the user explicitly asks for a storyboard, shots, or timing.
---

# HDR-seedance-2-5

## Purpose

Turn a creative brief into a Seedance 2.5-ready Chinese video prompt. Preserve the story's causal chain, dialogue, humor mechanism, performance tone, product appearance, reference-image continuity, and final visual state. Let Seedance make the filmmaking decisions by default.

## Default rule: autonomous storyboard

Unless the user explicitly requests a storyboard or timing plan, do **not** write:

- shot numbers, lens lengths, camera moves, shot-size labels, or cut points;
- per-shot seconds, internal timecodes, or a fixed rhythm table;
- overly prescriptive production directions that replace Seedance's own visual judgment.

Instead, explicitly instruct Seedance to autonomously decide the shot count, framing, camera language, transitions, and pacing according to the narrative.

Switch to a fixed director-level storyboard only when the user explicitly asks for one or more of these: `分镜`, `分镜头`, `导演级分镜`, `镜号`, `景别`, `焦段`, `运镜`, `镜头调度`, `时长`, `秒数`, `时码`, or a rhythm table. If the user gives only a total duration, put that duration in the generation platform settings rather than embedding internal timestamps in the prompt.

## Prompt construction order

Build the final prompt in this order. Use concise Chinese prose that Seedance can follow directly.

1. **Generation goal** — state the genre, visual world, aspect ratio if supplied, and the desired tone.
2. **Starting continuity** — define the opening state only when it matters for continuity with a previous segment.
3. **Reference binding** — assign each reference image an unambiguous role, such as `@图1` for a character, `@图5` for the product, or `@图6` for the location.
4. **Direction and performance** — state the core comic or dramatic mechanism and the characters' restrained micro-expressions.
5. **Required story** — describe events in causal sequence using `先`, `随后`, `这时`, `最终`; include indispensable dialogue and actions, but do not turn the sequence into a shot list.
6. **Visible ending state** — state exactly what must be visible in the final frame so the next segment can pick up naturally.
7. **Sound lock** — specify dialogue and material sounds; default to no generated background music unless the user requests music.
8. **High-cost continuity locks** — repeat only constraints whose failure would require regeneration: identity, wardrobe, signature props, vehicle/product geometry, location, and incorrect on-screen text.

## Prompt template

Use this structure unless the user's requested format requires a different one:

```text
【生成目标】
...

【分镜自主权】
由Seedance根据下列剧情自行设计分镜、镜头数量、景别、运镜、转场与节奏；不要把内容拍成口播广告。

【参考素材】
@图1：...
@图2：...

【表演基调】
...

【剧情与对白】
先……随后……最终……
人物甲：{...}
环境/动作音：<...>

【结尾画面】
...

【声音】
只生成中文人物对白、环境声和动作声；无背景音乐，音乐后期添加。

【一致性与避免项】
...
```

## Performance and humor

- Put the joke in the contrast between serious interpretation and ordinary behavior, not in exaggerated acting.
- Define micro-expressions that carry the tone. For example: a proud leader tightens their jaw, loses focus for one beat, then immediately restores authority; a technician takes every harmless action as a threat; an ordinary person keeps a calm gaze, level voice, and practiced movements.
- Keep one character's reactions consistent across segments. Avoid cartoon faces, broad mugging, sudden personality changes, or unexplained costume changes.

## Product-placement rules

- Make the product solve a believable story problem rather than interrupting the story with a sales pitch.
- If a product reference is supplied, require the product to retain the reference image's upright or horizontal structure, proportions, materials, color, display, interface positions, and core external features.
- Do not invent specifications, performance claims, certifications, or guarantees that the user did not supply.
- Recommend adding exact brand names, model numbers, capacities, logos, subtitles, and end-card copy in post-production, unless the user explicitly accepts AI-generated text errors.
- Give the product at least one unobstructed, in-use moment while allowing Seedance to choose the exact framing.

## Multi-segment continuity

- End every segment with a visible physical state, not only a plot summary.
- Begin the next segment by restating the immediately relevant handoff: positions, objects already connected, current light or weather, and character state.
- Lock recurring identities, clothes, signature props, products, vehicles, and geography across segments.
- State continuity as a desired visual fact, not as an editing command.

## Audio and text control

- Keep dialogue in one language unless the user asks for bilingual audio.
- Use `{}` for spoken dialogue and `<>` for environmental or action sounds when the platform workflow supports those markers.
- Default to natural dialogue, broadcast/system voice, ambient sound, and material sound only; do not generate background music unless requested.
- Request no auto subtitles or in-frame text when textual accuracy matters; move exact words to post-production overlays.

## Final quality check

Before delivering, verify that the prompt:

- preserves every indispensable story beat, dialogue, product action, and ending state;
- gives Seedance autonomous control over shots and pacing unless the user explicitly asked otherwise;
- contains no accidental fixed shotlist, lens, camera-move table, internal timecode, or duration allocation in autonomous mode;
- makes the humor come from grounded performance and contrast;
- avoids unsupported product claims and locks costly continuity risks;
- states whether background music is generated or added later.
