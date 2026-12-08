# Portfolio

A copy of the template at <https://github.com/liuyang12/liuyang12.github.io> (Academic theme, MIT), with Raj's content in place of the template author's. The theme's code is copied unchanged. Only the personal content in `index.html` and `404.html` was edited.

- Preview: from the repo root run `python3 -m http.server 8000`, then open <http://localhost:8000/>.
- Live: GitHub Pages from the `main` branch, at <https://rajfirke.github.io/Portfolio/>. The site is indexable.

## What was copied unchanged

- `css/`, `js/`, `fonts/`: the template's files, with the same names (13 CSS, 10 JS, 32 font files, including the vendor script folder and the Fira Code font).
- `img/icon-*.png`: the template's icons.
- `.nojekyll`.
- The external scripts and stylesheets (jQuery, Font Awesome 5.6.0, Isotope, FancyBox, and the others), loaded from the same CDN URLs and with the same integrity hashes as the template.

## What was not copied, and why

The template's personal content, about 200 MB: `course/`, `pdf/`, `authors/`, `files/`, `proj/`, `talk/`, `post/`, `tags/`, `categories/`, `publication_types/`, the author's photos, the feeds, the search index, and the sitemap. These are the template author's CV, papers, photos, and course material, so they stay out of this repo.

## What was edited

`index.html`:
- Head: author, description, title, icons (now the template's own icons), canonical URL, Open Graph and Twitter tags, manifest, and the RSS and search metadata removed.
- Navbar: brand is "Raj Firke". Links are Home, Publications, Awards, Experience, Resume. The search and accessibility items are removed.
- Search overlay removed. The search index it used is not built for this site.
- Profile: placeholder portrait, name, role, affiliation, and icons (email, GitHub, LinkedIn, Medium).
- Sections: Biography, Ongoing Projects, News, Interests, Education, Teaching and Service, Publications with Patents, Honors and Awards, and Experience. Each uses the template's own markup.
- Footer: name, year, and a theme credit in place of the template's joke line.

`404.html`: the same head and navbar edits, and the suggestions list replaced with a plain "Page not found" message.

`index.webmanifest`, `manifest.webmanifest`: name and icons.

## Deliberate differences from the template

1. Icon row has four icons: email, Google Scholar, GitHub, LinkedIn, and Medium. The template's Twitter icon is omitted because no link was given.
2. The "Services" and "CV" nav labels are now "Experience" and "Resume", because those are the equivalent sections.
3. News rows have no category prefixes, so each row sits on one line as in the template.
4. Icon links have `aria-label`s, and the template's `aria-hidden` on the icon list is removed, so screen readers can reach the links.
5. Ongoing Projects and Patents are added. Ongoing Projects content is provisional.

## Sources and confirmed facts

- News dates (month and year in the date column; full days appear in the text where the owner gave them):
  - EMNLP 2026 (two papers): accepted for an oral presentation, notified 20 August 2026. Published 21 October 2026. Presented 24 October (paper 1) and 25 October (paper 2). Date column: Oct 2026.
  - GreenBench: presented at ICCUBEA 2026 in Pune, August 2026. Conference record dated August 2026.
  - ICTIS 2025 survey: first published online January 2026 (Crossref).
  - Patent 1 (IN Patent 575,881): filed June 2024, granted December 2025.
  - Patent 2 (application #202521025963): filed March 2025.
  - Red Hat: joined June 2024 as an apprentice, converted to Associate Software Engineer December 2024.
  - Teaching assistant at PCCOE: August 2023.
  - IJERT paper: first online January 2023.
  - Smart India Hackathon 2022: August 2022. Software grand finale was 25–26 August 2022 (ISRO and IIT Kanpur pages).

- Publication authors come from Crossref (EMNLP 2026 papers, GreenBench, ICTIS survey), arXiv (GreenBench), and IJERT (Hindi paper). The Scholar profile confirmed the paper list and the years.
- Patent 1 was filed June 2024 (application #202421048008) and granted in 2025 as IN Patent 575,881, according to Scholar.
- Patent 2 was filed in 2025 (application #202521025963) and is under review for grant.
- Confirmed by the owner: email `rajfirke23@gmail.com`, CGPA 8.94/10, B.Tech in Computer Engineering, the Google Drive resume link, the Google Scholar profile, the portrait photo, and the reviewer role.
- Hindi paper year is 2023, per Scholar and IJERT. The resume's 2022 is out of date.

## Open items

1. **Ongoing Projects.** The three items are provisional, drawn from earlier current-work notes. Send the real list and it will be replaced.
2. **News.** Entries and dates are confirmed from your files and the publishers' records. Send any further news and it will be added.
3. **Awards.** One entry. Send more if you have them.
4. **Reviewer role.** Shown as "Reviewer for the SAFE Workshop at AAAI 2027" (official name from safeworkshop.org/aaai-2027). Dated November 2026 in the news.
5. **Patent wording.** Patent 1 is shown as filed June 2024 and granted in 2025. Patent 2 is shown as filed. Confirm that matches your records.
6. **Stale resume files.** `assets/docs/Raj_Firke.pdf` and `Raj Firke.docx` don't mention Red Hat. The Resume link points at the current Drive file.
7. **Provena statistics** (★ 14, ⑂ 31, 3k+ PyPI/month, 30+ contributors) are from v1 and not verified.
8. **Indexing.** `noindex` has been removed now that this site replaces the previous one.

## Licences

- Academic theme: MIT. Full text in `LICENSE-ACADEMIC.md`.
- Libertinus Sans and Fira Code: SIL Open Font License. The licence text is in each font's folder under `fonts/`.
- Font Awesome, jQuery, and the other scripts load from their CDNs, as the template does.

## Checks run

- Computed styles on the key elements match the live template at 1440 and 390 pixels: 864 values per width. The only difference is the news hint, which depends on the row count.
- No JavaScript errors on load, with the template's own scripts running.
- The mobile menu opens and closes. The navbar hides after three seconds and reappears on scroll up, as in the template. The scroll-spy follows the sections.
- No horizontal page overflow at 390 pixels.
- Tags balanced in both pages. Every local file the pages reference exists.

## App icons

`img/app-tile-32.png`, `img/app-tile-192.png`, and `img/app-tile-512.png` are the owner's photo as a rounded square, with a corner radius of 22% of the width and transparent corners (RGBA). The manifest, the favicon, and the social image tags point at them. The file names are new so browsers stop serving the older circular icon. The navbar shows the name only, with no photo.
