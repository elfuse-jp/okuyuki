# okuyuki

English | [日本語](README.ja.md)

**Your character art, ready to stream in 3D.**

Give [Claude Code](https://github.com/anthropics/claude-code) the design sheets of your character. The `ningyo` plugin turns them into a VRM 1.0 avatar that blinks, talks, smiles and moves in its own way. No drawings yet? Start from an idea.

> **ningyo** · 人形 · [ɲiŋɡʲoː] · *noun, Japanese*
>
> A doll. Written with the characters for *person* and *form*: a figure in the form of a person.
>
> <sub>Not the *ningyo* of Japanese folklore. That one is a mermaid, and a different word.</sub>

- **No 3D software needed.** You do not need Blender or any other 3D software to make the model.
- **A separate agent checks each modeling step.** One agent makes the part. Another agent checks it with numbers and images.
- **Made from code, so you can rebuild it.** The same inputs and the same tools version give the same model. On a different kind of CPU, the file can differ slightly.

https://github.com/user-attachments/assets/c2655573-1149-41a0-9f65-04476c421ac6

```sh
claude plugin marketplace add elfuse-jp/okuyuki
claude plugin install ningyo@okuyuki
```

Restart Claude Code, open an empty folder, and run `/ningyo:project-setup`.

![A fox-eared character made with ningyo. From the left: front, dancing with one hand raised, back, close-up of the face](plugins/ningyo/docs/images/model.webp)

## For VTubers

- **A standard VRM 1.0 file.** Use it in VTuber apps that support the format, such as Warudo, VNyan and 3tene V PRO.
- **A face that acts.** 5 expressions (happy, relaxed, sad, angry, surprised), blinking and 5 mouth shapes (ah, ee, oo, eh, oh).
- **Winks.** Each eye can also close on its own.
- **Hair that swings** when the character moves.
- **Motions included.** Waving and 9 other motions as VRMA files, plus motions made to suit your character.

## For game developers

- **Take it to your tools.** VRM is an open format, and there are add-ons that import it into Unity and Blender.
- **Change it later.** Edit the code for the hair or the sleeves, and build the model again. The code, the settings and the check records stay in your repository.
- **Your model, your terms.** You decide the terms of use of the models you make, and they are written into the file.

## How it works

You talk with Claude Code, and it does the modeling.

![The 11 steps from character art to a 3D avatar: art, body, hands, clothes, face, eyes, hair, expressions, paint, bones and details. Measuring lines are drawn over the art. On the right, the finished avatar dances with both hands raised](images/steps.webp)

- **It starts before the drawings.** It asks you questions until the character is clear, then writes an instruction for each drawing. Draw it yourself, commission an artist, or use any image tool.
- **No 3D generation service is used.** The body, face, hair and clothes are measured from your design sheets and modeled step by step.
- **Checks look from many directions.** Parts are compared with your design sheets and 3D references. A part with a problem goes back for a fix before the next step. You approve the final look.

## Usage

1. Open Claude Code in an empty folder and run `/ningyo:project-setup`. It shows what is missing, installs it after you approve, and prepares the folder.
2. Want to see something first? Ask: "Start `mina` (display name Mina) from the neutral template, and export the VRM." You get a plain model in `characters/mina/dist/mina.vrm`, without any drawing.
3. Decide the character with `/ningyo:character-design mina`. Answer its questions, or leave the parts you have no idea about to it.
4. Get the design sheets drawn with `/ningyo:character-art-brief mina`. Hand its instructions to whoever draws, and it checks the drawings that come back.
5. Run `/ningyo:model-produce mina`. It goes from the design sheets to the finished model.

Already have a profile and design sheets? Skip 3 and 4, and check them against the [requirements](plugins/ningyo/docs/character-design.md).

## Skills

| Skill | What it does |
|---|---|
| [`/ningyo:project-setup`](plugins/ningyo/skills/project-setup/SKILL.md) | Checks and installs the requirements, and prepares the folder |
| [`/ningyo:character-design`](plugins/ningyo/skills/character-design/SKILL.md) | Decides the personality, behavior and look with you, and writes the character profile |
| [`/ningyo:character-art-brief`](plugins/ningyo/skills/character-art-brief/SKILL.md) | Writes an instruction for each drawing, and checks the drawings that arrive |
| [`/ningyo:model-produce`](plugins/ningyo/skills/model-produce/SKILL.md) | Leads the whole 3D production, from the design sheets to the finished model |
| [`/ningyo:model-reference`](plugins/ningyo/skills/model-reference/SKILL.md) | Measures the design sheets, and makes the references to compare the model with |
| [`/ningyo:model-body`](plugins/ningyo/skills/model-body/SKILL.md) | Makes the body, clothes and shoes |
| [`/ningyo:model-hand`](plugins/ningyo/skills/model-hand/SKILL.md) | Makes the hands |
| [`/ningyo:model-face`](plugins/ningyo/skills/model-face/SKILL.md) | Makes the head and the expressions |
| [`/ningyo:model-eye`](plugins/ningyo/skills/model-eye/SKILL.md) | Makes the eyes |
| [`/ningyo:model-hair`](plugins/ningyo/skills/model-hair/SKILL.md) | Makes the hair |
| [`/ningyo:model-paint`](plugins/ningyo/skills/model-paint/SKILL.md) | Paints the textures |
| [`/ningyo:model-rig`](plugins/ningyo/skills/model-rig/SKILL.md) | Makes the body bend cleanly, and the hair and clothes swing |
| [`/ningyo:model-accessory`](plugins/ningyo/skills/model-accessory/SKILL.md) | Makes accessories that can be taken off |
| [`/ningyo:model-motion`](plugins/ningyo/skills/model-motion/SKILL.md) | Chooses and makes the motions that suit the character |
| [`/ningyo:model-review`](plugins/ningyo/skills/model-review/SKILL.md) | Looks for flaws from many directions, and lists what to fix |
| [`/ningyo:model-finalize`](plugins/ningyo/skills/model-finalize/SKILL.md) | Completes the settings and documents of the finished model, and opens a pull request |

`/ningyo:model-produce` calls the `model-` skills in order. Call one yourself to fix only that part.

## Requirements

- Claude Code, git, [Node.js](https://nodejs.org/) (22.18 or a later 22.x version, or 24 or later) and [uv](https://docs.astral.sh/uv/). uv downloads Python.
- Google Chrome for capturing images. Modeling and checks work without it.

You can install Node.js, uv and Chrome later. `/ningyo:project-setup` helps you with them.

## Learn more

- [The `ningyo` README](plugins/ningyo/README.md): what is in the plugin
- [Installing, CI and updating](plugins/ningyo/docs/install.md): use it only in certain repositories, run the commands yourself, choose a version, update
- [Character design](plugins/ningyo/docs/character-design.md): the profile and the requirements for the design sheets
- [Model production process](plugins/ningyo/docs/pipeline.md): every stage, from the design sheets to the finished model

## License

- **Code** (tools, skills, documents): [MIT License](LICENSE)
- **Assets** (the human body reference, the head and hand cut out of Vita, textures and so on): different for each asset. The source, the license and whether redistribution is allowed are in [Asset sources and terms](plugins/ningyo/README.md#asset-sources-and-terms).

## Bug reports and proposed changes

This repository is a copy exported from the development repository. Report bugs and requests as Issues. Pull Requests are not merged directly here. Changes that are accepted are moved to the development repository and included in the next version.
