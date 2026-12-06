# Taher Farouk portfolio — static site (no build step)
Upload the whole folder as-is to GitHub Pages, Cloudflare Pages or Netlify (drag & drop the folder or the zip contents). `index.html` must stay at the root.

## Add a new artwork
1. Put the image in `assets/images/works/` (JPG/PNG/WebP, ideally max 1400px on the long side).
2. Add an entry to `data/gallery.json` under `items`:
   `{"file":"my-work.jpg","title":"العنوان","description":"وصف قصير","category":"painting","w":1200,"h":900}`
   `w`/`h` (image pixel size) are optional but prevent layout shifts. `date` is optional.
3. Re-upload. Categories are listed in `categories` (add a new one there if needed).

## Languages (Arabic / English)
Arabic is the default (`<html lang="ar" dir="rtl">`). The button in the header switches the whole page to English and back; the choice is remembered in the browser, and `?lang=en` opens the English version directly, e.g. `https://baraataher-cyber.github.io/Taher_/?lang=en`.

- Page text: the English strings live in `js/i18n.js`, keyed by the Arabic text in `index.html`. Add a key there for every new line of Arabic text, otherwise that line stays Arabic in English mode.
- Gallery: each item in `data/gallery.json` has `title_en` and `description_en`, and each category has `label_en`.
- CV: `assets/Taher-Farouk-CV.pdf` is the Arabic CV and `assets/Taher-Farouk-CV-EN.pdf` the English one. The CV links in the header and the hero follow the visitor's language; each file also has its own direct link.

## Deploy
- GitHub Pages: new repo → upload files → Settings → Pages → Deploy from branch `main` / root.
- Netlify: app.netlify.com/drop → drag the folder.
- Cloudflare Pages: Create project → Direct upload → select the folder.
After deploying, edit `og:image` in `index.html` to the full URL (e.g. https://yoursite/assets/og.jpg) so link previews work.
Opening `index.html` by double-click will not load the gallery (browsers block `fetch` on files); use the hosted URL or `python3 -m http.server`.
