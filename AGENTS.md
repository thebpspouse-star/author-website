# Project guide

Static author website: plain HTML, CSS and JavaScript, no framework, no build step, no backend.

## Structure

- `public/`: the published site. Anything placed here is public.
  - `*.html`: one file per page. The header, nav and footer are repeated in each, so change all four together.
  - `styles.css`: all styles. Colors and fonts are variables in `:root`.
  - `script.js`: mobile menu and smooth scrolling for same-page links.
  - `img/`: original, full-size images.
- `netlify.toml`: sets the publish folder.

## Conventions

- Use classes in `styles.css`, not inline styles. Inline grid styles broke the phone layout in the original files. The single breakpoint is 800px.
- Serve images through `/.netlify/images?url=/img/<file>&w=<width>&fm=webp` with 1x and 2x sources. The originals are several MB.
- Links that open a new tab need `rel="noopener"`.
- Every page needs the Google Fonts links and its own meta description.

## Decisions

- The copy is the author's own, including personal and medical history. Do not reword it or add claims, quotes or reviews without being asked.
- The Overcoming Apraxia cover is a deliberate placeholder. Do not generate a stand-in cover for a real book.
- "Amazon (coming soon)" is a plain label, not a link, until a store URL exists.
- `author.png` was supplied as `author.jpg` but is a PNG, so it was renamed.
