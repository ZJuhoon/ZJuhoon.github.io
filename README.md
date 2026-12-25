# Zhirou Zhang — Personal Portfolio

Static personal website, published with **GitHub Pages**:

### → https://zjuhoon.github.io/

## Pages

| Page | What |
|---|---|
| `index.html` | home / welcome |
| `about.html` | background |
| `academics.html`, `achievements.html`, `coursework.html` | study |
| `projects.html` + `project-robotics.html`, `project-silicone.html`, `project-storytelling.html` | projects |
| `resume.html` | resume summary (no PDF download) |
| `hobbies.html` + `hobbies-travel.html`, `hobbies-anime.html` | hobbies |
| `learning-philosophy.html` | learning philosophy |
| `contact.html` | “Say hello” card — contact details are not published |
| `assets/` | photos, music, video |
| `css/styles.css` | stylesheet |

## Structure

Plain HTML + CSS, no build step, no JavaScript frameworks. Every link and asset path is
relative, so the site works from any sub-path.

```
index.html … *.html    15 pages
css/styles.css
assets/                images, audio, video
.nojekyll              tell GitHub Pages to serve files as-is
```

Total size ≈ 44 MB (the biggest file is a 33 MB video under `assets/anime/`).

## Local preview

```powershell
python -m http.server 8000
# then open http://localhost:8000/
```

or just open `index.html` in a browser.

## Publishing

This repository is the GitHub **user site**: the repository name is exactly
`ZJuhoon.github.io`, branch `main`, root folder. GitHub Pages serves it automatically at
https://zjuhoon.github.io/.

## Privacy

Before publishing, contact details were removed from the site:

- `contact.html`: the e-mail address, phone number and location block were removed, together with
  the front-end-only contact form (it did not send anything). The page now reads
  “Contact details are not published on this site yet.”
- `about.html`: the Location fact was removed.
- `resume/…Resume.pdf` (contained phone/e-mail) and its download link were removed;
  `resume.html` keeps the text summary.
- Photo metadata was checked: no EXIF / GPS data in the images.
