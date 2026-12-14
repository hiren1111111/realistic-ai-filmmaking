# Realistic AI Filmmaking

Plan believable performances, consistent product shots and clean edits with a reusable agent skill. Start with a brief, approved references or a failed take. Get shot directions that specify what changes on screen and what must stay fixed.

**[Read the 24-second sample ad](examples/last-train.md)** · [Skill instructions](SKILL.md) · [17-phase protocol](references/protocol.md)

## Try it

Download and extract the repository. For an agent that supports local skills, place the folder named `realistic-ai-filmmaking` in its skills directory. Keep SKILL.md directly inside that folder alongside agents, assets and references. Alternatively, attach SKILL.md and references/protocol.md to a chat and ask the assistant to follow them.

> Use $realistic-ai-filmmaking to plan a 24-second vertical ad for the attached travel mug. Give me three continuous eight-second shots. Keep the lid, finish and proportions identical. Tell the story through action and sound. No speech, music or overlay text.

For a correction, attach the clip and try this request.

> Inspect the handoff at 00:04. Identify the first visible continuity error. Rewrite only the affected action beat and preserve the approved camera, lighting and wardrobe.

## What to supply

| Input | Useful detail |
| --- | --- |
| Brief | Audience, emotional change, product benefit and exclusions |
| References | Label each approved character, location, product and prop image |
| Delivery | Aspect ratio, final runtime, model version and clip limits |
| Sound | Language, exact lines, voice reference or silence |

## How it works

1. Map the story to observable actions. Track screen direction, eyelines and prop positions between cuts.
2. Plan camera placement and optional 3D blocking. Adapt each prompt to the controls available in the chosen generator.
3. Test the hardest interaction first. Inspect actual footage against the weighted rubric and revise the smallest failing beat.

The skill supplies instructions. Rendering, 3D scene construction and video inspection depend on the tools available to the host. The 90/100 score is a review target. The files listed in phase 16 are outputs requested during a full research run.

## References

The protocol identifies [How I Make Realistic AI Films: Dialogue, Voice and Acting](https://youtu.be/Sl2n1j7w6xI) by The Bhavya Shah and a [supporting tutorial](https://youtu.be/yW6QFFrdsI8) as research sources. This package includes no video, transcript or verified timestamp analysis. The sample below is an original production exercise.

## Licensing

No open-source license has been selected for this release.
