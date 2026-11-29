# Taher Farouk portfolio — static site (no build step)
Upload the whole folder as-is to GitHub Pages, Cloudflare Pages or Netlify (drag & drop the folder or the zip contents). `index.html` must stay at the root.

## Add a new artwork
1. Put the image in `assets/images/works/` (JPG/PNG/WebP, ideally max 1400px on the long side).
2. Add an entry to `data/gallery.json` under `items`:
   `{"file":"my-work.jpg","title":"العنوان","description":"وصف قصير","category":"painting","w":1200,"h":900}`
   `w`/`h` (image pixel size) are optional but prevent layout shifts. `date` is optional.
3. Re-upload. Categories are listed in `categories` (add a new one there if needed).

## Deploy
- GitHub Pages: new repo → upload files → Settings → Pages → Deploy from branch `main` / root.
- Netlify: app.netlify.com/drop → drag the folder.
- Cloudflare Pages: Create project → Direct upload → select the folder.
After deploying, edit `og:image` in `index.html` to the full URL (e.g. https://yoursite/assets/og.jpg) so link previews work.
Opening `index.html` by double-click will not load the gallery (browsers block `fetch` on files); use the hosted URL or `python3 -m http.server`.
