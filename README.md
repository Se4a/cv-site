# Vladimir Terentiev — Personal CV Site

One-page CV / portfolio site: dark Steam-style theme, FragBase demo video,
product metrics, AI pipeline, career timeline, downloadable PDF CV.

Built as a single static `index.html` (Tailwind via CDN, no build step) —
itself a demo of the AI-agent workflow it describes.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `cv.pdf` | CV downloaded by the "Download CV" button |
| `assets/fragbase-trailer-en.mp4` | FragBase overlay demo video (64 MB, loads only on click — `preload="none"`) |
| `assets/fragbase-capsule.jpg` | FragBase capsule image (brand block in the product card) |
| `assets/shot-*.jpg` | FragBase menu screenshots (video poster + gallery) |

## Deploy to GitHub Pages

Requires `git` and [GitHub CLI](https://cli.github.com/) (`winget install GitHub.cli`), already logged in via `gh auth login`.

```powershell
cd "F:\Programming\CS Plus 2\NEWZAI\cv-site"

git init -b main
git add .
git commit -m "CV site: one-pager, Steam dark theme"
gh repo create cv-site --public --source . --push
gh api repos/Se4a/cv-site/pages -X POST -f "build_type=workflow" -f "source[branch]=main" -f "source[path]=/"
```

The site goes live at **https://se4a.github.io/cv-site/** within a minute
(Pages must be enabled in repo Settings if the last command fails).

### Optional: custom domain

Buy any cheap domain, then in the repo: Settings → Pages → Custom domain →
`vladimirterentiev.dev` (example), add the `CNAME` record GitHub asks for.
HTTPS cert is issued automatically.

### Optional: shrink the video

The trailer is 64 MB (fine for Pages: under the 100 MB per-file limit, and it
only downloads when a visitor presses play). To make it lighter (~10–15 MB):

```powershell
ffmpeg -i assets/fragbase-trailer-en.mp4 -vcodec libx264 -crf 28 -vf scale=-2:720 -an assets/fragbase-trailer-en.mp4
```

## Updating

Edit `index.html`, then:

```powershell
git add . ; git commit -m "update" ; git push
```

## Why GitHub Pages (vs Vercel / Cloudflare Pages)

- Zero config for a static one-pager; free `https://<user>.github.io/<repo>/` URL.
- Repo doubles as public proof-of-work (clean commit history = AI-agent workflow).
- Vercel/Cloudflare Pages are equal on price (free) but add account/dashboard
  overhead with no benefit for a single static file; revisit only if a custom
  domain + contact form + analytics are added later.
