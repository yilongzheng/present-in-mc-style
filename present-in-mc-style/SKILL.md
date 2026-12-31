---
name: present-in-mc-style
description: "One-stop Merrimack College design and branding skill. Design original, polished academic, cinematic minimalist Keynote-inspired, editorial, data-rich, and animated Frontend-style presentations using Merrimack's official 2025 visual identity. Create/rebrand editable PowerPoint (PPT/PPTX), self-contained HTML, actual LaTeX Beamer, presentation PDF, and supported Google Slides or other presentation formats; also apply the visual identity to reports, course handouts, websites, dashboards, social graphics, and print materials. Trigger on Present in MC Style, the former name Merrimack Color Branding Kit, Merrimack College, Merrimack/MC branding, Girard School of Business (GSB), school colors in a Merrimack context, MC slides, MC branding skill, or Merrimack-branded teaching materials."
---

# Present in MC Style

One skill for **presentation design + Merrimack visual identity**. Use the official [Merrimack College Visual Identity Guidelines (updated 2025)](https://www.merrimack.edu/wp-content/uploads/visual-identity-guidelinespdf.pdf) as the branding authority. Provide a distinctive, usable presentation or artifact, not just a recolor. Respect the brief, existing content, protected assets, and required output format. This is an independent educational design toolkit, not an institutionally approved template.

## Credits and provenance

- **Zara Zhang and Frontend Slides contributors** — [Frontend Slides](https://github.com/zarazhangrui/frontend-slides), open-source HTML presentation workflow (MIT; copyright (c) 2025 Zara Zhang); retain its [original MIT notice](references/frontend-slides-MIT-LICENSE.txt) when redistributing covered upstream material.
- **Merrimack College** — [Visual Identity Guidelines, updated 2025](https://www.merrimack.edu/wp-content/uploads/visual-identity-guidelinespdf.pdf), the authority for the color palette, typography, and mark-use guidance.
- **Minimalist Keynote Slides** — independent, AI-assisted personal design workflow inspired by general minimalist/keynote presentation aesthetics. Apple Keynote is an aesthetic reference, not an upstream skill or an endorsement; no Apple templates or proprietary assets are bundled.
- **LaTeX / Beamer and contributors** — [Beamer presentation class](https://ctan.org/pkg/beamer) and [xcolor](https://ctan.org/pkg/xcolor) underpin the custom MC Beamer theme.
- **ChatGPT / Codex** — AI-assisted cross-format integration and original MC starter assets, rather than attributing upstream work or skill authorship to the requesting instructor.

**Educational integration:** Yilong Eric Zheng combines these workflows for teaching and learning, with AI assistance; he does not claim authorship of the original sources.

See [Credits, provenance, and licensing notes](references/credits-and-licenses.md) for full source links, attribution boundaries, distribution guidance and the suggested public acknowledgment. Keep source and license credits when sharing the skill; course and presenter names are not skill authorship credits. Do not imply endorsement by any named source.

## Core palette

| Token | Official digital HEX | Role |
|---|---|---|
| Merrimack Blue | #003767 | Primary identity; titles, navigation, primary buttons, dark cover/background |
| Merrimack Gold | #FFDD00 | Supporting accent; rules, high-priority highlights, blue-ground titles, dark-on-gold buttons |
| Gray | #82868A | Complementary neutral; secondary marks, dividers, nonessential accents |

Use the exact HEX values for digital artifacts. The guideline's printed RGB entries do not mathematically match the HEX entries; do not silently substitute them. Read [official-guidelines.md](references/official-guidelines.md) for published RGB, CMYK and Pantone specifications, logo rules, typography, and source details. Use the printed specifications for their intended production workflows and consult Merrimack's branding office for uncertain print matches.

Use white or a light neutral for most content surfaces; reserve Merrimack Blue backgrounds and strategically placed Gold for covers, section openings, deliberate emphasis or other high-value moments. Do not use Gold for ordinary text on white. Use blue on gold, white or gold on blue, and dark text on light surfaces. Treat tints as derived colors, not additional official colors.

## Workflow for a presentation

Read [presentation-design-and-production.md](references/presentation-design-and-production.md) for the complete design-to-delivery procedure and composition recipes. Use the following sequence without requiring the user to invoke any other skill:

1. **Discover:** Determine audience, purpose, source facts, existing template, slide count/duration, intended format, density (live talk vs. reading handout), and new deck vs. existing deck. Ask only unresolved questions that materially affect the result; proceed directly when the brief is clear.
2. **Plan the story:** Plan a dedicated cover when appropriate, a useful opening, the explanations/evidence the audience needs, implications, and any requested exercise or conclusion. Preserve all required content, qualifications, terminology and citations. Separate verified facts from assumptions and simulated examples. Choose a specific layout for every slide; use strong visuals showing the actual relationship or comparison rather than decorative cards or filler.
3. **Choose a design direction** independently of the output format. Default to *MC Academic* for course lectures and research presentations. Choose *MC Minimalist Keynote* for live keynotes or a premium, restrained talk; *MC Editorial/Frontend* for visual storytelling and browser-first decks; *MC Analytics* for data, comparisons and business cases. If a named design is supplied, follow it and integrate the Merrimack palette without erasing the design. See the recipes in the presentation reference. Offer 2–3 genuine visual title-slide alternatives only when a creative direction is materially unresolved, and proceed when the user has chosen a style.
4. **Select the actual output format** using the table below. The kit contains sufficient core design instructions and assets to create an independent presentation. Use appropriate renderer/format skills internally; never require another user invocation. Preserve the user's existing workflow and requested output rather than switching it for convenience.
5. **Build, verify, deliver:** Use the palette and assets below. Keep slide contents native/editable where the format permits. Render/inspect every slide, verify exact colors, readability, content/notes/links, charts and units, logo rules, layout and functionality. Fix overflow and overlap, then render/reopen the saved output. Return the actual requested artifact(s) and briefly disclose significant limitations.

### Format routing (format is not style)

| Requested result | Production route |
|---|---|
| PPT / PPTX / PowerPoint, or slide deck with no format specified | Use a native editable presentation workflow available on the host (such as its presentation tool, PptxGenJS, or python-pptx); follow any applicable host guidance. Keep editable text, tables and charts, recurring layouts and notes. Default to 16:9 unless the source requires otherwise. |
| HTML / web slides / Frontend Slides | Create a self-contained, fixed 16:9 stage HTML with inline CSS/JS, responsive scaling without content reflow, keyboard/touch navigation, accessible focus/contrast and reduced-motion. Use [merrimack-slide-starter.html](assets/merrimack-slide-starter.html) as a functional baseline, or the installed Frontend Slides skill for its broader design presets/motion. |
| LaTeX / Beamer presentation | Create genuine 16:9 Beamer source and compile it to presentation PDF; use [beamerthemeMerrimack.sty](assets/beamerthemeMerrimack.sty) and [merrimack-colors.tex](assets/merrimack-colors.tex). Do not return an article-format report in place of requested slides. If the user only wants a LaTeX-like look in PowerPoint, keep that requested output instead. |
| PDF presentation | Produce a static, slide-sized PDF using the matching source format (HTML, Beamer or native slide export); do not convert to an upright article. State that animation/interaction is not present in PDF. |
| Google Slides / other native presentation formats | Use a supported native connector/destination where available; otherwise explain the actual supported import/export alternative. Never claim a native Keynote .key file or other unavailable format. |

If multiple formats are requested, build from a single slide outline and verified data/source manifest. Preserve corresponding slide order, labels, findings, and qualifications across formats. Keep PowerPoint editable and Beamer source genuine; don't use screenshots of HTML as the editable PPTX. Export/re-render each requested version.

### Specialized slide skills (optional internal extensions)

- For a full HTML preset catalog, style previews, advanced motion or PPTX-to-HTML extraction, use the installed skill named **frontend-slides** if available: read its SKILL.md and relevant selected style recipe. Apply its geometry, selected design and motion plus this kit's brand colors. Treat the Merrimack Academic preset as a practical option, not the only permitted style.
- For premium cinematic/minimalist editorial art direction, use the installed **minimalist-keynote-slides** skill if available: read its SKILL.md, then combine its typographic hierarchy, focused storytelling and varied compositions with the MC palette. Do not reproduce the exact proprietary deck designs, artwork, or visual identity of another brand.
- If optional skills are discoverable in the host, use them; otherwise use this kit's self-contained design recipes and HTML/Beamer starter assets. Do not assume host-specific skills, filesystem paths, tools, or permissions. If the requested renderer is unavailable, provide source or a supported fallback and disclose what could not be rendered. Always follow the active platform's required format-production and validation instructions.

## Non-presentation materials and rebrands

For reports, handouts, documents, sites and dashboards, read [implementation-patterns.md](references/implementation-patterns.md). Preserve content, citations, data, assets, required elements, existing layout and editable structures on rebranding-only requests. Update the presentation layer consistently, including masters/theme colors, backgrounds, typography, tables, charts, buttons, page furniture and callouts; do not arbitrarily recolor third-party logos, photos or semantic data colors.

## Reusable resources

- [CSS tokens](assets/merrimack-brand.css) for web/HTML/Frontend Slides.
- [JSON tokens](assets/merrimack-brand.json) for programmatic PowerPoint and charts (including portable slide design defaults).
- [HTML slide starter](assets/merrimack-slide-starter.html): standalone deck shell, 16:9 fixed stage, multiple MC layout types, accessible controls, keyboard, swipe, reduced motion, print, and optional inline editing. Replace all example/template text with the actual user's content, and verify.
- [LaTeX colors](assets/merrimack-colors.tex) and [Beamer theme](assets/beamerthemeMerrimack.sty): copy them into the deck's project directory (along with its main .tex) and load with `\usetheme{Merrimack}`; use `\MerrimackTitleFrame` for a dark cover, `\MerrimackSectionFrame{Title}` as needed, native Beamer figures/tables/blocks. Include required source assets when delivering.
- [Presentation design and production reference](references/presentation-design-and-production.md); [official guidelines](references/official-guidelines.md); [implementation patterns for other artifacts](references/implementation-patterns.md).

## Brand protection and personalization

Use licensed official typography where available; choose honest, visually appropriate fallbacks otherwise. Use approved institutional marks only, from the [Merrimack toolkit](https://www.merrimack.edu/toolkit) or user-provided authorized assets. Select the correct mark and clear space for dark/light backgrounds. If no appropriate verified mark is available, use plain institutional/course text or omit the mark; do not generate, trace, alter or invent a logo or composite lockup.

Add course/instructor information when appropriate. Use the exact course title, course code, and instructor name supplied by the requester or unambiguously known from their context. Do not assume an instructor identity for other users; leave optional personal details out when unspecified. Keep original report/source authorship distinct from the instructor. Disclose font substitutions, approval questions or other material design choices. For ambiguous official/print work, recommend brand@merrimack.edu.
