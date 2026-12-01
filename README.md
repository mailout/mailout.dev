# mailout/mailout.dev

Source for [mailout.dev](https://mailout.dev): the Hugo static site for the mailout project.

> **Coming soon.** The site currently shows a placeholder landing page. The full site will go live with the first release.

Built with Hugo `0.157.0+extended`. Deployed to GitHub Pages on every push to `coming-soon`.

---

## Local development

### Prerequisites

- [Hugo](https://gohugo.io/installation/) `0.157.0+extended`

### Run

```bash
hugo server
```

Open http://localhost:1313. The page reloads as you edit files.

### Build

```bash
hugo --minify
```

Output is written to `public/`.

---

## Project structure

```
.
├── .github/workflows/hugo-pages.yml   # build + deploy to GitHub Pages
├── hugo.toml                          # site config
├── layouts/index.html                 # landing page
└── static/
    ├── css/site.css
    └── images/logo.png
```

---

## Deployment

Pushing to `coming-soon` runs the **Deploy Hugo site to Pages** workflow, which builds the site with `hugo --minify` and publishes `public/` to GitHub Pages at [mailout.dev](https://mailout.dev).
