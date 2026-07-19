# Methu Himsath — Portfolio (Static HTML/CSS/JS)

A single-page, dependency-free portfolio rebuilt to match your Lovable site —
Hero, About, Skills, Projects, Contact — with fade/slide-in scroll animations
(`IntersectionObserver`, respects `prefers-reduced-motion`). No framework, no
build step, so it deploys to GitHub Pages with zero configuration.

## Files

```
index.html                     ← the whole site (HTML + CSS + JS in one file)
assets/profile.png             ← your portrait
assets/project1-home.png       ← Student Management System screenshot 1
assets/project1-form.png       ← Student Management System screenshot 2
assets/Methu_Himsath_CV.pdf    ← your CV (linked from the nav "CV" button
                                  and the "Download CV" button)
```

## What's already filled in for you

- Name, tagline, and bio (from your CV / site screenshots)
- Education: BSc Cyber Security, SLTC · Languages: EN · SI · TA
- Skills: Java, SQL, Debugging, Cyber Security, MS Office, UX & Photoshop
- Projects: Student Management System (with your real screenshots) and
  Personal Portfolio Website
- Contact: Gmail, phone, GitHub, LinkedIn, Sri Lanka

## What you may want to personalize further

- The **Personal Portfolio Website** project currently shows a placeholder
  icon tile instead of a screenshot (I didn't have an image for it) — replace
  `assets/` with a real screenshot and swap the `<div class="placeholder-media">`
  block in `index.html` for an `<img>` tag if you'd like.
- Project links currently point to `#` / your GitHub and LinkedIn profiles —
  add direct links to each project's repo if you have them.

## Deploy to GitHub Pages

1. Create a GitHub repository (or use an existing one).
2. Upload `index.html` **and** the whole `assets/` folder to the repo root
   (keep the folder structure — don't flatten it).
3. Repo → **Settings** → **Pages** → Source: **Deploy from a branch** →
   Branch: **main**, folder: **/(root)** → **Save**.
4. Your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

No workflow file, no build step — nothing that can throw a webpack/Bun/Node
error like before.

## Editing later

Everything is in plain HTML/CSS — open `index.html` in any text editor,
search for the text you want to change, and edit it directly. Refresh your
browser to preview.
