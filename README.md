# mikheieva.com

Static HTML/CSS website for Viktoriia Mikheieva, with Ukrainian and English versions.

- Ukrainian: https://mikheieva.com/ (`index.html`)
- English: https://mikheieva.com/en/ (`en/index.html`)
- Shared styles: `styles.css`
- Local fonts, SVG icons and images: `assets/`
- Generated previews and downloadable packages: `output/` (ignored by Git)

Both pages include flag language links in the header and footer, translated metadata and image descriptions, canonical URLs, and reciprocal `hreflang` links. Flags and decorative icons use SVG to avoid platform-dependent emoji rendering. There is no JavaScript or build step.

GitHub Pages deploys `main` from the repository root. `CNAME` sets `mikheieva.com`. Cloudflare proxies the root and www records to GitHub Pages and redirects HTTP traffic to HTTPS.

For local preview, run `python3 -m http.server 8765` from this directory. Open http://127.0.0.1:8765/ or http://127.0.0.1:8765/en/.

Contact links use the supplied email, LinkedIn and Telegram destinations. WhatsApp links directly to https://wa.me/351967292476.

Content source: https://app.notion.com/p/4123d5e0169d80f9ae8cdca12a7399d4 (read 15 November 2026).
Visual reference: https://www.raulmermans.com/en/.
Palette: white, black, navy #1A365D, burgundy #752D43.
Fonts: Oswald and Manrope under SIL Open Font License; licenses included in `assets/`.

Validation: checked both languages at 320, 390 and 1440 px; checked header/footer language navigation, local asset paths, translated metadata and image descriptions. English niche images use the same 800 × 800 assets as the Ukrainian page.
