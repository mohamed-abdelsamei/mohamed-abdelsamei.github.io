# Design system

`src/styles/tokens.css` owns colors, type families, layout widths and geometry. Change shared values there rather than adding page overrides.

- `global.css`: site shell, terminal-grammar primitives, buttons, cards, homepage sections, listings.
- `blog.css`: post header, the paper reading sheet, contents navigation, prose, tables and code.
- `case-study.css`: project header, facts grid and cover.
- `src/components/Icon.astro`: the only icon source (Lucide line icons at 1.5px stroke, Simple Icons brand marks). Icons are decorative; the link or button carries the text or `aria-label`.

Project pages use the same template and responsive rules. Titles, category, headline, summary, facts, optional icon, image dimensions, alt text and caption are validated content fields. Adding a project requires a Markdown entry, not a new stylesheet or a conditional on its ID.

## Direction

A hybrid of the personal "ma_ Systems Mono" brand and a readable editorial layer. There is **one theme**, the brand's dark palette: ink surfaces (`--bg #0b0d0c`, cards `#101413`) with the single phosphor accent (`#4ade8f`) used as punctuation for prompts, annotations, the current nav item, primary buttons, focus and the progress bar. Text on a phosphor fill is always `--accent-ink`. There is no light mode and no toggle.

Type: JetBrains Mono for chrome (nav, labels, metadata, buttons, tags, code); Space Grotesk for headings; Instrument Sans for prose. All self-hosted.

Terminal grammar carries the voice: `## section` headers (`.sec-hdr`, the `##` is an aria-hidden span), `// annotation` labels (`.anno`), `$ prompt` lines (`.prompt`), and commands as button labels (`./see_work`, `cat article.md`). Lowercase for labels; sentence case for prose.

Geometry is squared: no border radius except the round avatar, the round terminal dots and the favicon. 1px hairlines (`--hair`, `--hair2`) define every card and divider; there are no shadows. `.card` is the base surface; terminal chrome (`.term-bar` with three dots, the last one phosphor) frames visuals such as the trace waterfall, project images, the homepage "now" panel and code blocks. Whole-card links use `.stretched`.

## Deviations from the brand kit

The site follows the ma_ brand with these deliberate exceptions:

- **Type:** Space Grotesk headings and Instrument Sans prose alongside JetBrains Mono, for long-form readability.
- **Paper:** long-form bodies sit on a light sheet inside the dark theme.
- **Hover:** links, outline buttons, social icons and linked cards shift to phosphor on hover instead of fading opacity, because a fade on dim text reads as a disabled state. The filled primary button still fades opacity.
- **Icons:** a small Lucide set (arrows, mail, rss, calendar, clock, user, share) plus GitHub and LinkedIn marks supports the mono labels; icons never replace a text label.
- **Primary buttons:** at most two filled phosphor buttons per page, for the page's main actions (on the homepage, `./see_work` and `read case_study`); everything else is outlined.

## Reading

Articles and case studies are read on a white `.paper` sheet (`--paper-*` tokens, from the brand's light ramp: `#fafaf7` paper, `#2b312c` text), Instrument Sans 1.125rem/1.75, a ~68ch measure, forest-green links (`--paper-link #0b7a48`, the brand's light accent) and `##` heading marks. Code blocks stay dark ink terminals inside the paper. The header (title, deck, meta, poster), the sticky contents list (with the section being read highlighted, via `ContentsHighlight.astro`) and previous/next cards sit on the ink. Printing drops the chrome and prints the header and body as a plain light document. Under 700px the paper runs edge to edge.

## Motion

Subtle and only under `prefers-reduced-motion: no-preference`: color/border/opacity transitions, the blinking `ma_` underscore and terminal cursor, smooth anchor scrolling and a CSS-only reading-progress bar. The header is sticky; `--anchor-offset` keeps anchor targets clear of it. The homepage trace is a schematic of the documented SDK flow, not benchmark data.

Verify changes with `npm run check`, `npm run build`, `npm run check-site`, and `npm run check-seo`; inspect desktop and phone rendering.
