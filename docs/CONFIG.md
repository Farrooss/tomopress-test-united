# Configuration reference

Everything a site owner chooses lives in three files in `config/`. This page lists every field
and its default. Fields you leave out use the default.

- [`site.yml`](#siteyml): the site itself (required).
- [`sources.yml`](#sourcesyml): where the news comes from.
- [`topics.yml`](#topicsyml): topic pages (optional).

The files are YAML. A few rules keep them valid:

- Indentation is made of spaces, never tabs. Keep it as it is.
- Lists start with `- `.
- Put text in quotes when it contains `: `, `#`, or starts with a symbol like `[`, `{`, `*`, `&`,
  `!`, `?`, `@` or a quote. `'single quotes'` are safest for patterns.
- Colours need quotes: `"#ff6a3d"` (otherwise `#` starts a comment).

If a file has a mistake, the next update fails and says which file, entry and field is wrong.
`uv run tomopress check` prints the same check locally.

## site.yml

| Field | Default | What it does |
|---|---|---|
| `name` | *required* | The site name, shown at the top of every page, in titles and in the RSS feed. |
| `subject` | *required* | One sentence: what the site covers. Claude uses it to rewrite headlines and make topics. |
| `tagline` | empty | One or two short lines under the name. For two lines, see the example in the `site.yml` the setup wrote. |
| `description` | tagline, else subject | Text for search engines and link previews. |
| `language` | `en` | Language of the site and its sources, as a code: `en`, `de`, `fr`, `pt-BR`, `ja` … Sets the page language, the matching model and Google News searches. |
| `pace` | `normal` | How fast news moves. See [Pace](#pace). |
| `update_every_hours` | from pace | Hours between updates. The update workflow checks every hour and skips until this has passed. |
| `rewrite` | `true` | Rewrite vague or clickbait headlines with Claude. Only works with the `ANTHROPIC_API_KEY` secret. |
| `model` | `claude-haiku-5-5` | Claude model for rewriting and the setup helpers. The repository variable `TOMOPRESS_MODEL` overrides it. |
| `entities` | `people, organisations, places and numbers` | What a good headline names. For football: `players, clubs, managers and scores`. |
| `contact` | empty | Email or web address shown in the footer, so publishers can reach you (for example to ask you to remove their headlines). |
| `credit` | `true` | Show the small "Runs on tomopress" link in the footer. `false` hides it. |
| `base_url` | your GitHub Pages address | The site's public address. Set it when you use a custom domain: `https://news.example.com/`. The repository variable `TOMOPRESS_BASE_URL` overrides it. |
| `accent` | orange and amber | Colours, see [Accent](#accent). |
| `labels` | English words | Change or translate any word on the page, see [Labels](#labels). |
| `embedding_model` | `auto` | The model that decides which articles are about the same event. `auto` uses `BAAI/bge-small-en-v1.5` for English and `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` for every other language. |
| `threshold` | `auto` | How similar two articles must be to count as the same story, 0 to 1. Higher splits more, lower merges more. `auto` starts from the model's value (0.74 English) and raises it for narrow subjects: on a one-club or one-language site every article shares the subject's name, so everything looks alike (a Manchester United site ends up near 0.78). If unrelated stories are lumped together, set a number and raise it in small steps (0.02). |
| `require` | empty | A pattern every **news** article must match to be kept, e.g. `'man(chester)? u(td|nited)'`. Blogs are not filtered. |
| `exclude` | empty | A pattern that drops any article, e.g. `'free bets|how to watch'`. |

### Pace

| Pace | For | Articles kept | Update every |
|---|---|---|---|
| `fast` | busy subjects with many outlets: tech, politics, world news | 48 hours | 2 hours |
| `normal` | most subjects, including a single football club: a few stories a day | 4 days | 3 hours |
| `slow` | quiet subjects: a few stories a week (a programming language, a hobby) | 10 days | 6 hours |

The pace also sets how fast a story cools down once outlets stop writing about it, and how much
a source's `weight` counts (more on slow sites, where few stories have a second outlet). On
`slow` the lead story's "last 2 hours" chart is hidden. Blog posts are kept for 60 days at any pace.

### Accent

```yaml
accent:
  hot: "#ff6a3d"         # the biggest stories (dark theme)
  warm: "#ffb347"        # rising stories (dark theme)
  hot_light: "#d4451a"   # the same, a little darker for the light theme
  warm_light: "#b86e05"
```

Each colour is `#` plus six hex digits. Leave any out to keep its default. The setup workflow
makes all four from the one colour you give it.

### Labels

Every word on the page has a key. To change one, add it under `labels:`:

```yaml
labels:
  top: Top stories
  latest: Neueste
  just_in: Gerade eingetroffen
```

Words in `{curly brackets}` are filled in by the site; keep them. An unknown key is an error,
so typos are caught.

| Key | Default |
|---|---|
| `live` | LIVE |
| `listening` | Listening to the feeds… |
| `skip` | Skip to stories |
| `top` | Top |
| `latest` | Latest |
| `rss` | RSS |
| `sources` | sources |
| `source` | source |
| `articles_today` | articles today |
| `updated_utc` | updated UTC |
| `since_refresh` | since refresh |
| `biggest` | Biggest story right now |
| `also_big` | Also big |
| `biggest_in` | Biggest in {topic} right now |
| `more_in` | More {topic} |
| `just_in` | Just in |
| `heating` | Heating up today |
| `outlet` | outlet |
| `outlets` | outlets |
| `covering` | covering |
| `first_to_report` | first to report |
| `first_reported_by` | first reported by {source} |
| `rewritten` | rewritten |
| `rewritten_short` | rw |
| `rewritten_title` | Headline rewritten to be specific; original below |
| `original_headline` | Original headline: |
| `warming_title` | Warming up |
| `warming_body` | First stories arrive with the next update. The site is reading the feeds and working out what everyone is covering. |
| `footer_ranked` | Ranked automatically from {count} {sources} · every headline links to its publisher |
| `built` | Built |
| `now` | now |
| `just_now` | just now |
| `ago` | {age} ago |
| `min` | min |
| `theme_auto` | Auto |
| `theme_light` | Light |
| `theme_dark` | Dark |
| `contact` | Contact |
| `credit` | Runs on tomopress |
| `blogs` | From the bloggers |
| `age_m` | {n}m |
| `age_h` | {n}h |
| `age_d` | {n}d |
| `home_aria` | {name}, home |
| `nav_aria` | Sections |
| `ticker_aria` | Newest headlines |
| `top_aria` | Top stories |
| `rail_aria` | Just in, topics and blogs |
| `theme_aria` | Colour theme: {mode}. Click to change. |
| `theme_auto_long` | automatic (follows your system) |
| `pulse_aria` | Articles per 15 minutes over the last 2 hours: {counts} |
| `outlet_story` | {outlet}’s story |
| `more_outlets` | Show {n} more outlets |
| `reported_by` | Reported by |
| `read_story` | Read the story |

## sources.yml

A list. Each entry is one feed:

```yaml
- name: The Example Times
  feed: https://www.example.com/feed
  weight: 2

- name: Reuters
  google_news:
    site: reuters.com/sports
  weight: 3

- name: A Fan Blog
  feed: https://fanblog.example.org/rss
  kind: blog
  weight: 0.5
```

| Field | Default | What it does |
|---|---|---|
| `name` | *required* | Shown on the page next to its headlines. |
| `feed` | — | The RSS or Atom address. Give `feed` or `google_news`. |
| `google_news` | — | Read the outlet through a Google News search instead, for sites without a feed. See below. |
| `id` | made from the name | A short unique code. Set it when two sources have the same name. |
| `weight` | `1` | How much the outlet counts in the ranking, from 0.1 to 5. Usual: `0.5` small blog, `1` normal, `2` big outlet, `3` wire service or the biggest outlets. |
| `kind` | `news` | `news` makes the main stories. `blog` goes to the "From the bloggers" box. |
| `topics` | none | Topic slugs for every article from this source, used when no topic word matches. Only applies to specialist sources with one or two topics. |
| `enabled` | `true` | `false` pauses the source without deleting it. |
| `site` | empty | The website the feed belongs to. Just a note; the setup fills it in. |
| `require` | empty | Keep only articles from this source that match the pattern. Use it for general feeds: ESPN's football feed with `require: 'man(chester)? u(td|nited)'` keeps only United stories. |
| `exclude` | empty | Drop articles from this source that match the pattern. |

### google_news

| Field | Default | What it does |
|---|---|---|
| `site` | empty | Limit the search to this site or section: `reuters.com/technology`. |
| `keywords` | empty | Extra search words, for example `'intitle:"Manchester United"'`. |
| `lang` | the site's language | Search language. |
| `country` | `US` for English, else from the language | Search country, for example `GB`. |
| `days` | the pace's window | Only articles from the last this many days (2 for fast, 4 normal, 10 slow). |

Links from Google News searches point at news.google.com, which forwards readers to the outlet.

### Finding feeds

`uv run tomopress resolve <address>` (or the **Add a source** issue form) looks for a feed in
this order: the address itself, a feed link in the page, common feed paths (`/feed`, `/rss` …),
known platforms (WordPress, Substack, Ghost, Medium, YouTube), and finally a Google News search
for the site. It never scrapes pages. Reddit blocks honest automated readers, so subreddits are
read through Google News.

Section and tag pages (`theregister.com/Tag/rust/`) often have no feed of their own. Then the
only feed found is the whole site's, which would flood your site with unrelated stories, so
`add-source` stops and suggests a Google News search for that section instead:

```
uv run tomopress add-source https://www.theregister.com/Tag/rust/ --keywords 'intitle:"rust"'
```

Add `--whole-site` if you really want the whole feed (then consider `--require`).

Other source commands:

| Command | What it does |
|---|---|
| `tomopress add-source URL [--name N] [--weight W] [--blog]` | Find the feed and add it. |
| `tomopress add-source [URL] --keywords Q [--days N] --name N` | Add a Google News search (of the URL's site or section, or of the whole web). |
| `tomopress add-source URL --require RE --exclude RE` | Add with filters. |
| `tomopress remove-source ID_OR_NAME` | Remove a source; other lines and comments stay. |
| `tomopress check-sources` | Fetch every feed and list ok / silent / failed. `-q` shows only problems. |
| `tomopress suggest-sources [--n 25] [--add]` | Ask Claude for outlets on your subject and verify them (needs a key). |

## topics.yml

Optional. Without it the site has Top and Latest only. Each entry makes a page:

```yaml
- slug: transfers
  label: Transfers
  words: [transfer, 'signs?', signing, loan]
- slug: europe
  label: Europe
  words: [champions league, europa league]
  case_words: [UCL, UEL]
```

| Field | Default | What it does |
|---|---|---|
| `slug` | *required* | The page address: `transfers` → `/transfers/`. Letters, digits and `-`. |
| `label` | made from the slug | The name shown on the page. |
| `words` | none | Words or patterns, matched without caring about capitals. |
| `case_words` | none | Words matched with exact capitals, for short acronyms like `AI` or `EU`. |

How matching works:

- A word in a headline gives 2 points, a word in the summary 1 point. An article gets the topic
  at 2 points: one headline hit, or two summary hits.
- Words must stand alone: `loan` doesn't match `loaned`. For languages written without spaces
  (Chinese, Japanese, Korean, Thai …) words match anywhere instead.
- Words are regular expressions. Handy forms: `signs?` matches sign and signs; `transfer\w*`
  matches transfer, transfers, transferred; `gpt-?\d` matches gpt4 and gpt-5.
- **Quote patterns** that contain `? : , # [ ] { }` with single quotes: `'signs?'`,
  `'deal: done'`. Without quotes YAML may read them wrongly or fail.
- A story's topics are the ones found in at least 30% of its articles, at most three.

With a Claude key, `uv run tomopress topics generate --write` (or the setup workflow) makes this
file from your recent headlines and drops topics that match almost nothing or almost everything.
