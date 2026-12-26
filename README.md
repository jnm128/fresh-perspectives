# Fresh Perspectives

The website for Fresh Perspectives, a UX book club for the curious and opinionated.

It's plain HTML and CSS, with no build step. Everything the public sees is in `docs/`. The folder has that name because GitHub Pages can only publish from the top level or from `docs/`.

## See it on your computer

```
python3 -m http.server 8000 --directory docs
```

Then open http://localhost:8000.

## Before going live

- [ ] Everyone drawn in the illustrations has said yes
- [ ] The newsletter form is connected (see below)
- [ ] The next session is on the Luma calendar
- [ ] The privacy policy, code of conduct and guidelines have been reviewed

## Turn on newsletter sign-ups

`docs/index.html` and `docs/newsletter.html` each have this line near the bottom:

```
var NEWSLETTER_FORM_URL = "";
```

Paste the form's address between the quotes in both files. Until then the form tells people their email wasn't saved.

## Publish with GitHub Pages

On GitHub's free plan, Pages needs the repository to be public. On a paid plan it can stay private.

1. In the repository, open **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/docs`. Save.
3. After that, every push to `main` updates the site.

## Connect a custom domain

1. In **Settings > Pages > Custom domain**, enter the domain and save. GitHub adds a `docs/CNAME` file, so run `git pull` afterwards.
2. Where you bought the domain, add these DNS records:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | jnm128.github.io |

3. When GitHub's check passes, turn on **Enforce HTTPS**. DNS changes can take up to a day.
