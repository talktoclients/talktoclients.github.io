# Articulating Design Decisions — practical reference

A self-contained, responsive HTML reference handbook based on Tom Greever's *Articulating Design Decisions*, 2nd edition (2020).

## Open it

Open `index.html` in a browser. The website requires no backend, installation, external fonts, APIs, or runtime network connection. When deployed to GitHub Pages, `index.html` serves as the homepage.

## Deploy to GitHub Pages

1. Create a repository for the website.
2. Upload `index.html`. The other files are optional development/reference resources.
3. In repository **Settings → Pages**, choose the appropriate deployment source and publish the repository branch/root containing `index.html`.
4. Open the URL shown in GitHub Pages settings.

**Privacy:** GitHub Pages may be publicly accessible even when the underlying repository is private, depending on hosting features and plan. Do not upload the original copyrighted EPUB or a complete book PDF as a public website asset. This package does not include those source files.

## Content and navigation

- **11 original chapter titles and 54 reference sections**: key principles, perspective, what to say, questions to consider, and caveats where appropriate. Chapter content appears on one continuous page.
- **8 editorial themes**, with 40 deep links into relevant chapter sections.
- **20 real-world client scenarios**, each featuring original illustrative scripts, what to avoid, and next steps.
- **Full-text search** across chapter content, practical scripts, questions, themes, and situations. Filter by result type. Search queries are reflected in the URL.
- Structural breadcrumbs, contextual Back, browser history, scroll restoration, in-chapter anchor navigation, theme cards, and direct-shareable links.
- Responsive desktop/mobile layouts, light/dark modes, adjustable text sizes, and an optional focus mode.

## Provenance and accuracy

The instructional information began with a chapter-by-chapter study guide and was checked against the user-supplied 2020 EPUB chapter structure and named frameworks. All eleven original titles were verified in the source. The specific dialogue, reflective questions, and eight-theme taxonomy are original teaching adaptations, **not direct quotations**. The source study guide is a summary, not an exhaustive replacement for the book.

Original book text and illustrations are not republished as an ebook. To see the original edition from its publisher, visit: <https://www.oreilly.com/library/view/articulating-design-decisions/9781492079217/>.

## Files

- `index.html`: complete website, all CSS/JS and content included; this is the only required deployment file.
- `design-reference-content.json`: structured source content, chapter/theme/situation mappings, and provenance notes. Useful for later edits.
- `QA-AND-DESIGN-NOTES.md`: test coverage, known limitations, and UX rationale.

When editing future content, update the structured content and regenerate/rebuild the HTML so the search index and page sections remain synchronized. Avoid editing two divergent copies of the content.
