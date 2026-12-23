# Arup Datta — Portfolio Website

Personal single-page portfolio website for **Arup Datta**, IT Project Manager & Computer Engineer based in Chattogram, Bangladesh.

## Files to Upload to GitHub Pages
Place these **exact 4 files** in the **root** of your GitHub repository:

1. `index.html` — Your complete, self-contained portfolio website (available in the document editor).
2. `Arup-Pro.jpeg` — Your headshot portrait displayed inside the circular Hero frame.
3. `.nojekyll` — An **empty** file (no extension, no content) so GitHub Pages serves your files directly without Jekyll processing.
4. `README.md` — This deployment guide.

> **Note:** All local paths are relative (`Arup-Pro.jpeg`), so your site will work seamlessly at both `https://username.github.io` and `https://username.github.io/repository-name`.

## How to Publish on GitHub Pages
1. **Create a repository:** Go to [GitHub](https://github.com/new) and create a new **public** repository (e.g., `username.github.io` for a root domain, or `portfolio` for a project page).
2. **Upload files:** Click **Add file > Upload files** and upload `index.html`, `Arup-Pro.jpeg`, and `README.md`.
3. **Add `.nojekyll`:** Click **Add file > Create new file**, name it `.nojekyll`, leave the content empty, and commit directly to `main`.
4. **Enable Pages:** Go to **Settings > Pages**.
5. Under **Build and deployment**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/(root)`
6. Click **Save**. Your live site will appear in 1–2 minutes at the URL shown at the top of the Pages settings screen.

## Quick Verification Checklist After Publishing
- [ ] Headshot (`Arup-Pro.jpeg`) loads inside the circular Hero frame
- [ ] Orbital rings rotate smoothly around the headshot
- [ ] All 5 company links open in a new tab (RockwonIT Global, Kar Communications, MightyRep, Genex Infosys Limited, AKCEYCOM Limited)
- [ ] Dark/light mode toggle works properly
- [ ] Email (`mailto:`), LinkedIn, and WhatsApp links + floating WhatsApp button work
- [ ] Mobile menu opens and closes cleanly