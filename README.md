# manjula049-r.github.io

Personal project hub for **Manjula Radhakrishnan** ([@manjula049-r](https://github.com/manjula049-r)).

**Live:** https://manjula049-r.github.io/

A single landing page that automatically lists every public repository on the account. Each project card offers:

- **Use this template** — copies the repo into the visitor's own account with a fresh history (for repos marked as templates).
- **View code** — opens the repository on GitHub.
- **Live demo** — links to the deployed app when the repo has a homepage set.

Any new repository pushed to GitHub appears on the hub automatically — no edits to this repo are needed. Just add a description, mark it as a template (Settings → Template repository), and set its homepage/Website if it has a live deployment.

## Projects

| Project | Live | Source |
| --- | --- | --- |
| Vouch — shareable resume page with a recruiter question box | https://vouch-lwct4l-preview.freebuff.site/ | https://github.com/manjula049-r/vouch |
| AI Weather Assistant | https://ai-weather-assistant-s1qp.onrender.com | https://github.com/manjula049-r/ai-weather-assistant |

## Create your own sub-project

1. Open the hub and pick a project.
2. Click **Use this template → Create a new repository** (or **Fork**).
3. Follow that repo's README to run it locally, add your own keys, and deploy.

## Attach a custom domain later

The hub is served on GitHub Pages, so a custom domain is a small, reversible change:

1. Buy a domain at any registrar (for example `manjula.dev` or `manjula049.com` if still available).
2. In this repo, create a file named `CNAME` containing only the domain, e.g. `manjula.dev` (or set it in **Settings → Pages → Custom domain**).
3. At your DNS provider add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records for `@` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` record for `www` → `manjula049-r.github.io`
4. In **Settings → Pages**, enable **Enforce HTTPS** once the certificate is issued.

Individual project repos can also get their own Pages site, which then appears at `https://<domain>/<repo>/` (or at a subdomain such as `vouch.<domain>` if you add a `CNAME` in that project repo too).

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```sh
npx serve .
```
