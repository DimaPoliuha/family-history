# Publish log (2026-12-04)
- Site built and committed locally (main, 1ad7c22, local git user DimaPoliuha). Not pushed.
- STOPPED at step 3: GitHub in Chrome not signed in (github.com/new redirected to login). Repo not created, Pages not enabled.
- Redactions: applicant name, mum, dad, grandma Ganna (-> "бабуся (жива)", Ушак kept as family name only), half-sisters (already unnamed), Valentyna's sisters, dad's birth-year hint (~1967-68), family-notes links removed (note added). No A-0055/56/66/73 in site or gallery. Volodymyr Bohza, uncle Roman, emails (except archive address), Kyiv: not present in report.
- Files:      107, size ~74 MB, none >90 MB; all local links resolve. noindex meta, robots.txt, .nojekyll added.

## Update: published
- Repo DimaPoliuha/family-history (public) created, pushed via SSH, Pages: main / root.
- URL: https://dimapoliuha.github.io/family-history/ -> 200 (after ~40s). Title, noindex meta, robots.txt, photo, sources/hq scan checked (all 200).
- Chrome tab closed.

## Update 2026-12-04: redesign
- Built by `bohza-poliuha/tools/publish_site.py` (explicit redaction list, base64 previews -> sources/previews/*.jpg lazy, only referenced files copied, family-notes excluded, privacy grep gate). index.html ~196 KB (was 18 MB).
- No longer published (not linked): side PDFs chobotar-line / petro-poliuha-1907 / tantsyreva-line (links were broken on the site; they contain living names), sources/hq/MANIFEST.csv, sources/A-0038 album PDF.
