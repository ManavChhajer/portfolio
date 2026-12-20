# Manav Chhajer — Portfolio

A simple dark-theme portfolio website.

## Files
- `index.html` — the portfolio page
- `resume.pdf` — resume linked from the page
- `resume.html` — editable source of the resume

## Run locally
Open `index.html` in any browser.

## Deploy on Vercel with a password
1. Push this folder to GitHub.
2. On vercel.com choose Add New → Project, import the repo, leave the framework as "Other", and click Deploy.
3. In Project Settings → Environment Variables add `SITE_PASSWORD` with the password you want, for Production, then redeploy.
4. Visitors get a login prompt. Any username works; the password is `SITE_PASSWORD`.

`middleware.js` does the password check. The password is never stored in the code.

## Host free on GitHub Pages (no password)
1. Push these files to a GitHub repository.
2. Go to Settings → Pages.
3. Under Source, choose the `main` branch and the root folder, then save.
4. Your site will be live at `https://<username>.github.io/<repo>/`.
