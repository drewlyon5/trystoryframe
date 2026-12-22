# Storyframe!

Marketing site for trystoryframe.com. Plain static files: no build step.

- `index.html`: the site
- `content/copy.json`: all site copy (edit it in Pages CMS)
- `.pages.yml`: the Pages CMS form for `content/copy.json`
- `fonts/`, `img/`: fonts and sticker artwork

## Editing copy

Sign in at https://app.pagescms.org with GitHub, open this repository, then **Site copy**.
Save, and Cloudflare Pages redeploys the site in about a minute.

Formatting in copy fields: `==highlight==`, `**bold**`, `*italics*`.

## Hosting (Cloudflare Pages)

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `/`
- Custom domain: trystoryframe.com
