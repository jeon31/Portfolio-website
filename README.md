# Portfolio Website

This repository contains a static portfolio site built with HTML, CSS, and JavaScript.

## Local preview

Run the site locally:

```bash
python3 -m http.server 4173
```

Then open:

- http://127.0.0.1:4173

## Public preview link (GitHub Pages)

A GitHub Actions workflow is included in `.github/workflows/deploy-pages.yml`.
Once this repository is pushed to GitHub and Pages is enabled, your live preview link will be:

- `https://<your-github-username>.github.io/Portfolio-website/`

If the link is not working yet, check **Actions** for the "Deploy static site to GitHub Pages" workflow and ensure your default branch is either `main` or `master`.

If your repository name changes, replace `Portfolio-website` with the new name.
