# Sheffield to Paradise 🌴

A single-page Mauritius travel discovery site — hero, featured videos, category
grid, interactive region map, a marketplace-style search with filters, a brand
partner carousel, and the **Adam** chatbot.

It's a **static site** (one HTML file + an image). No build step, no framework,
no dependencies. That makes it fast to host and trivial to edit.

```
.
├── public/
│   ├── index.html        ← the whole site (HTML + CSS + JS in one file)
│   └── assets/
│       └── hero.jpeg     ← hero background photo
├── vercel.json           ← static hosting + asset caching config
├── package.json
└── README.md
```

---

## Deploy to Vercel

### Option A — drag & drop (fastest, no Git)
1. Go to <https://vercel.com/new>.
2. Choose **"Deploy"** → drag this whole folder in, **or** zip it and upload.
3. When asked for settings, leave everything default:
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: **public**
4. Click **Deploy**. You'll get a live `https://your-project.vercel.app` URL.

### Option B — from GitHub (recommended for ongoing edits)
1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Sheffield to Paradise site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
2. Go to <https://vercel.com/new>, **Import** the repo.
3. Settings:
   - Framework Preset: **Other**
   - Output Directory: **public**
4. **Deploy.** Every future `git push` auto-deploys.

### Option C — Vercel CLI
```bash
npm i -g vercel
vercel          # preview deploy
vercel --prod   # production deploy
```

---

## Run locally

No tooling needed — just open `public/index.html` in a browser.

To serve it like production (so the `/assets/hero.jpeg` absolute path resolves):
```bash
npx serve public
# then visit the printed http://localhost:3000
```

---

## How to customise

Everything lives in `public/index.html`. Search for these markers:

| What | Where to look |
|------|----------------|
| **Hero photo** | replace `public/assets/hero.jpeg` (keep the filename, or update `--hero-img` in the CSS `:root`) |
| **Social / video links** | search `instagram.com` and `youtube.com` in the HTML |
| **Brand partners** | the `BRANDS` array in the `<script>` — each has `name`, `url`, and an inline `svg` logo. Swap the SVG for `<img src="/assets/yourlogo.png">` to use a real logo file (drop the file in `public/assets/`). |
| **Places / listings data** | the data-building block near the top of the `<script>` (`CATEGORIES`, `NAMES`, `LOCS`) — replace the sample names with your real reviewed places |
| **Adam chatbot replies** | the `adamReply()` function — edit the keyword responses |
| **Stats numbers** | the `.stats` section markup (`data-count` attributes) |
| **Colours / theme** | CSS variables in `:root` at the top of the `<style>` block |

---

## Notes

- The site is fully responsive (desktop + mobile) and needs no backend.
- The Adam chatbot is rule-based (keyword matching) so it works with zero API keys.
  To make it AI-powered later, wire `adamReply()` to a serverless function.
- The place listings are realistic **sample** data — swap in your real reviews
  before going fully live.
