# Merrimack presentation design and production playbook

This playbook integrates the visual storytelling of a premium minimalist talk and the flexible layout/motion vocabulary of browser presentations with a shared, format-independent Merrimack identity. These design directions are practical interpretations of the official 2025 guidelines, not institutional templates or reproductions of proprietary keynote decks. See [Credits, provenance, and licensing notes](credits-and-licenses.md) for attribution to Merrimack College, Zara Zhang / Frontend Slides, the independent Keynote-inspired workflow, Beamer and the AI-assisted integration.

## 1. Plan content and visuals together

- Determine audience, desired learning/decision outcome, intended format, speaking vs. reading, length, and any required template. If the user gives the format and style, do not ask them to choose again. If format is unspecified, use editable native PowerPoint for teaching and business decks unless existing context establishes HTML/Beamer.
- For every slide, write its purpose, takeaway or topic heading, evidence/content, layout, and source/note requirement. Keep original source author separate from teacher/presenter. Open with a question, finding or context useful to the audience, not generic hype. Use clear ordinary language, concise headings, precise terms, and supported claims. Avoid generic AI slogans, unnecessary decorative numbering, fake labels, and repeated prose.
- For courses, cover concepts accurately, include specific examples, mechanisms, comparisons, worked examples, and relevant exercises or discussion questions. Reserve extra presenter explanation for notes, while leaving essential teaching material visible. For research, retain methods, sample/period, uncertainty, limitations and sources. For business and analytics, retain units, periods, benchmarks, denominators, data definitions, and recommendations grounded in evidence.
- Preserve required slide count, order/content/notes when updating an existing deck. Create a dedicated cover on new decks when the brief and format production guidance call for it. If an existing template or user-specified count governs, respect it. Plan slides at 16:9 (1920x1080 HTML stage / widescreen PPT / Beamer aspectratio=169), unless an explicit source requires a different ratio.
- Choose imagery when it has a purpose. Use relevant supplied, sourced or generated visuals according to the user's request and available tools. A strong type-only cover can be appropriate for a minimalist academic talk. Avoid illustrations that look like evidence but misrepresent actual data or subjects.

## 2. Choose one design direction

The brand colors are shared. Style sets composition, density, visual rhythm and suitable motion; format sets the authoring and delivery medium. Every direction works in PPTX, Beamer or HTML. Do not copy recognizable proprietary keynote decks or branded software interfaces.

| Direction | Best for | Design signature |
|---|---|---|
| MC Academic (default for lectures/research) | College lectures, workshops, conference talks, handout-quality slide decks | Blue cover and section dividers; light background on content; sans-serif hierarchy, compact evidence and useful diagrams; optional restrained gold rule; visible definitions, source notes and examples. |
| MC Minimalist Keynote | Speaker-led lectures, keynote, guest speaker, visionary presentation | Large cinematic typography, strong negative space, one focal point, dark Blue or white canvas, selective Gold emphasis. Alternate meaningful image, major finding, large number, or concept slides. Keep rigor; put supplementary detail in notes rather than omit essential information. |
| MC Editorial/Frontend | HTML/web presentation, case story, portfolio or campaign creative | Intentional asymmetry, large image/crop, editorial typography, clean columns and sophisticated contrast. Use optional purposeful progressive reveals; do not insert generic effects or repetitive cards. Can apply brand colors over an existing named Frontend preset without flattening its character. |
| MC Analytics | Marketing analytics, experiment/results, executive review, dashboard-to-deck | White/light surfaces, Blue focal data series, Gold labeled highlight, dark text, direct comparisons, annotated evidence, one dominant plot or aligned table, context/limitations beside the data. Use editable exhibits where supported. |
| Brand overlay only | User supplies an existing design or asks only to recolor | Retain slide size, content, spatial hierarchy, images, master geometry, slide count, notes, source links, important semantic colors and named design language. Map identity/background/text/accent/surface colors to MC tokens; fix contrast, not the narrative. |

If the user asks for style options, show 2–3 genuinely different title slide previews using identical meaningful sample content and the Merrimack palette. If the user requests a specific original Frontend preset and it is available, read that installed skill's selected style recipe; use its layout/motion plus MC brand constraint. Do not invent a named preset or retrieve an entire repo unnecessarily. If no preset is available, use an original interpretation and disclose that if material.

