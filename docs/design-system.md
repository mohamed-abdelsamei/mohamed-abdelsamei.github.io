# Design system

`src/styles/tokens.css` owns theme colors, type families, spacing scale, and widths. Change shared values here rather than adding project overrides.

- `global.css`: shared site shell, navigation, trace feature, selected engineering notes, and archive layouts.
- `blog.css`: shared reading layout, contents navigation, prose, tables, and code.
- `case-study.css`: project header, facts panel, and media frame.

Project pages use the same template and responsive rules. Titles, category, headline, summary, facts, optional icon, image dimensions, alt text and caption are validated content fields. Adding a project requires a Markdown entry, not a new stylesheet or a conditional on its ID.

Use Space Grotesk for headings, Instrument Sans for reading and navigation, and JetBrains Mono for technical metadata and code. All are self-hosted. The editorial masthead pairs the portrait with a large name, while short rules derived from the trace bars mark section labels across the site. Ivory and peach form the light-mode surfaces; orange is the accent. Dark mode retains marine ink and uses a warm featured-work panel. The homepage trace is a schematic of the documented SDK flow, not benchmark data. Articles and case studies use a sticky contents list on wide screens and a native disclosure in narrower layouts. Motion is intentionally absent.

Verify changes with `npm run check`, `npm run build`, `npm run check-site`, and `npm run check-seo`; inspect desktop and phone rendering.
