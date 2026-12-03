# Guide for site owners

This guide takes you from nothing to a live news site, and helps when something goes wrong.
You only need a GitHub account and a browser.

## 1. Make your copy

1. Open https://github.com/Farrooss/tomopress-template.
2. Click **Use this template** → **Create a new repository**.
3. Pick a name, for example `united-news`. Your site's address will be
   `https://<your-username>.github.io/united-news/`.
4. Choose **Public**. Actions and Pages are free on public repositories.
5. Click **Create repository**.

Use the template button, not **Fork**. GitHub doesn't run scheduled updates in forks.

After about a minute an issue called **Set up your site** appears under the **Issues** tab.
It has the same steps as below, with links that go straight to the right pages.
If it doesn't appear, open **Actions → First run → Run workflow**.

## 2. Turn on GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.

There is nothing to save. GitHub doesn't let a workflow do this step for you.

## 3. Optional: add a Claude key

With a key, Claude rewrites vague headlines ("You won't believe what happened…") into
specific ones, and makes topic pages for your subject. It costs about $1 a month with
Claude Haiku. Without a key the site works fine: original headlines, a Top page and a
Latest page.

1. Make a key at https://console.anthropic.com/ (Settings → API keys).
2. In your repository open **Settings → Secrets and variables → Actions**.
3. Click **New repository secret**. Name: `ANTHROPIC_API_KEY`. Secret: paste the key.
4. Click **Add secret**.

Add the key before step 4 if you want topic pages straight away.

## 4. Run "Set up my site"

1. Open **Actions → Set up my site**. (If Actions asks, click **I understand… enable them**.)
2. Click **Run workflow**. A form opens:
   - **Site name**: shown at the top of the page.
   - **Subject**: one sentence, for example "Manchester United: matches, transfers and the club".
   - **Language**: `en`, `de`, `fr`, `es`, `pt-BR` and so on.
   - **Sources**: website or feed addresses, separated by commas. A plain website address is
     fine: the setup finds its feed. 5 to 30 sources work well.
   - **Pace**: `fast` for subjects with news every hour, `normal` for most, `slow` for quiet
     subjects with a few stories a week.
   - **Tagline** and **accent colour**: optional.
   - **Rewrite**: leave it on; it only does something once a Claude key is set.
   - **Suggest**: with a Claude key, Claude can propose this many extra sources. Each one is
     checked before it's added.
   - **Force**: leave it off the first time.
3. Click the green **Run workflow** button.

It takes 2–5 minutes. Then a report appears on the **Set up your site** issue. It shows which
sources worked (✅), which didn't (❌) and why, the topics and the first headlines. The first
update starts by itself. A few minutes later your site is live.

To start over with different answers, run **Set up my site** again and tick **Force**.
Your site settings are replaced. Sources you already have are kept.

## Changing your site

Everything you choose lives in the `config/` folder. To change a file:

1. Open `config/` in your repository and click the file.
2. Click the pencil icon (**Edit this file**).
3. Make the change. Keep the spaces at the start of lines as they are: YAML uses them.
4. Click **Commit changes**.

The site updates within a few minutes. If the file has a mistake, the next update fails and
its log says which line is wrong. Every setting is explained in [CONFIG.md](CONFIG.md).

### Sources

The easy way: open **Issues → New issue → Add a source**. Paste the address, pick how much it
should count and submit. A workflow checks the address, adds it and closes the issue.
Only you and your collaborators can add sources this way.

By hand: add an entry to `config/sources.yml`:

```yaml
- name: The Example Times
  feed: https://www.example.com/feed
  weight: 2
```

To pause a source, add `enabled: false` under it. To remove one, delete its lines.

Some sites have no feed. The setup then tries a Google News search for that site. Reddit
blocks honest automated readers, so subreddits are read through Google News as well.
If a site has no feed at all, you can run your own [RSS-Bridge](https://github.com/RSS-Bridge/rss-bridge)
or [RSSHub](https://docs.rsshub.app/) and add the feed it gives you.

### Topics

Topics are extra pages, such as "Transfers" or "Injuries". Each is a list of words in
`config/topics.yml`. A headline with one of the words gets that topic:

```yaml
- slug: transfers
  label: Transfers
  words: [transfer, signs?, signing, loan, 'deal for']
```

`slug` is the page address (`/transfers/`). `label` is the name on the page. Words are matched
whole and without caring about capitals. See [CONFIG.md](CONFIG.md) for patterns.

No `topics.yml` means no topic pages. That's fine: the site shows Top and Latest.

### Look and words

`config/site.yml` holds the name, tagline, accent colours, language and update speed. Any word
on the page can be changed or translated under `labels:`; the list is in [CONFIG.md](CONFIG.md).

## Using your own domain

1. At your domain registrar, add a `CNAME` record for, say, `news.example.com` pointing to
   `<your-username>.github.io`.
2. In **Settings → Pages → Custom domain**, type `news.example.com` and click **Save**.
   Tick **Enforce HTTPS** once it's available (can take an hour).
3. In `config/site.yml` set `base_url: https://news.example.com/`, so links and the RSS feed use
   your domain.

## Getting engine updates

Your copy doesn't change when the template changes. To update it, open
**Actions → Update engine → Run workflow**. It opens a pull request that replaces the engine
(`tomopress/`, `templates/`, `static/` and a few files). Your `config/` and `data/` stay as they
are. Check that the tests pass, then click **Merge pull request**.

- If the workflow says it couldn't open a pull request, follow the link it prints, or allow it
  once in **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**.
- Workflow files (`.github/workflows/`) can't be changed by a workflow. If the release notes say
  a workflow changed, copy that file from the template by hand. The pull request lists them.
- This only works once the template is public (from v0.1).

## Troubleshooting

**The update fails with "GitHub Pages is not turned on".**
Do step 2 above, then open **Actions → update → Run workflow**.

**The site hasn't updated for days.**
GitHub pauses scheduled workflows in a public repository after 60 days without activity.
Normally the site's own data updates count as activity, but if updates failed for a long time,
GitHub may have paused them. Open **Actions → update**. If you see a banner about disabled
workflows, click **Enable workflow**, then **Run workflow**.

**A source shows ❌ or disappeared.**
The site may have moved its feed, or blocks automated readers. Try the address of its news page
or look for an "RSS" link on the site, and add it again. A source that stays broken doesn't
break the site; it is just skipped.

**The site is empty or says "Warming up".**
The first stories appear after the first update. If it stays empty:
- Check `config/sources.yml` has sources and they aren't all `enabled: false`.
- Open **Actions → update** and look at the latest run. Red means it failed; the log says why.
- Slow subjects can take a day to fill up. Try `pace: slow` in `config/site.yml` so stories
  stay on the page longer.

**Headlines aren't being rewritten.**
Check the `ANTHROPIC_API_KEY` secret is set and `rewrite: true` is in `config/site.yml`. Only
vague headlines are rewritten; most stay as the publisher wrote them.

**"Set up my site" says the site is already set up.**
Run it again with **Force** ticked, or edit `config/site.yml` directly.

**An update failed after I edited a file.**
The log of the failed run names the file and line. Usually it's a missing space or quote.
Open the file, fix it and commit again. You can also undo your change in the file's **History**.

**The "Set up your site" issue never appeared.**
Make sure **Issues** are on (**Settings → General → Features → Issues**), then run
**Actions → First run → Run workflow**. Or skip it and go straight to **Set up my site**.