## 3. Portable visual system

Use [merrimack-brand.json](../assets/merrimack-brand.json) as machine-readable tokens.
- Blue #003767 is the anchor; Gold #FFDD00 is selective emphasis; Gray #82868A is a complementary neutral. Body text can use derived #192B3A, muted text #4D5155. The official Gray and Gold do not meet normal text contrast on white. Use dark text on white/light Gold; white or Gold on Blue. Tints such as #F0F3F6 and #FFF9D9 are supporting colors, not extra official colors.
- Typography: official Gotham family, Adobe Caslon complementary. If unavailable, choose one actual installed sans fallback (e.g., Montserrat, Inter, Aptos, Liberation Sans). Use a serif only when needed by the editorial/academic style and permitted by the output workflow. Label material fallback in the handoff. For multilingual material choose suitable installed glyph-rich font fallback.
- Widescreen engineering guide: safe side margin ~6% of width, top/bottom ~6–8% (adjust for title/footnote, template and image crop). For native PowerPoint on a 13.333x7.5 inch canvas, use these as proportions, not absolute slide coordinates; hero 48–72 pt, content title 32–44 pt, body roughly 20–28 pt (reading-first may use 17–22 pt if comfortably legible). Source notes small but readable. Size in actual units and validate line breaks; adapt for template instead of forcing a point size across formats. HTML baseline is 1920x1080, Beamer has its own physical units: translate the hierarchy and relative spacing instead of copying raw point/pixel values.
- Keep a consistent alignment system. Vary layout to tell the story; use clean open compositions rather than gratuitous rounded-card grids, rainbow schemes, gradients, badges, icon collections, wide stretches of tiny text, or repetitive logos. Give the evidence room. Retain semantic chart colors or use additional distinguishable data tones if meaning requires.
- Do not add an unapproved logo or fake GSB lockup. See [official-guidelines.md](official-guidelines.md) for approved variant, clearance and minimum sizes. Plain institutional or course text is appropriate where a verified mark is unavailable.

## 4. Composition recipes (all formats)

Choose based on communication need; do not treat every slide as a card grid.

| Layout | Use it to communicate | Compose |
|---|---|---|
| Cover / hero | Topic and audience | Deep Blue with white headline, small Gold emphasis, descriptive secondary information; when relevant, use the requester-supplied course + instructor wording verbatim. Keep source author separate. An optional relevant editorial crop may replace part of the Blue background. |
| Section transition | Meaningful topic change | Sparse Blue background, oversized white title, Gold accent, no filler. Count as a slide only when needed. |
| Concept explanation | Definition, mechanism, model | Light background, Blue heading, diagram/direct labels or 2–4 clear supporting points. Show actual relationships and terminology. |
| Key metric | One meaningful verified result | Oversized number with units, comparison/denominator/time context beside it, concise explanation and cite. |
| Comparison | Options, cohorts, changes or scenarios | Equal vertical alignment and shared scale; highlight difference directly with Blue/Gold where legible; label endpoints; include real data/qualifications. |
| Evidence chart | Trend, composition or relationship | Give plot >50% of canvas where useful; title accurately states the result or measure. Label axes, units, time periods, uncertainty, benchmark and key values. Use direct labels or explicit legend; use native chart and data in PPTX. |
| Table / worked example | Exact values or calculation | Align numeric values by column, label units, highlight a relevant row/step, retain inputs and interpretation. Split dense calculations before shrinking type excessively. |
| Visual split | Real example and implication | One high-quality meaningful image on left/right, clean crop and text block; label image/credit source if useful. Do not recolor photos as a branding trick. |
| Process or exercise | Sequence, method, task | Show ordered steps, visible task constraints and what the audience should produce; keep focus on actionable instruction. |
| Conclusion | Supported implication or next action | One clear takeaway, decision or discussion question, essential conditions and sources; dark or light theme. |

## 5. Production by format

