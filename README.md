# localcodepilot-site
Official website for LocalCodePilot, hosted on GitHub Pages.

Languages: Portuguese at `/`, English at `/en/`, Spanish at `/es/`.

Edit `index.html` for the Portuguese source and `translations.json` for English
and Spanish text. Run `python build_locales.py` and commit the generated
`en/index.html` and `es/index.html` pages. All versions share `styles.css` and
`demo.js`; terminal messages are localized in `demo.js`. The landing pages also
load `experience.css` for their visual design; documentation keeps `styles.css`.
The landing-page theme toggle follows the system on first visit and stores a
manual light/dark choice in browser local storage through `theme.js`.

Preview with `python -m http.server 4173 --bind 127.0.0.1`, then open `http://localhost:4173/`.
No build step is needed for hosting; translated pages also work without JavaScript.

## SEO and practical guides

The landing pages include localized titles, descriptions, social metadata, FAQ,
practical guide links and community contribution calls to action. The visual
direction presents the product as a local development workspace.

Run `python build_locales.py` after changing the Portuguese landing page or its
translation table. Run `python build_content.py` after editing the bilingual
guide content in that script. Commit the generated HTML files and `sitemap.xml`.
The sitemap includes all nine published page paths. `robots.txt` declares it.
Each translated page has its own canonical and reciprocal language alternates.
Spanish guide links explicitly lead to English until Spanish guides exist.

Analytics emits `download_click`, `github_click` and `guide_click` only after
analytics consent, with language, placement and destination (without query
parameters). Download clicks indicate intent, not completed downloads or installs.
Register these event names in GA4 as needed. Verify the production domain in
Search Console and submit `https://localcodepilot.com.br/sitemap.xml` after deploy.

External community posts and backlink outreach must be performed separately;
editing the website does not publish messages or create external backlinks.

## Current release

The download links point to `1.0.0-alpha.1`. The main Windows button downloads the
installer (`LocalCodePilotSetup-1.0.0-alpha.1-windows-x64.exe`; up to alpha 8 it was
named `LocalCodePilot-<version>-windows-x64-setup.exe`); the portable ZIP and
`SHA256SUMS.txt` are linked under the download cards. The files are not digitally
signed in this release, so the download section asks visitors to compare the SHA-256
with `SHA256SUMS.txt` before opening, then explains Windows' "More info > Run anyway"
step. It also tells Alpha 10 users to use "Atualizar agora".

This release's message is "your projects at the center": Projects is the home screen
(rows with state, reason, address and the current action), each project has its own
page, the sidebar has Projetos, Ambiente, Ajuda and Configurações, and only the four
states are used. Iniciar can turn on a stopped Docker or Podman and run pending Laravel
migrations, always with confirmation. The blog post `blog/localcodepilot-1-0-alpha-1/`
(PT and EN) describes only what is in the published release. The real screenshots
section still shows Alpha 9 captures and is labelled as such.

Container commands are shown before confirmation. Docker or Podman must be installed;
when the engine is stopped, the app offers to turn it on, with confirmation.
## Platform downloads

Windows cards link to the official 1.0.0-alpha.1 installer; the portable ZIP is a secondary link. The standalone
EXE is an update asset, not advertised as an installer. The macOS card links to
the experimental universal DMG for Intel and Apple Silicon. Linux remains
informational. Platform icons are local SVG assets shared across all languages.
