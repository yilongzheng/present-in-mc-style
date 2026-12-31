# Present in MC Style

A portable, independent educational Agent Skill combining presentation-design workflows and Merrimack College visual identity across PowerPoint, HTML, LaTeX Beamer, PDF, and other supported formats.

## Original creators and sources — read first

- **[Frontend Slides](https://github.com/zarazhangrui/frontend-slides) — Zara Zhang and contributors.** The original open-source HTML presentation workflow and visual design inspiration. MIT License, copyright (c) 2025 Zara Zhang. [Original license notice](present-in-mc-style/references/frontend-slides-MIT-LICENSE.txt).
- **[Merrimack College Visual Identity Guidelines (2025)](https://www.merrimack.edu/wp-content/uploads/visual-identity-guidelinespdf.pdf).** Institutional authority for brand colors, typography and approved mark usage.
- **Minimalist Keynote Slides.** Independent AI-assisted minimalist presentation workflow inspired by editorial and keynote aesthetics; not an Apple product, template, or separately identified third-party project.
- **[LaTeX](https://www.latex-project.org/), [Beamer](https://ctan.org/pkg/beamer), [xcolor](https://ctan.org/pkg/xcolor), and contributors.** Foundation for genuine Beamer presentations.

**Educational integration:** Yilong Eric Zheng combined these workflows with AI assistance (ChatGPT/Codex) for teaching and learning. He does not claim authorship of the original skills, upstream projects or Merrimack identity. Full [credits and licensing](present-in-mc-style/references/credits-and-licenses.md).

This is an independent educational resource, not an official or endorsed Merrimack College, Apple, OpenAI, or Anthropic product. No college logos or proprietary fonts are bundled.

## Get started

**[Student installation guide and style preview](https://yilongzheng.github.io/present-in-mc-style/)** · **[Download skill ZIP](https://yilongzheng.github.io/present-in-mc-style/downloads/present-in-mc-style.zip)** · [Read SKILL.md](present-in-mc-style/SKILL.md)

Review the skill and its files before installing. Availability depends on your tool, plan, workspace rules and supported output/rendering tools. No API key or external installation script is required by this package.

| Platform | Installation |
|---|---|
| ChatGPT | If Skills are available: open Plugins > Skills > Add > Upload from your computer, and upload the skill ZIP. Review/approve the scan if required. [Official help](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). |
| Claude | Customize > Skills > + > Create skill > Upload a skill; select the ZIP, then enable the skill. [Official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude). |
| Claude Code | Extract the ZIP. Copy its entire `present-in-mc-style/` folder into `~/.claude/skills/` (personal) or `.claude/skills/` (project). [Official docs](https://code.claude.com/docs/en/skills). |
| Codex | Extract the ZIP. Copy the whole skill folder into your supported skills directory; e.g. `.agents/skills/` inside the project, or the user skills directory supported by your Codex version. [Official docs](https://developers.openai.com/codex/skills). |
| Other Agent Skills-compatible hosts | Install the whole folder using the host's documented skill discovery method. [Open standard](https://agentskills.io/specification). |
| No Skills support | Attach or paste SKILL.md with its relevant references and templates as instructions for a chat. It is not a permanent install and actual file-generation support varies. |

Try: "Use Present in MC Style to make an editable six-slide PowerPoint explaining customer acquisition cost and lifetime value. Choose MC Analytics and use a clearly labeled hypothetical dataset."

## Design directions

| Style | Best for |
|---|---|
| MC Academic | Lectures, research, course materials |
| MC Minimalist Keynote | Live talks and focused storytelling |
| MC Editorial / Frontend | Browser-based presentations and visual storytelling |
| MC Analytics | Data, comparisons, marketing and business cases |

Digital palette: Merrimack Blue `#003767`, Merrimack Gold `#FFDD00`, Gray `#82868A`. Use published print specifications where appropriate. See the [official-guidelines reference](present-in-mc-style/references/official-guidelines.md).

The package includes a self-contained HTML slide starter, real Beamer theme and color definitions, CSS/JSON brand tokens, design/format recipes and credits. Native editable PowerPoint is generated through the host's available presentation tooling; no binary PPTX master is bundled. Optional Frontend Slides and minimalist skills enhance the workflow when installed but are not required. Render/verify every presentation before delivery.

## License and maintenance

[MIT license](LICENSE) for original integration instructions and source templates only. The upstream Frontend Slides MIT notice is preserved separately. Merrimack marks, proprietary fonts and third-party materials remain with their respective rights holders; the toolkit does not grant rights to use them. Follow the original guidelines and applicable classroom policies. Report issues or suggest improvements via GitHub Issues.

The package is intended as a portable, versioned resource. The source and ZIP live here, not in a platform-specific marketplace. After downloading a new version, update/reinstall it using your tool's supported process.
