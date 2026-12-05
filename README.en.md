# HDR-seedance-2-5

**Turn a creative brief into a Chinese narrative video prompt for Seedance 2.5.**

[中文](README.md) · [English](README.en.md) · [Demo film](#demo-film) · [Worked examples](docs/examples.en.md) · [Skill instructions](SKILL.md)

![HDR-seedance-2-5: narrative prompts and cinematic freedom](assets/hero.png)

Preserve story causality, dialogue, performance, product appearance, and sound requirements. Let Seedance choose the shots, camera language, transitions, and pacing. Built for short dramas, story-led product placement, brand stories, and connected video segments.

This repository contains **Agent Skill writing instructions**. Use them with a skill-capable assistant to produce a prompt, then upload references and generate the video in your chosen platform. This is an independent creative tool and is not affiliated with Seedance.

> The cover and narrative illustration are AI-generated documentation artwork, not screenshots of tested Seedance videos or promises of generation quality.

## Contents

[Creative approach](#creative-approach) · [Use cases](#use-cases) · [Installation](#installation-and-invocation) · [First prompt](#your-first-prompt) · [Output](#output-structure) · [Shot design](#shot-design-modes) · [References and products](#references-and-products) · [Continuity](#connected-segments) · [Sound](#sound-and-text) · [FAQ](#faq)

## Creative approach

**You specify what must happen in the story; Seedance chooses how to express it on screen.**

| Specify in the prompt | Leave open by default |
| --- | --- |
| Character goals, action motives, causal sequence | Shot count, shot sizes, composition |
| Essential dialogue, actions, misunderstandings, reveals | Camera movement, shot connections, transitions |
| Micro-expressions, reaction logic, comic mechanism | Narrative pacing and visual development |
| Identity, wardrobe, product, location, ending state | The visual solution that fulfills the story |
| Dialogue, ambience, action sounds, music requirements | Audiovisual arrangement within those constraints |

![Workflow from a creative brief to generation and post-production](assets/workflow.en.svg)

For example, replace “start with a product close-up, cut to a medium shot, then push in” with “the character uses the product to solve the immediate problem; show it unobstructed in actual use at least once, and end in a clear physical state.” This communicates the essential information while leaving room for visual judgment.

Explicit requests for a director-level storyboard, shot sizes, camera movement, or shot-by-shot timing still enable a fixed plan.

## Use cases

| Use case | Helpful input | Emphasis |
| --- | --- | --- |
| Short drama or everyday comedy | Relationships, conflict, essential lines | Causality, micro-expressions, reaction logic |
| Story-led product placement | Product references, verified benefits, use context | A believable problem solved by a clearly visible product |
| Brand story | Theme, character goal, emotional change | Events and actions that carry the theme |
| Connected segments | Previous ending, character and location references | Positions, props, light, character state |
| Revising an existing prompt | Original text, non-negotiables, current problem | Preserve story and remove unintended filmmaking restrictions |

The skill helps articulate constraints. It cannot guarantee verbatim dialogue, exact lettering, product geometry, or identity consistency across generations. Review the actual video and iterate.

## Demo film

**Alien Recharge** · Story-led product placement · 1 min 39 sec · 9:16

After their spacecraft makes an emergency landing, two aliens meet a local man in a field. Their need to restore power brings the charging unit into the action and sets up the return to flight. Watch for when the product appears, how the characters use it, and how their everyday reactions play against the sci-fi premise.

https://github.com/user-attachments/assets/adb56476-2815-4516-91fb-3d44622f6742

[Open the demo video](https://github.com/user-attachments/assets/adb56476-2815-4516-91fb-3d44622f6742)

## Installation and invocation

### Requirements

Use an assistant that can read `SKILL.md`. Git is needed for the clone commands; a ZIP download also works. No Seedance API key needs to be configured in this repository to write prompts. Video generation uses your own platform account and settings.

### Codex

Ask Codex's skill installer to install this repository:

```text
$skill-installer Install the skill from https://github.com/Victor-Alexander-Hao/hdr-seedance-2-5.
```

For manual installation, the current official documentation lists `~/.agents/skills` as the user-level directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Victor-Alexander-Hao/hdr-seedance-2-5.git ~/.agents/skills/hdr-seedance-2-5
```

Some existing installations or installers use `$CODEX_HOME/skills`, which may default to `~/.codex/skills`. Install once in a directory your client recognizes and avoid duplicate same-name installations. See the [official Codex skills documentation](https://learn.chatgpt.com/docs/build-skills).

Invoke with `$hdr-seedance-2-5`. If the skill does not appear, restart your client and check again.

### Claude Code

Install as a personal skill:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Victor-Alexander-Hao/hdr-seedance-2-5.git ~/.claude/skills/hdr-seedance-2-5
```

Enter `/hdr-seedance-2-5`, followed by your brief, or ask to use the skill by name. For repository-scoped installation, use `.claude/skills/hdr-seedance-2-5/`. See the [official Claude Code skills documentation](https://code.claude.com/docs/en/skills).

### ZIP download and other assistants

1. Choose **Code → Download ZIP** on the repository page.
2. Extract it and rename its folder to `hdr-seedance-2-5`.
3. Move it into a supported skills directory. Ensure `hdr-seedance-2-5/SKILL.md` exists directly inside it, without an extra wrapper folder.
4. Invoke the skill explicitly and ask the assistant to restate the constraints it will preserve.

Back up or compare an existing same-name folder first. If your assistant has no skill loader, provide the contents of `SKILL.md` as writing guidance; that is a manual workflow rather than a skill installation.

## Your first prompt

Start with the story, then add the constraints that matter most. Omit image references when none exist, and do not invent missing product specifications.

```text
Use hdr-seedance-2-5 to write a Chinese narrative video prompt for Seedance 2.5.

Story: An earnest, slightly anxious technician mistakes a coworker's ordinary
coffee-making routine for an urgent equipment fault. The coworker stays calm
and resolves the misunderstanding by handing him the coffee.
References: @图1 is the technician; @图2 is the coworker;
@图3 is the office kitchenette.
Must keep: The coworker says “先喝一口，再排查”. The technician hesitates,
then accepts the cup.
Performance: Restrained and everyday; no exaggerated faces.
Aspect ratio: 9:16.
Sound: Chinese dialogue, ambience, and action sounds; no background music.
Text: No subtitles or in-frame text.
Ending: The technician stands by the counter, holding the white cup in both
hands. The coworker has released it.
```

![Three narrative beats of the coffee misunderstanding](assets/story-example.png)

*AI illustration: ordinary action → serious misreading → coffee resolves the misunderstanding. The panels explain story beats; they do not prescribe three camera shots.*

Upload actual references to your generation platform and check their assignments. Writing `@图1` in a chat does not upload or bind an image in that platform.

See [English examples](docs/examples.en.md) / [中文案例](docs/examples.zh-CN.md) for full inputs, output, and revision examples.

## Output structure

| Section | Content and purpose |
| --- | --- |
| Generation goal | Genre, visual world, supplied aspect ratio, tone |
| Autonomous shot design | Permission to choose shots and pacing |
| References | Explicit role for each character, product, or location image |
| Performance tone | Restrained reactions, micro-expressions, comic or dramatic mechanism |
| Story and dialogue | Causal sequence, essential lines and actions |
| Ending image | Visible positions, poses, objects, completed actions |
| Sound | Dialogue, ambience, action sounds, music policy |
| Continuity and exclusions | Constraints whose failure would require regeneration |

Add a starting state when continuing a previous segment; omit unused references. These English headings are a reading aid. The skill produces **Chinese prompts by default**:

```text
[Generation goal]
Genre, visual style, aspect ratio, tone.

[Autonomous shot design]
Let Seedance choose shot count, framing, camera language, transitions,
and pacing according to the story.

[References]
A unique reference identifier and explicit role for each supplied image.

[Performance tone]
How each person reacts and how the comedy or drama works.

[Story and dialogue]
First ... then ... at this point ... finally ...
Character: {essential dialogue}
Ambient/action sound: <associated sounds>

[Ending image]
Visible positions, poses, prop ownership, and completed actions.

[Sound]
Chinese dialogue, ambience, and action sounds only.
No generated background music; add music in post-production.

[Continuity and exclusions]
Lock identity, wardrobe, product appearance, and spatial continuity.
No subtitles or in-frame text.
```

Use `{}` / `<>` markers only if your platform workflow supports them. Otherwise use clear natural-language descriptions. The examples page contains a complete scene.

## Shot design modes

| Requirement | Suggested request | Result |
| --- | --- | --- |
| Natural narrative | “Preserve these events and let the model choose shots and pacing” | Autonomous by default |
| Total duration only | “Set 15 seconds in the platform; no internal timecodes” | Autonomous; duration set separately |
| Prescribed filmmaking | “Give me a director-level storyboard with shot sizes and camera movement” | Fixed storyboard |
| Shot-by-shot timing | “Allocate seconds and actions to each shot” | Fixed storyboard and timing plan |

Explicit requests for storyboards, shot numbers, shot sizes, focal lengths, camera movement, staging, timing, timecodes, or rhythm tables are switch signals in the skill instructions. If you only mean the total duration, say that it belongs in platform settings and no internal allocation is required.

## References and products

Assign every image a clear role:

```text
@图1: Main character identity and wardrobe.
@图2: Second character identity and wardrobe.
@图3: Product appearance, proportions, materials, interface positions.
@图4: Spatial layout, materials, and light.
```

If an image has several roles, list them. Distinguish a style reference from an exact appearance constraint. Reference syntax differs by platform; adapt it and verify assignments before submission.

Let the product solve an immediate problem and require at least one unobstructed moment of actual use. With a product reference, preserve orientation, proportions, materials, colors, display areas, interfaces, and core external features.

Do not invent power, capacity, battery life, certifications, or guarantees. Add exact brand names, model numbers, capacity labels, logos, subtitles, and end-card copy in post-production when accuracy matters. See the [product placement example](docs/examples.en.md#example-2-story-led-product-placement).

## Connected segments

“They reach an understanding” is a plot conclusion. “The technician stands to the right of the counter, holding the white cup in both hands; the coworker has released it; the coffee machine remains behind them on the left” is a visible state another segment can continue.

Restate the immediately relevant positions, connected objects, light, and character state at the start of the next segment. Keep recurring identities, wardrobe, props, products, vehicles, and geography consistent. See the [continuity example](docs/examples.en.md#example-3-continuity-between-segments).

## Sound and text

- Default: Chinese dialogue, ambience, action sounds; add music in post-production.
- Request generated music explicitly and remove conflicting “no BGM” instructions.
- Supply essential lines verbatim; keep one spoken language by default.
- Specify system or broadcast voice content and source when needed by the story.
- Request no automatic subtitles or in-frame text; add accurate lettering later.

This English guide does not change the video's dialogue language. Actual sound and text capabilities depend on the generation platform.

## Pre-generation checklist

1. Are all essential events, lines, and product actions preserved?
2. Have shot timings, focal lengths, or fixed camera directions entered autonomous mode?
3. Do credible behavior and reactions carry the humor and emotion?
4. Are identity, wardrobe, product structure, and spatial relationships clear?
5. Is the ending a visible physical state the next segment can continue?
6. Are music, dialogue language, and subtitle requirements consistent?

Give specific revision feedback: “Keep the story and dialogue. Express the technician's tension through a brief pause rather than wide eyes, and end with him holding the cup in both hands. Keep autonomous shot design, no music, and no subtitles.”

## FAQ

**Does it generate video for me?** Its output is a prompt. Upload references, set parameters, and run generation in your chosen platform.

**Why no shot timings or focal lengths?** The default leaves filmmaking choices open. Explicit storyboard or timing requests enable a fixed plan.

**Can it write English prompts?** Chinese is the default. Explicitly request English or bilingual output if needed.

**Can I use it without references?** Yes. Describe identity, wardrobe, setting, and key props in text; omit invented image references.

**Does it guarantee consistency?** No. The skill emphasizes continuity constraints, but footage still needs review and iteration.

**What if the skill does not appear?** Check for an extra wrapper folder, the exact `SKILL.md` filename and intact frontmatter, and whether your client reads that directory. Reload skills or restart. Avoid duplicate same-name installations.

**Why no background music by default?** Leaving music to post-production helps maintain a coherent soundtrack and mix. Explicitly request generated music to override this default.

## Files and maintenance

```text
hdr-seedance-2-5/
├── SKILL.md                  # Runtime skill instructions
├── agents/openai.yaml        # Codex metadata and default prompt
├── README.md                 # Chinese guide
├── README.en.md              # English guide
├── docs/
│   ├── examples.zh-CN.md      # Chinese worked examples
│   ├── examples.en.md         # English worked examples
│   └── visuals.md            # Artwork provenance and prompts
└── assets/                   # Cover, story image, bilingual workflows
```

Update a Git installation, substituting your actual directory:

```bash
git -C ~/.agents/skills/hdr-seedance-2-5 pull --ff-only
```

Compare, back up, or commit local edits before updating. Open an [issue](https://github.com/Victor-Alexander-Hao/hdr-seedance-2-5/issues) with a minimal brief, expected output, and the specific problem.

[SKILL.md](SKILL.md) is the source of truth for runtime behavior. See [visuals.md](docs/visuals.md) for artwork provenance and generation notes.
