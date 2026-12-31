# Cross-format implementation patterns

These are practical design recommendations built on the official palette, not additional official rules. Use the exact official colors for identity and clearly distinguish derived colors used for supporting surfaces, text or visualization.

## Shared visual hierarchy and accessibility

- Use Merrimack Blue as the recognizable anchor: a dark cover, headline, header, primary navigation or key metric. Use Gold sparingly: a small rule, emphasis on a blue surface, a selected state, a KPI accent, or a button with dark blue text. Keep content pages or slides mostly white or very light.
- Give each slide/page a clear heading and primary point. Maintain a consistent grid, generous margins, readable body text, meaningful whitespace, and an uncluttered reading order. Avoid patterned decorative clutter and redundant logo repetition.
- Set body copy to dark navy or dark neutral; official Gray is better used for nonessential accents/borders than small essential text.
- Calculated contrast: Blue/white ≈12.05:1, Blue/Gold ≈8.95:1, Gray/white ≈3.67:1, Gold/white ≈1.35:1. Use >=4.5:1 for ordinary text, >=3:1 for large text and important non-text UI; check actual combinations, including hover/focus states. Do not use white on Gold or Gold text on white.
- Use light navy tint #F0F3F6 for quote/neutral boxes and light gold tint #FFF9D9 for actionable recommendations. Dark neutral #4D5155 is a useful secondary text color. These are derived options, not official primary colors. Avoid using Gold as the only indicator of information.
- Highlight actions and meaning by labels, patterns, line styles or symbols as well as color. Never repurpose brand colors for semantic error/success or statistical signs when it would mislead.

## Slides (PPTX, Frontend Slides HTML, LaTeX Beamer)

- New teaching deck: use 16:9 unless a supplied template requires otherwise. Typical cover: Blue background, white title, Gold year/key phrase or thin rule, white course name or Gold course title where contrast permits, separate instructor and source attribution.
- Content slide: white background; strong Blue assertion heading, small Gold horizontal rule if useful, body in dark ink, charts/tables aligned with content. Use a gray/blue tint for supporting content and a light gold tint for key implications.
- Section divider: use Blue with white heading and one Gold accent. Do not alternate decorative colors without a purpose.
- For PowerPoint use native editable text, charts, tables and theme/master settings where possible. Apply the brand across all appropriate layouts, preserving slide count, data and notes for rebrands.
- For Frontend Slides, preserve the skill's original layout and motion capabilities while replacing CSS tokens; use the bundled CSS as a palette layer (do not replace the whole site design with a generated template). Ensure responsive dimensions, navigation, and keyboard access.
- For Beamer, set brand structure, title, frametitle, palette and block colors explicitly; Gold on Blue works, black/navy on Gold works. Use the TeX definitions included in the assets directory. If a template relies on a specific theme, adapt it rather than remove functionality.

## Academic documents (LaTeX, Word, PDF, handouts)

- Cover: Blue background with white heading and Gold rule/year, plus clearly differentiated author, course and instructor. For print-friendly materials, use a white cover with Blue heading and Gold rule instead.
- Body: white pages, Blue section heading, lightweight Gold rule, dark body text, muted footer/page numbers. Use soft blue/gray for quotes and soft Gold for action boxes.
- Use the TeX definitions via \input{merrimack-colors.tex} after xcolor is loaded, or copy their definitions into a standalone source. Use fonts that are actually installed/available in the user's compilation environment; don't add a missing licensed font dependency. Render and verify PDF output.
- For a Word document, configure native theme colors and paragraph styles, not merely cover colors. Preserve source content, links, and citations; avoid making body pages full-bleed dark unless requested.

## Websites, apps and dashboards

- Use CSS custom properties from assets/merrimack-brand.css, integrating with existing tokens/components. Blue for brand header or navigation; Blue or Gold primary actions with accessible labels; clear visible focus states and hover/active styles. Use white/light neutral surfaces and a balanced Blue/Gold ratio.
- A Gold button should have Blue text; a Blue button should have white text. Use Blue links on light backgrounds with a clear underline or other distinguishing cue.
- Keep original functional states, contrast, responsive layout, labels, and accessibility. Don't confuse institutional wordmarks with generic UI icons; obtain approved assets only if necessary.

## Charts and data visualization

- Default series: Blue for the focal or baseline metric, a muted blue for related data, Gray for comparison, Gold for a focused benchmark or key bar when a dark boundary/label ensures contrast.
- For charts on white, use dark data labels and outlined/light-gold fills for highlighted marks. Prefer direct labels, distinguishable hues/tints, markers, and line styles for multiple series; additional distinguishable data colors are allowed when needed and clearly not official brand extensions.
- Preserve axes, units, uncertainties, numbers and legend mappings. Never recolor positive/negative roles in ways that reverse meaning or alter evidence. Avoid using yellow and gray alone as an accessibility cue.

## Completion checks

- Source exact colors used; content/white space intact; no unintended recoloring of third-party marks.
- Blue/Gold identities dominate; no weak contrast or Gold body text on white; optional tints clearly distinguished.
- Brand typography or honest fallbacks; approved logo configuration with clear space and proper sizing if an official logo is used.
- Course/instructor identification only where relevant, original source attribution retained.
- Open and render final files. Report meaningful assumptions and any visual or font/asset limitations.
