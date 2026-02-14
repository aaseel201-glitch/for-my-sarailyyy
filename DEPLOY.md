# Netlify deployment checklist

## Correct file structure (case-sensitive on Netlify)

```
/
├── index.html
├── question.html
├── yes.html
├── netlify.toml
└── images/          ← must be lowercase "images"
    ├── yumm.jpg
    ├── question.jpg
    ├── finnn.jpg
    └── hello-kitty.png
```

## Before you deploy

1. **Folder name**: The assets folder must be exactly **`images`** (all lowercase).  
   If it is named `Images` or `IMAGES`, rename it to `images`.

2. **Image filenames** (all lowercase):
   - `yumm.jpg`
   - `question.jpg`
   - `finnn.jpg`
   - `hello-kitty.png`

3. **Paths in code**: All references use root-relative paths:
   - `/images/yumm.jpg`
   - `/images/question.jpg`
   - `/images/finnn.jpg`
   - `/images/hello-kitty.png`
   - Links: `/index.html`, `/question.html`, `/yes.html`

## After deploy

If backgrounds still don’t load:

- In Netlify **Deploys** → **Deploy log**, confirm `images/` and the four files are in the published files.
- Open your live site, then **Browser DevTools** → **Network** tab, and check whether requests to `/images/yumm.jpg` (etc.) return 404 or 200.
