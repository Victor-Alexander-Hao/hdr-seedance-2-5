# Worked examples

[Back to the English guide](../README.en.md) · [中文](examples.zh-CN.md)

These are documentation examples written from the skill rules; no Seedance video generation was run. Replace references with your actual uploaded materials and adapt unsupported markers to your platform.

The default skill output is Chinese. The English prompt renderings below are reading aids; explicitly request English output if you want to use that language. Dialogue remains Chinese where specified.

## Example 1: Everyday comedy

![Narrative beats of the coffee misunderstanding](../assets/story-example.png)

*AI documentation illustration, not video screenshots or a prescribed shot count. The cup is still being handed over in the illustration; the prompt below requires the coworker to have released it at the final moment.*

### Brief for the assistant

```text
Use hdr-seedance-2-5 to write an everyday office comedy prompt.

@图1 is the technician; @图2 is the coworker; @图3 is the kitchenette.
The technician is very earnest and mistakes a normal coffee-machine button
press for an operation that might cause a fault.
The coworker calmly makes coffee, hands it to him, and says “先喝一口，再排查”.
He pauses, accepts the cup, and the misunderstanding resolves naturally.
9:16, no background music, no subtitles, no fixed shots or internal timing.
End with him holding the white cup in both hands; the coworker has released it.
```

### Example prompt — English rendering

```text
[Generation goal]
Everyday office comedy, a credible kitchenette, natural light and performance, 9:16.

[Autonomous shot design]
Let Seedance choose shot count, shot sizes, camera language, transitions,
and pacing according to the story. Preserve the misunderstanding and its
resolution; do not turn it into a talking-head advertisement.

[References]
@图1: Technician identity, facial features, and wardrobe.
@图2: Coworker identity, facial features, and wardrobe.
@图3: Kitchenette layout, coffee-machine placement, materials, and light.

[Performance tone]
The technician is earnest and slightly anxious, treating an ordinary action
as something to investigate. Use a subtly tense jaw, a brief pause in his
gaze, and slight hesitation. No exaggerated faces.
The coworker stays calm, practiced, and level-voiced.
Humor comes from their different interpretations of the same ordinary event.

[Story and dialogue]
First, the coworker presses the coffee-machine button naturally.
The technician notices and becomes serious.
Then the machine operates normally. The coworker takes the cup as usual,
while the technician keeps observing as though waiting for a problem.
At this point the coworker offers the white cup and calmly says:
{先喝一口，再排查。}
Finally, the technician shifts his gaze from the machine to the cup, hesitates
briefly, and receives it with both hands. The coworker releases it once his
hold is secure. His tension softens and the ordinary action resolves the mistake.

[Ending image]
The technician stands by the counter, securely holding the same white cup
in both hands. The coworker has released it. The coffee machine remains in
its original position, with the same space and light.

[Sound]
Chinese dialogue, kitchenette ambience, and action sounds only:
<button click, normal coffee-machine sound, light cup contact, fabric rustle>.
No background music; add music in post-production.

[Continuity and exclusions]
Keep referenced identities and wardrobe consistent. Preserve the cup's shape,
color, and ownership throughout the handoff.
The misunderstanding comes from the technician's interpretation; the machine
must not actually malfunction. No unrelated people, broad mugging,
automatic subtitles, or in-frame text.
```

### Why it is written this way

- The comedy comes from a serious interpretation of an ordinary action.
- Button press, normal operation, offered cup, hesitation, acceptance, and release form a causal chain.
- A visible handoff state makes the ending usable for the next segment.
- No shot numbers, focal lengths, fixed camera moves, per-shot seconds, or cut points are prescribed.

## Example 2: Story-led product placement

