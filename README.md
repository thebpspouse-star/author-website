# Laura Baskall Smith: author website

A four-page website for author and advocate Laura Baskall Smith, covering two books, a bio, and links to the podcast, social channels and practice.

| Page | File |
|---|---|
| Home (books, Connect & Resources) | `public/index.html` |
| When Bipolar Moved In | `public/bipolar.html` |
| Overcoming Apraxia | `public/apraxia.html` |
| About | `public/about.html` |

## Technology

Plain HTML, CSS and a little JavaScript, with no build step. Hosted on Netlify, which publishes the `public` folder and resizes photos through the Netlify Image CDN. Fonts come from Google Fonts.

## Run locally

```bash
npm install -g netlify-cli
netlify dev
```

Opening the HTML files directly also works, except that photos do not appear, because they are served by the Image CDN.

## Waiting on content

- **Overcoming Apraxia cover:** add it as `public/img/apraxia-cover.jpg` and replace the `cover-placeholder` blocks in `index.html` and `apraxia.html`.
- **Amazon link for When Bipolar Moved In:** in `bipolar.html`, replace the `btn-soon` label with a link using the `btn btn-primary` classes.
