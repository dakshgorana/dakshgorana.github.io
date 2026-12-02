# dakshgorana.github.io

Personal site and blog, hosted free on GitHub Pages. GitHub builds it with
Jekyll on every push, so there is nothing to install or run.

## Edit your details

Everything personal is in [`_data/profile.yml`](_data/profile.yml): headline,
intro, stats, about, how you work, capabilities, skills, case studies,
experience, recognition, credentials and contact. Edit it on GitHub and the site
updates in about a minute. Any section left empty is hidden, so the page never
shows filler. Put a square photo at `assets/img/profile.jpg` and set `photo:` to
show it in the hero.

## How posts get here

When you comment `/approve` on a draft in `linkedin-autopost`, that workflow posts
to LinkedIn and then commits the same post here:

- `_posts/<date>-<slug>.md`: the long-form article (TL;DR, key takeaway, What it is,
  How it works, How I tested it, What works and what to watch, Where it fits in
  production, Takeaways), with its sources
- `assets/posts/<date>-<slug>/` with the images

You can also write a post by hand: add a Markdown file to `_posts/` named
`YYYY-MM-DD-title.md` with a `title:` in its front matter.

To fix a typo in a published post, edit its file in `_posts/`.

## One-time setup

1. Create a **public** repository named exactly `dakshgorana.github.io` and push
   these files to `main`. (Pages is free only on public repositories.)
2. Settings > Pages > Build and deployment: Source **Deploy from a branch**,
   branch **main**, folder **/ (root)**.
3. Create a fine-grained token so the autopost workflow can add posts:
   GitHub > Settings > Developer settings > Fine-grained tokens > Generate new token.
   - Repository access: **Only select repositories** > `dakshgorana.github.io`
   - Permissions: **Contents: Read and write** (nothing else)
   - Expiration: up to one year; set a reminder to renew it.
4. In the `linkedin-autopost` repository: Settings > Secrets and variables >
   Actions > New repository secret, name `SITE_TOKEN`, value the token.

If `SITE_TOKEN` is missing or expired, LinkedIn posting still works; only the
blog copy is skipped.

## Preview on your computer (optional)

```bash
bundle install
bundle exec jekyll serve
```
