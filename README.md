# tomopress

Your own news front page about **any subject**, ranked by itself.

You pick a subject and a list of sources: websites or RSS feeds. tomopress reads them every few
hours, groups articles about the same event, and ranks stories by how many outlets cover them.
The result is a calm, fast website on GitHub Pages. It shows headlines and links, no images.
It's the engine behind [tomotiki](https://farrooss.github.io/tomotiki/).

You don't need a terminal. Everything happens in your browser on GitHub.

## Start in 5 minutes

1. Click **Use this template** → **Create a new repository** at the top of
   [this page](https://github.com/Farrooss/tomopress-template). Make it **public** (free Actions
   and Pages). Don't fork: forks don't run scheduled updates.
2. Wait a minute. An issue called **Set up your site** appears in your new repository with
   three steps. Follow them:
   - **Settings → Pages → Source: GitHub Actions.**
   - Optional: **Settings → Secrets and variables → Actions → New repository secret**, name
     `ANTHROPIC_API_KEY`, for clearer headlines and topic pages.
   - **Actions → Set up my site → Run workflow.** Type a name, a one-sentence subject and your
     sources, separated by commas.
3. A few minutes later the setup posts a report on the issue: which sources work, the first
   headlines and your site's address (`https://<you>.github.io/<repo>/`).

That's it. The site updates itself from then on.

Step-by-step help, a custom domain and troubleshooting: [docs/GUIDE.md](docs/GUIDE.md).
Every setting: [docs/CONFIG.md](docs/CONFIG.md).

## Changing things later

Everything you choose lives in the `config/` folder:

- `config/site.yml`: name, tagline, language, colours, how often it updates.
- `config/sources.yml`: the feeds.
- `config/topics.yml`: topic pages (optional).

Open a file on GitHub, click the pencil icon, change it and click **Commit changes**.
To add a source without editing YAML, open an issue with the **Add a source** form.

## What it costs

- **Free** on a public repository: GitHub Actions and Pages cost nothing there.
  (Private repositories get a monthly allowance of Actions minutes; an hourly site uses
  a good part of it.)
- **Claude is optional.** With an Anthropic API key, vague or clickbait headlines are rewritten
  to say what happened, and topic pages are made for you. With Claude Haiku this costs about
  **$1 a month**. Without a key the site shows the original headlines with Top and Latest pages.

## Content and publishers

tomopress shows **headlines and links only**, plus a short summary where the feed gives one.
Every headline links to the publisher. It never copies articles or images, and it never scrapes
pages: it only reads feeds that sites publish for this purpose. Please respect each site's
terms. Put an email or page in `contact:` in `config/site.yml`, so publishers can ask you to
remove their headlines.

## Credit

Sites show a small "Runs on tomopress" link in the footer. You can turn it off with
`credit: false` in `config/site.yml`. We'd be glad if you kept it.

## Updates to the engine

Your copy doesn't change when this template changes. To get a newer version, run
**Actions → Update engine**. It opens a pull request that replaces the engine and leaves your
`config/` and `data/` alone. (This works once this template is public, from v0.1.)

## Licence

tomopress is free software under the [GPL-3.0](LICENSE). In plain words: you can use it, change
it and run your site with it, for free and for any purpose. Your copy of the repository is also
under GPL-3.0. If you share a changed version of the engine with others, you must share your
changes under the same licence. Your own settings and your site's content are yours.

## For developers

```sh
uv sync
uv run tomopress init            # asks the questions in the terminal
uv run tomopress run             # collect, group, rank, rewrite, build into site/
uv run pytest -q
```

`uv run tomopress --help` lists every command. `uv run tomopress init --example tech` copies
the tech example (tomotiki's settings) into `config/`.
