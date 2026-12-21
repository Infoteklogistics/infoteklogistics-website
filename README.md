# Infoteklogistics website

The public website for Infoteklogistics LLC, live at [infoteklogistics.com](https://infoteklogistics.com). It serves three audiences: companies that need IT field work done, companies that need a technician, and technicians and training programs that want paid field work.

It is a static site: plain HTML, one stylesheet and one script. There is no build step, no framework and no package to install.

## Contents

- [Quick start](#quick-start)
- [How the site is built](#how-the-site-is-built)
- [Pages](#pages)
- [Forms](#forms)
- [Deployment](#deployment)
- [Making changes](#making-changes)
- [Release checklist](#release-checklist)
- [Security](#security)
- [Ownership](#ownership)

## Quick start

You need Git and any static file server. Python ships with one.

```bash
git clone https://github.com/Infoteklogistics/infoteklogistics-website.git
cd infoteklogistics-website
python -m http.server 8080
```

Open <http://localhost:8080>. A yellow "Preview copy" ribbon shows at the top and forms validate but do not send. That is expected anywhere other than the live site (see [Forms](#forms)).

## How the site is built

| Layer | What it is |
|---|---|
| Markup | 16 hand-written HTML pages in the repository root |
| Styles | `site.css`, built on the Infotek design tokens (colors, type, spacing) declared at the top of the file |
| Behavior | `site.js`: mobile menu, sticky call bar, form modes, validation and sending |
| Fonts | Plus Jakarta Sans and JetBrains Mono, loaded from Google Fonts |
| Icons and logo | Inline SVG; the "Bridge" mark is defined once per page as an SVG symbol |
| Hosting | Netlify, configured in `netlify.toml` |

```
.
├── index.html              Home
├── *.html                  One file per page (see Pages)
├── 404.html                Not-found page served by Netlify
├── site.css                All styles
├── site.js                 All behavior
├── downloads/              Sample reports offered on the Resources page
├── netlify.toml            Publish folder, redirect and security headers
├── robots.txt
└── sitemap.xml
```

There is no templating. The header, navigation and footer are repeated in every HTML file, so a change to any of them must be made in every page.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home |
| `services.html` | Field services overview and quote request |
| `it-support.html`, `network.html`, `cabling.html`, `pos-retail.html`, `data-center.html` | One page per service line |
| `hire.html` | Hire a technician |
| `partners.html` | Training partners |
| `technicians.html` | Technician sign-up |
| `work.html` | Case studies |
| `resources.html` | Sample reports (files in `downloads/`) |
| `about.html`, `contact.html`, `privacy.html` | Company pages |
| `404.html` | Not found |

Public addresses have no `.html` ending (for example `/services`). Netlify serves the matching file. Canonical tags and `sitemap.xml` use the short form.

## Forms

Two forms collect enquiries:

| Form name | Where | Used for |
|---|---|---|
| `contact-request` | Contact, Services, Hire, Partners and each service page | Quote, staffing and partner requests. One form with three modes, chosen by `data-default` on the form or `?type=` in the address |
| `technician-signup` | Technicians | Technician applications |

How a submission works:

1. `site.js` validates the fields in the browser and shows errors next to each field.
2. A hidden honeypot field (`company_website`) catches automated spam. Filled submissions are dropped without an error.
3. On the live site the form posts to Netlify Forms. Success is judged by Netlify's response.
4. If `SHEET_URL` is set in `site.js`, a second copy is sent to a Google Sheet. That copy is best-effort and never blocks the visitor.

**Preview mode.** Forms only send from `infoteklogistics.com`, `www.infoteklogistics.com` and `*.netlify.app`. Everywhere else the page shows the preview ribbon and nothing is sent. This keeps local testing from creating fake leads.

Submissions arrive in the Netlify dashboard under Forms. If you rename a form or a field, update the notification settings there too.

## Deployment

Netlify deploys the repository root (`publish = "."`). There is no build command.

| Event | Result |
|---|---|
| Merge to `main` | Production deploy to infoteklogistics.com |
| Open a pull request | Deploy preview at a `*.netlify.app` address, when deploy previews are enabled in Netlify |

`netlify.toml` also sets:

- A permanent redirect from `www.infoteklogistics.com` to `infoteklogistics.com`.
- Security headers on every response: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` and `Permissions-Policy`.

**Keep this repository public.** Netlify's free plan does not deploy from a private repository that an organization owns. Making this repository private stops every deploy until it is public again or the Netlify team moves to a paid plan. This happened on 2026-12-21: the build was skipped with "organization-owned private repository detected". After changing visibility, push a commit so Netlify picks up the new setting.

To roll back, open the Netlify dashboard, choose Deploys, pick the last good deploy and publish it. Then revert the change in Git so the repository and the live site match.

## Making changes

`main` is the live site. Do not commit to it directly.

1. Create a branch: `git checkout -b fix/short-description`.
2. Make the change and check it locally in a desktop and a phone-width window.
3. Commit with a clear message, for example `fix(contact): correct phone link`.
4. Push and open a pull request. Review the deploy preview.
5. Merge after review. Netlify publishes within a minute or two.

See [CONTRIBUTING.md](CONTRIBUTING.md) for naming rules and the review standard.

## Release checklist

Run this before merging anything that changes content or structure.

- [ ] Header, navigation and footer match on every page.
- [ ] New or renamed pages have a unique `<title>`, a meta description and a canonical link.
- [ ] `sitemap.xml` lists the page and its `lastmod` date is current.
- [ ] The phone number is correct everywhere it appears.
- [ ] Forms validate, and a test submission from the deploy preview reaches Netlify.
- [ ] Pages work with the keyboard alone, and images and icons have text alternatives or are hidden from screen readers.
- [ ] Colors and type come from the tokens in `site.css`, not one-off values.
- [ ] No internal documents, pricing, credentials or personal data were added.

## Security

This repository is public. Treat everything in it as published.

Safeguards switched on (2026-12-21):

- **Branch protection on `main`:** changes need a pull request; force-pushes and branch deletion are blocked.
- **GitHub secret scanning and push protection:** a push that contains a recognised credential is blocked.


- Never commit passwords, API keys, tokens or customer data.
- The Google Sheet address in `site.js` is visible to anyone, as all browser code is. The script behind it must accept only the expected fields and must never return data.
- To report a security problem, use the [contact page](https://infoteklogistics.com/contact) or call (212) 404-7164 instead of opening a public issue.

## Ownership

Maintained by Infoteklogistics LLC. Questions: [infoteklogistics.com/contact](https://infoteklogistics.com/contact) or (212) 404-7164.

© Infoteklogistics LLC. All rights reserved. The code, text, logo and sample reports may not be reused without written permission.
