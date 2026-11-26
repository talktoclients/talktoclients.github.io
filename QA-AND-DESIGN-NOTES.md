# Design decisions, adversarial QA, and remaining checks

## Source review

- Opened and inspected the exact user-supplied 2020 EPUB, including all chapter files `add_ch01.xhtml`–`add_ch11.xhtml`.
- Verified all 11 chapter titles against the original text.
- Retained original named frameworks: Big Three; stakeholder mapping and empathy; meeting preparation; implicit/explicit listening; Thank–Repeat–Prepare; three response strategies and five response tactics; twelve messages across Business/Design/Research/Limitations; IDEAL; follow-up and managing change; executive responsibilities.
- Linked each chapter to named original source sections where identified. EPUB page numbers vary by viewer.
- Clearly labeled original scripts and prompts as teaching adaptations; avoided passing them off as quotations.

## UX principles used

- **Clear wayfinding:** primary navigation always has Home, Find What to Say, chapters, and themes. Structural breadcrumbs locate content; contextual Back returns to the reader's entry context.
- **Multiple discovery methods:** use a chapter index, thematic index, or situation search rather than assuming one mental model. Search covers all full text, not merely titles.
- **Recognition over recall:** theme cards show labels/descriptions; chapter titles remain visible; “In this chapter” links expose all major sections.
- **Reduced friction:** chapters are continuous pages rather than three separate lesson pages; switching sections does not introduce redundant page-level Back controls.
- **Progressive disclosure:** Reading Tools is accessible by labeled button and closed by default; not auto-hidden on a timer.
- **Responsive layout:** same shared content-width grid for homepage heading, search, and cards, addressing screenshot alignment bug. Mobile uses labeled Home, Reading tools, and Menu controls.
- **Cognitive accessibility:** predictable page structure, explicit headings, low-animation interaction, focus styling, reading size adjustment, clear differences between book concepts and example scripts. These are design rationales, not proof of ADHD-specific effectiveness.

Research references:
- W3C COGA, *Making Content Usable for People with Cognitive and Learning Disabilities*: https://www.w3.org/TR/coga-usable/
- W3C WCAG 2.2, *Target Size, Focus, Navigation*: https://www.w3.org/TR/WCAG22/
- Nielsen Norman Group, *Breadcrumbs*: https://www.nngroup.com/articles/breadcrumbs/
- GOV.UK Design System, *Back link*: https://design-system.service.gov.uk/components/back-link/

## Browser QA actually performed

- Chromium tested at widths **320, 375, 390, 768, 1024 and 1477 px**.
- Verified all **11 chapter cards** open; core reference sections render; chapter 7 table renders.
- Verified **8 theme cards** and theme → chapter section linking.
- Verified contextual Back from a theme and a chapter, browser Back across in-page section jumps, and returning from search results with query preserved.
- Verified complete search includes chapter numbers, frameworks, scripts, themes, question sections, and client situations. Fixed a natural-language query that originally returned no results.
- Verified responsive content does not horizontally overflow at tested viewport widths, and desktop hero/card left alignment matches exactly.
- Verified browser JavaScript syntax and no uncaught page exceptions in tested journeys.
- Verified dark mode, text-size controls, and focus mode. At 1.4× text scaling, tested viewports did not horizontally overflow.
- Checked foreground/background color contrast ratios for core light/dark text and primary actions (all sampled ratios exceed 4.5:1).
- Confirmed direct chapter-section links position the section beneath the mobile sticky header (after fixing duplicate scroll offsets).

## Adversarial issues found and corrected

1. Desktop hero was narrower and centered separately from cards, creating misalignment → one shared site-width wrapper.
2. Mobile controls depended on icon recognition → explicit labels, with sufficient tap targets.
3. Every chapter originally involved separate pseudo-pages for Principles/Scripts/Questions → one continuous document and internal section index.
4. Contextual Back initially could collapse to an unrelated chapter-index route → preserve entry history; browser Back handles section jumps independently.
5. Search was previously limited to chapter titles/themes → build a full-text in-browser index and result-type filters.
6. The suggested query `client disagrees` initially had zero matches → adjust normalization and theme aliases.
7. Direct deep-link scrolling had additive top spacing → corrected section offsets.
8. Focus mode risked hiding essential navigation → retain global navigation.
9. Reading-size adjustment initially affected only inherited body text and not rem-defined components → scale the document root font size.
10. Floating “Top” control could cover mobile reading material → hide it on narrow screens.

## Known limitations / next verification

- This was a **structured self-review with automated tests**, not an independent specialist-agent audit or participant usability study. No claim of WCAG conformance is made.
- Actual screen-reader testing (NVDA/VoiceOver), touch testing on physical devices, zoom/reflow audits, and testing with ADHD users are still recommended before declaring the design validated.
- The site is a condensed teaching/reference adaptation rather than a verbatim or exhaustive copy of each source chapter. Illustrative examples may require adaptation to actual client situations.
- The original EPUB figures are intentionally excluded from this public-ready package pending a publication-rights decision or independently created replacements.
- The full original book is not bundled. A publisher link is available on the About page; a private copy link should be added only in a restricted personal deployment if desired.