Watch [Alien Recharge](../README.en.md#demo-film) for an example of a product entering the story by helping the characters solve an immediate problem.

### Brief for the assistant

```text
Use hdr-seedance-2-5 for a portable-lamp placement in a late-night work scene.
@图1 is the person; @图2 is the product; @图3 is the desk and room.
The only supplied function is “can illuminate the desktop”. Do not invent
brightness, power, battery life, or certifications.
The person cannot see part of a paper sketch clearly, switches on the lamp,
and continues working. Show the product unobstructed in actual use at least once.
No dialogue, no background music, no subtitles or brand lettering.
End with the lamp on the desk, lit, while the person keeps drawing.
Keep autonomous shot design.
```

### Example prompt — English rendering

```text
[Generation goal]
A quiet late-night work moment with credible materials and lighting.
Let the product participate naturally in the action.

[Autonomous shot design]
Let Seedance choose shots, composition, camera language, transitions,
and pacing. Do not turn the scene into a talking-head advertisement.

[References]
@图1: Person's identity and wardrobe.
@图2: Complete lamp appearance.
@图3: Room and desktop layout.

[Performance tone]
The person is focused and slightly tired. Difficulty seeing the sketch causes
only a small pause; once the lamp is on, work resumes naturally.

[Story and dialogue]
First, the person revises the sketch, then pauses because some lines are hard
to see. Next, they switch on the lamp using the existing control shown in the
product reference. The desktop receives visible illumination.
They can now see the sketch and continue revising it without addressing the
camera or explaining specifications.
Show the lit product unobstructed in actual use at least once; choose the
framing autonomously. Finally, the lamp stays lit while drawing continues.

[Ending image]
The lamp remains lit on the desk. The person remains seated and working
on the sketch, with stable light and spatial relationships.

[Sound]
No dialogue. Room ambience, switch sound, pencil and paper only.
No background music.

[Continuity and exclusions]
Preserve the product orientation, proportions, materials, colors,
controls, and interface positions from @图2.
Keep the referenced person and space. Do not invent light-emitting structures
or additional interfaces.
No unsupported brightness, power, battery-life, certification, or guarantee claims.
No subtitles, brand names, model numbers, logos, or end-card copy;
add accurate lettering in post-production.
```

Do not prescribe a nonexistent button or exact sketch pattern when those details have not been supplied. Use the actual references, and clarify the function when necessary.

## Example 3: Continuity between segments

Continue the coffee scene. The handoff concerns visible facts, not identical camera treatment.

### Previous ending

```text
The technician stands by the counter, holding the white cup in both hands.
The coworker has released it. The coffee machine remains in its original
position. Wardrobe and kitchenette lighting are unchanged.
```

### Brief for the next segment

```text
Use hdr-seedance-2-5 to continue the coffee scene with the same references.
Start with the technician holding the cup in both hands and the coworker
having already released it.
The coworker starts tidying the counter. The technician smells the coffee,
relaxes, and puts the cup back on the counter.
His only spoken line is “这次不用报修”.
End with the cup resting securely on the counter and both hands away from it.
Keep autonomous shots, Chinese dialogue, no background music, and no subtitles.
```

The new prompt should restate the starting physical state, then describe tidying, smelling the coffee, placing the cup, and the line. Lock the same cup, wardrobe, coffee-machine position, and light. “Continue the previous segment” alone is insufficient.

## Switching to a fixed storyboard

For a shot-executable plan, explicitly override the default:

```text
Use hdr-seedance-2-5 to turn Example 1 into a fixed director-level storyboard.
Include shot numbers, shot sizes, camera movement, character actions,
dialogue, and per-shot durations.
Preserve the story, character reactions, cup-handoff ending, and sound policy.
```

For total duration alone, say: “Set 15 seconds in the platform; keep autonomous shot design and do not add internal timecodes.”

## Targeted revision

```text
Keep the story and dialogue. Change only two details:
1. Show the technician's tension through brief hesitation and a pause in his
   gaze rather than wide eyes.
2. End with him securely holding the white cup in both hands;
   the coworker has released it.
Keep autonomous shot design, no background music, and no subtitles.
```

Feedback tied to specific behavior and physical states is easier to check in the revised prompt.
