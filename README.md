# Maruti Bandagar — Portfolio Site

A single-page portfolio: hero, experience, projects, skills, contact,
and a downloadable resume. Plain HTML/CSS/JS — no build step, no framework.

## Files

```
index.html                        <- everything: markup, styles, content, and script
resume/Maruti_Bandagar_Resume.pdf <- the file the "Download resume" button serves
```

## Deploy to GitHub Pages (free, ~5 minutes)

1. Create a new GitHub repo. If you want it at `https://<username>.github.io`,
   name the repo exactly `<username>.github.io`. Any other name works too —
   it'll just live at `https://<username>.github.io/<repo-name>/`.
2. Push these two items (`index.html` and the `resume/` folder) to the repo root:
   ```
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source → Deploy from a branch → `main` / `root`** → Save.
4. Your site goes live in 1–2 minutes at the URL GitHub shows on that same page.

From then on, updating the live site is just: edit `index.html` → `git add . && git commit -m "update" && git push`.
No rebuild, no deploy step — GitHub Pages picks it up automatically.

## How to update your content

Open `index.html` and scroll to the `<script>` block near the bottom — everything
starts at `const SITE_DATA = {`. That's the only part you need to touch for normal updates:

- **New job or role** → add an object to the `experience` array. Each role has an `orgs`
  array underneath it — if you worked for more than one company/product under the same
  designation at the same time, add multiple entries to `orgs` and they'll show grouped
  under that one role heading (this is how the current "Software Engineer" entry shows
  both Estatehub and eGalactic). Set `defaultOpen: true` on the role that should be expanded
  when the page loads (normally your most recent one) — everything else stays collapsed
  until the person clicks the arrow icon.
- **New project** → add an object to the `projects` array. Set `github` to the repo URL to
  show a clickable GitHub icon on the card, or leave it as `null` to hide the icon for
  projects without a public repo.
- **New skill** → add it to the relevant array inside `skills`
- **Change contact info** → edit the `contact` array. Entries with an `href` (LinkedIn, GitHub)
  render as a clickable link plus a copy icon; entries without one (email, phone) render as
  plain text with just the copy icon.
- **Swap your resume** → this is the one thing that isn't a code edit. Just replace the file
  at `resume/Maruti_Bandagar_Resume.pdf` with your updated PDF, **keeping the exact same
  filename**. Both download buttons on the site point at that fixed path, so whatever file
  sits there is what visitors get — no HTML changes needed. Workflow:
  ```
  # drop your new PDF in, overwriting the old one, keeping the same filename
  cp ~/Downloads/new_resume.pdf resume/Maruti_Bandagar_Resume.pdf
  git add resume/Maruti_Bandagar_Resume.pdf
  git commit -m "Update resume"
  git push
  ```
  Live in a minute or two, same as any other update.

The layout, cards, and styling all render automatically from this data — you don't need
to touch any HTML tags or CSS to add new entries.

## Notes

- Fonts (Space Grotesk / IBM Plex Sans / IBM Plex Mono) load from Google Fonts — the page
  needs an internet connection to render with the intended typefaces (it'll fall back to
  a system sans-serif otherwise, so it's never broken, just less on-brand).
- The site is fully static — safe to host on GitHub Pages, Netlify, or Vercel with zero changes.
- Update the `lastUpdated` value in `SITE_DATA` whenever you make a content pass, so visitors
  can see it's current.