**PowerPoint/native slides:** Follow current presentation production instructions, destination and template rules first, using this playbook for brand/art direction. Set theme/master/layout styles wherever supported. Use native text objects, charts, tables and actual numerical backing data; preserve speaker notes, citations, important original source visuals and meaningful chart encodings. Never export a screenshot-only file as editable PowerPoint. Provide an offline file or native live presentation according to the supported workflow and the user's explicit requirements. On unsupported formats, offer a supported editable alternative, not a fake extension.

**HTML slides:** Copy [merrimack-slide-starter.html](../assets/merrimack-slide-starter.html) or use the available Frontend Slides workflow internally. Starter provides a self-contained 1920×1080 fixed stage; resize uniformly with letterboxing at desktop/mobile dimensions rather than reflowing slide content. Replace all placeholder slides, optional editing examples and title. Use semantic headings, readable text and captions, keyboard arrows/space/Home/End, touch, progress, and focus. Provide reduced-motion CSS and use intentional reveals only if appropriate; static content must remain visible without motion. Inline CSS/JS and embed permissible local images or deliver a portable asset package; do not require CDN/fonts for readability. For preview options, produce genuine different visual treatments. Test on desktop, 1280×720, and mobile; verify keyboard, swipe, editing where enabled, save/download, and print PDF mode if requested. Do not publish without user request.

**LaTeX Beamer:** Copy [beamerthemeMerrimack.sty](../assets/beamerthemeMerrimack.sty) and [merrimack-colors.tex](../assets/merrimack-colors.tex) alongside the actual source. Start from:
```latex
\documentclass[aspectratio=169]{beamer}
\usetheme{Merrimack}
\title{Actual presentation title}
\subtitle{Course code and title} % replace with requested information, or omit
\author{Instructor or presenter name} % replace with requested information, or omit
\date{}
\begin{document}
\MerrimackTitleFrame
\begin{frame}{A useful slide title}
  % Replace with actual content, evidence, tables, and figures.
\end{frame}
\end{document}
```
Use \MerrimackSectionFrame{Section title} only where useful, and standard blocks/alertblocks for actual concepts/highlights. Compile actual .tex to 16:9 PDF (pdfLaTeX or XeLaTeX as needed; if using licensed fonts, choose an available compatible engine). Use native editable text, mathematical content, plots and figures; include project files/assets required to reproduce. Avoid article/report class when the user requests slides. Verify long headings, math, figures, footnotes, page/slide counts and final PDF. Deliver genuine .tex source and PDF when requested; disclose missing package/compile limitations honestly.

**Presentation PDF:** Export matching slide-sized document from the requested medium, with all intended content retained. HTML print mode should print exactly one slide per page, excluding controls, with text visible. Beamer compiles to slides, not letter-sized pages. Static PDF has no animation, touch navigation or editing. Render and inspect pages and ensure correct aspect ratio.

**Google Slides / other slide outputs:** Use the authorized connector/native workflow where available. Preserve template/destination and source-file semantics. If no native format is supported, give an honest editable PPTX/HTML/PDF alternative; do not claim unsupported exports (.key, .ppt binary etc.).

**Multiple formats:** Use a shared ordered slide-content manifest (headings, facts, labels, charts/table data, author/source, notes), but generate each format natively with its required geometry and capabilities. Compare final artifacts by corresponding slide and values. Make format-specific changes (e.g., motion only in HTML) transparent.

## 6. Verify before delivery

- Spot-check official exact HEX across theme, CSS, TeX and slide palette. Inspect actual content and text/contrast, mark type/clearance if used, source attribution, notes and font availability. Keep course identity accurate.
- Render actual final output and inspect every slide at intended size. Fix unintended overlap, clipping, tiny text, accidental wrapping, off-canvas objects, unreadable data or labels, wrong/missing source text, and broken media. Check long headings before duplicating a layout. Good output should preserve the main point and evidence, not merely look consistent.
- Check slide count against the brief (including cover/dividers), factual accuracy, content order, units, underlying editable data and correct requested file type. Verify delivered file opens. Follow platform-specific saving, output and delivery rules.
- Be concise in the handoff: state the style/format, link verified deliverable, mention any actual limitations (font fallback, logo unavailable, native editability or animation lost in conversion). Do not claim the deck is officially approved.
