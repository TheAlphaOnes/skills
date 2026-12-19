# Skills

Skills for AI coding agents such as Claude Code. A skill is a folder with a `SKILL.md` file that teaches an agent how to do one kind of work well.

## Install

Show the skills in this repo:

```bash
npx skills add TheAlphaOnes/skills --list
```

Install one skill in the current project:

```bash
npx skills add TheAlphaOnes/skills --skill coding-guidelines
```

Add `--global` to install it for all your projects. You can also copy a skill folder into `.claude/skills/` by hand.

## Skills

### Code

| Skill | What it does |
| --- | --- |
| [coding-guidelines](coding-guidelines) | Keeps code simple, well structured, and consistent. Covers small edits, folder structure, reuse, shared UI components, and SOLID. |
| [living-architecture](living-architecture) | Scans a codebase and writes an `ARCHITECTURE.md` made of Mermaid diagrams. |

### Design

| Skill | What it does |
| --- | --- |
| [maya-design](maya-design) | The Maya design system: tokens, component blueprints, motion, and interaction rules. |
| [design-taste-frontend](design-taste-frontend) | Helps an agent design landing pages, portfolios, and redesigns that do not look like templates. |
| [frontend-design](frontend-design) | Guides visual direction, typography, and layout for new or existing UI. |
| [userinterface-wiki](userinterface-wiki) | Reviews web UI against best practices for animation, CSS, audio, typography, and UX. |
| [hairline-create](hairline-create) | Draws an isometric line figure that responds to the pointer, as one HTML file. |
| [hairline-adopt](hairline-adopt) | Turns an SVG into a Hairline figure. Requires `hairline-create`. |

### Writing and content

| Skill | What it does |
| --- | --- |
| [asd-ste100](asd-ste100) | Rewrites text in Simplified Technical English, so that people and agents do not misread it. Includes a checker script. |
| [openfranz](openfranz) | Builds a content library from public Instagram posts, then writes hooks, scripts, and content plans from it. |

## Use a skill

In Claude Code, type the skill name as a command, for example `/coding-guidelines`. The agent can also load a skill by itself when your request matches the skill's description.

## Credits

Other authors made these skills. The copies here do not update automatically. Go to the original repo for the latest version.

| Skill | Author | License |
| --- | --- | --- |
| asd-ste100 | Dustin Yuchen Teng, [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | [MIT](asd-ste100/LICENSE) |
| design-taste-frontend | Leonxlnx, [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | [MIT](design-taste-frontend/LICENSE.txt) |
| frontend-design | Anthropic, [anthropics/skills](https://github.com/anthropics/skills) | [Apache 2.0](frontend-design/LICENSE.txt) |
| hairline-adopt, hairline-create | Lucas Marques, [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) | [MIT](hairline-create/LICENSE.txt) |
| userinterface-wiki | Raphael Salaja, [raphaelsalaja/userinterface-wiki](https://github.com/raphaelsalaja/userinterface-wiki) | [MIT](userinterface-wiki/LICENSE.txt) |

## License

The [MIT License](LICENSE) applies to this repo, except for the skills in Credits. Each of those skills keeps the license of its author.
