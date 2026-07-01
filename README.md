# Sravan Kumar — Portfolio

A fast, self-contained personal portfolio for **Sravan Kumar**, Senior Full Stack Developer.
Hand-written HTML, CSS, and vanilla JavaScript — **no build step, no dependencies**.

## Preview locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Netlify or Vercel)

This is a static site — no build command needed.

**Netlify**
- Drag-and-drop the whole folder onto <https://app.netlify.com/drop>, **or** connect the git repo.
- Settings are pre-configured in `netlify.toml` (publish directory = project root, no build command).

**Vercel**
- Import the repo at <https://vercel.com/new> and deploy. `vercel.json` is already set up.
- Framework preset: **Other**. Build command: *(none)*. Output directory: `.`

## ✅ Before you share the link — 2 quick edits

1. **LinkedIn URL.** Replace the placeholder `https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE`
   with your real profile URL. It appears in two spots in `index.html`
   (search for `data-linkedin`) — one in the hero, one in the contact section.

2. **Social preview URL (optional but recommended).** LinkedIn/Twitter need an **absolute**
   URL for the share-preview image. After you know your final domain, update these lines in
   the `<head>` of `index.html`:

   ```html
   <meta property="og:url"   content="https://your-domain.com/" />
   <meta property="og:image" content="https://your-domain.com/assets/img/og-image.png" />
   ```

   Then re-scrape with the [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/)
   so the new preview shows up.

## Updating content

- All text lives in `index.html` (single file, clearly sectioned).
- Colors, spacing, and theme are CSS variables at the top of `assets/css/styles.css`.
- Interactions (scroll reveal, counters, mobile menu) are in `assets/js/main.js`.
- The share/preview image is generated from `assets/img/og-image.svg`.
  To regenerate the PNG after editing it:

  ```bash
  rsvg-convert -w 1200 -h 630 assets/img/og-image.svg -o assets/img/og-image.png
  ```

## Structure

```
.
├── index.html                 # all page content
├── assets/
│   ├── css/styles.css         # theme + layout
│   ├── js/main.js             # interactions
│   ├── img/favicon.svg        # monogram favicon
│   ├── img/og-image.svg/.png  # social share preview
│   └── SravanKumar_Resume.docx# downloadable résumé
├── netlify.toml               # Netlify config
├── vercel.json                # Vercel config
└── robots.txt
```
