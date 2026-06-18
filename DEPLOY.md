# Deploying the Naga SP Website (Claude Design → GitHub → Vercel)

This site is a **static site** — a set of `.dc.html` files plus a small runtime
(`support.js`) and an `assets/` folder. There is **no build step**. Whatever is in
the repo is what gets served.

The golden rule:

> **Claude Design is the source of truth. GitHub/Vercel is a mirror.**
> Always make design changes in Claude Design, then push the updated files to the repo.
> Do **not** hand-edit the `.dc.html` files in the repo — those edits cannot flow back
> into Claude Design, and your next export would overwrite them.

---

## What gets deployed

Deploy these (they are the live website):

- All `*.dc.html` files (pages + components)
- `support.js`  ← required runtime, must be present
- `assets/`     ← all product photos and images
- `vercel.json` ← routes `/` to the landing page
- `.vercelignore`

Do **not** deploy these (working files only — excluded by `.vercelignore`):

- `uploads/`     ← original source material
- `screenshots/` ← internal previews
- `*.md`         ← notes like this file

---

## One-time setup

1. **Create the repo** (you said you already have one on GitHub). Clone it locally:
   ```bash
   git clone https://github.com/<you>/<your-repo>.git
   cd <your-repo>
   ```

2. **Export the project from Claude Design.** Use the download card I provide in chat
   (whole project as a zip). Unzip it.

3. **Copy the files into your repo folder.** Copy everything EXCEPT `uploads/` and
   `screenshots/`:
   ```
   *.dc.html
   support.js
   assets/
   vercel.json
   .vercelignore
   ```

4. **Commit and push:**
   ```bash
   git add .
   git commit -m "Initial Naga SP website"
   git push
   ```

5. **Connect Vercel:**
   - In Vercel → *Add New Project* → import your GitHub repo.
   - **Framework Preset: Other** (it's a plain static site).
   - **Build Command:** leave empty.
   - **Output Directory:** leave empty / `.` (root).
   - Deploy.

   `vercel.json` makes the root URL (`yoursite.vercel.app/`) load
   `Naga SP Landing.dc.html` automatically, so visitors never see the long filename.

---

## Making changes later (the round-trip loop)

Every time you want to update the live site:

1. Make the change **in Claude Design** (here).
2. Re-download the project zip.
3. Copy the changed files into your repo folder (overwrite).
   - Tip: re-copy the whole set; it's simplest and safe. Or copy just the files you
     touched (e.g. one `.dc.html` and any new images in `assets/`).
4. ```bash
   git add .
   git commit -m "Update: <what changed>"
   git push
   ```
5. Vercel auto-deploys the new commit in ~30–60s. Done.

### Optional: preview before going live
Pushing to a **non-main branch** (or opening a Pull Request) gives you a Vercel
**Preview URL** without touching production. Merge to `main` when you're happy.

---

## FAQ / gotchas

- **Filenames have spaces** (`Naga SP Landing.dc.html`, `Peta Jangkauan.dc.html`).
  That's fine — browsers and Vercel handle them. Do **not** rename them, or the
  internal `<dc-import>` references between files will break, and Claude Design will
  no longer match your repo.
- **`support.js` must ship.** It's the runtime that assembles each page and loads the
  shared header/footer. If it's missing, pages render blank.
- **Fonts** load from Google Fonts over the internet — no action needed.
- **Adding a new product photo:** it must live under `assets/` and be referenced from
  the catalog data inside `Naga SP Landing.dc.html`. Easiest to do that change here in
  Claude Design, then re-export.
- **Custom domain:** add it in Vercel → Project → Settings → Domains. No code change.

---

## Quick reference

| Task | Where |
|------|-------|
| Design / content changes | Claude Design (here) |
| Source of truth | Claude Design |
| Version history & hosting | GitHub + Vercel |
| Trigger a deploy | `git push` |
| Production entry URL | `/` → `Naga SP Landing.dc.html` (via `vercel.json`) |
