# skills

I wanted one place to keep the skills I use with coding agents, so I can take them with me when I switch tools. Some are mine, like `contri` for GSoC and open-source work. The rest are here because they help me plan, write, review, or design things.

## How I use these

```sh
git clone https://github.com/cynicalmindset/skills.git
```

Pick the folder you need and copy the whole folder into your agent's skills directory. Each folder has a `SKILL.md` that tells the agent what to do. Keeping the whole folder matters because some skills also use scripts, examples, or other files next to it. You can also open this repo in your agent and ask it to read a specific `SKILL.md` for the task.

My [AGENTS.md](AGENTS.md) has my basic coding rules. I want the agent to read the repo first, ask about real decisions, and get straight to work when the change is simple. If a decision will matter later, I want to write down why we made it.

## Planning and architecture

| Skill | What I use it for |
| --- | --- |
| [grill-me](grill-me/SKILL.md) | Ask me questions one at a time so I catch gaps in a plan before writing code. |
| [grilling](grilling/SKILL.md) | Check the repo first, then ask me about the decisions the code can't answer. |
| [grill-with-docs](grill-with-docs/SKILL.md) | Work through a design with me and write down the important terms and decisions as we go. |
| [domain-modeling](domain-modeling/SKILL.md) | Give things clear names and write a glossary or a short note about an architecture decision. |
| [improve-codebase-architecture](improve-codebase-architecture/SKILL.md) | Find parts of the codebase that are hard to change and show me what I could simplify. |
| [codebase-design](codebase-design/SKILL.md) | Figure out what a module should handle and what the rest of the code needs to know about it. The architecture skill uses this too. |

## Coding and review

| Skill | What I use it for |
| --- | --- |
| [ponytail](ponytail/SKILL.md) | Make the smallest change that solves the whole problem. Reuse what's already there. |
| [fix-my-slop](fix-my-slop/SKILL.md) | Clean up a code diff. Drop obvious comments, extra wrappers, and needless branches while keeping the same behavior. |
| [thermo-nuclear-code-quality-review](thermo-nuclear-code-quality-review/SKILL.md) | Do a strict review for things that will be hard to maintain, like giant files or logic that's getting tangled. |
| [contri](contri/SKILL.md) | Find real bugs for open-source and GSoC contributions, check if someone already reported them, and draft an issue or PR. |

## Writing and frontend

| Skill | What I use it for |
| --- | --- |
| [unslop](unslop/SKILL.md) | Cut filler and phrases that make writing sound like it came from a template. |
| [in-my-own-words](in-my-own-words/SKILL.md) | Use samples of my own writing to make longer drafts sound like me. It needs writing samples to learn from. |
| [impeccable](impeccable/SKILL.md) | Improve a UI's layout, type, colors, and motion, and check how it works on different screens. |
| [forntend-job](forntend-job/SKILL.md) | Make a startup redesign and a frontend job pitch around it. This is the folder name I use, typo and all. |

## Where they came from

- The planning and architecture skills draw from [Matt Pocock's skills](https://github.com/mattpocock/skills).
- Unslop and the Thermo-Nuclear review are from [Cursor's plugins](https://github.com/cursor/plugins).
- Ponytail, In My Own Words, and Impeccable come from [Dietrich Gebert](https://github.com/DietrichGebert/ponytail), [Pelayo Méndez](https://github.com/pelayomendez/in-my-own-words), and [Paul Bakaus](https://github.com/pbakaus/impeccable).

The license files that came with the skills are in their folders.
