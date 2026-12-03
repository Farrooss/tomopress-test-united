# tomopress-template — plan

**Goal:** a public GitHub template that lets anyone run a tomotiki-style news site for *their* niche.
They choose a subject (e.g. "Manchester United", "Rust programming", "birdwatching in the UK")
and give a list of sources (website URLs and/or RSS feeds). Everything else is automatic:
collect → group same-event articles → rank → (optional) Claude headline rewrite → static site on
GitHub Pages, rebuilt by an Actions cron. Free on a public repo; Claude costs ~$1/month with Haiku.

Status: **building** (2026-12-04). See the progress log at the end.

---

## 1. Starting point: what tomotiki gives us

An audit of `~/Work/tomotiki` (2026-12-04) found **about 80% of the Python is already subject-agnostic**
(collect / cluster / rank / store / models / rewrite machinery). Tech is hard-coded in a few places:

| Where | Tech/tomotiki-specific | Becomes |
|---|---|---|
| `topics.py` `RULES` (17 tech topics, regexes) + a *second, mismatched* `TOPICS` dict in `build.py` | topic list | one `topics.yml` |
| `templates/*.html`, `build.py` strings | name, tagline, "LIVE", "Also big", "Just in", footer, `lang="en"` | `site.yml` (+ `labels:` for other languages) |
| logo spans in `base.html`, `static/favicon.svg`, CSS chip classes `c-ai`, `c-chips`… | branding | generated wordmark + favicon from name/accent; chips `c-1…c-8` |
| `rewrite.py` prompt | "a tech-news front page", entity wording, English only | templated with subject, language, entity types |
| `cluster.py` | `bge-small-en-v1.5` (English only), threshold 0.74 tuned on tech | model + threshold in config, multilingual option |
| windows/half-lives (48h, 12h, 6h stale) | tuned for fast tech news | `pace: fast | normal | slow` presets |
| `collect.py` | English boilerplate/sponsored filters, RSS only | per-language filters; website→feed resolver |
| `TOMOTIKI_*` env vars, base URL, User-Agent, cache keys | repo-specific | `TOMOPRESS_*`, derived from `GITHUB_REPOSITORY` |
| tests | assert "Tech news with a pulse", `ai/` page | engine tests on fixture config + example-niche tests |
| `data/*.json`, `design/`, PROGRESS/DESIGN docs | tomotiki state | **not shipped** |

## 2. What the user of the template does

**Goal: no terminal needed.** Two manual clicks can't be avoided (GitHub doesn't let a workflow
token do them).

1. Click **Use this template** (a template copy, not a fork: forks have cron disabled and share history).
2. A first-run workflow opens a **"Set up your site" issue** with a checklist:
   - [ ] Settings → Pages → Source: **GitHub Actions** (manual; the first deploy fails with a friendly link here if this is missing)
   - [ ] Actions → **Set up my site** → Run workflow (the wizard below)
   - [ ] Optional: add the `ANTHROPIC_API_KEY` secret for headline rewriting
3. **Set up my site** (`workflow_dispatch`, ≤10 single-line inputs): site name, subject in
   one sentence, language, sources (comma-separated URLs/feeds), update interval, rewrite on/off.
   It runs `tomopress init`, which:
   - resolves each URL to a feed (see §4), checks it parses and is recent, and gives it a weight
   - writes `config/site.yml`, `config/sources.yml`, `config/topics.yml`
   - commits them and posts a report to the setup issue: which sources worked, which failed and why,
     the first ~20 headlines, and the live URL.
4. Later changes: edit the YAML in the GitHub web editor, or use the **Add a source** issue form
   (an issue-triggered workflow adds the source and closes the issue).

Power users can run `uv run tomopress init` locally (interactive), `tomopress run` and `tomopress preview`.

## 3. Repo layout

```
config/            ← the ONLY place a site owner edits
  site.yml           name, tagline, subject, language, base_url, accent colours, fonts, pace, labels
  sources.yml        - url/feed, name, weight, kind: news|blog, enabled
  topics.yml         - slug, label, words, case_words (optional: no topics = just Top + Latest)
tomopress/         ← engine (Python package, renamed from tomotiki; owners don't touch it)
templates/ static/   ← generic theme driven by site.yml
examples/          ← ready configs: tech (= tomotiki), football club, one non-English niche
.github/workflows/  update.yml (cron + deploy), test.yml, setup.yml, first-run.yml, add-source.yml
data/              ← empty in the template; filled by CI (the pipeline's memory)
```

Rules from the research:
- Workflows must **never be edited by a workflow** (GITHUB_TOKEN can't push `.github/workflows/*`).
  So every choice, including the update interval, lives in `config/`. The cron runs often and
  exits early if the configured interval hasn't passed.
- Each workflow declares `permissions:` explicitly (new repos default to a read-only token).
- The cron keeps committing `data/*.json`, which keeps the repo active. GitHub pauses scheduled
  workflows after 60 days without activity. Don't use "keepalive" dummy-commit actions (GitHub
  has disabled the popular one).

**Getting engine updates to people's copies.** Template copies don't receive upstream changes.
Plan: an **Update engine** workflow (manual, later on a schedule) opens a pull request that
replaces `tomopress/`, `templates/` and `static/` with the latest tagged release. `config/` is never
touched. That is why the engine/config split must hold from day one.

## 4. Sources: website or feed

`tomopress resolve <url>` tries, in order:
1. If the URL is already a feed, use it.
2. Autodiscovery: `<link rel="alternate" type="application/rss+xml|atom+xml">`.
3. Common paths: `/feed`, `/feed/`, `/rss`, `/rss.xml`, `/atom.xml`, `/index.xml`, `/feed.xml`, `/?feed=rss2`.
4. Platform patterns: WordPress category feeds, Substack `/feed`, Ghost `/rss/`, Medium,
   YouTube channel feeds, Reddit `.rss`.
5. Fallback: a Google News `site:` search feed, using the niche's language/country and optional
   keywords. This is tomotiki's stand-in trick, turned into a helper:
   `google_news: {site, keywords, lang, country}`.
6. Otherwise, report "no feed found". **No HTML scraping.** A feed invites headline-and-link reuse;
   scraping doesn't. RSS-Bridge/RSSHub are mentioned in the docs as options people host themselves.

Rules carried over from tomotiki: honest User-Agent (built from the repo URL), conditional GET,
headlines + short summaries + links only, no article bodies, no images.

**Source suggestions (optional, needs the Claude key):** `tomopress suggest-sources "<subject>"` asks
Claude for candidate outlets, then resolves and verifies each one. Unverified feeds are never
written to the config.

## 5. Topics

- `topics.yml` uses the same rule engine as tomotiki (title hit 2 points, summary hit 1, keep ≥ 2;
  specialist-source fallback). It merges tomotiki's two topic tables into one.
- **Generation:** with a Claude key, `tomopress init` sends the subject and ~200 collected headlines
  and gets back 6–12 topics with keyword lists (structured output). It checks each topic's hit
  rate on the real articles and drops topics that are dead or catch everything.
- Without a key, the site starts with no topics (Top + Latest only) and the setup issue explains
  how to add some.
- Regex word boundaries assume space-separated scripts. CJK languages fall back to substring
  matching. This is flagged as a known limit.

## 6. Engine changes (from tomotiki)

- `config.py` loads and validates `site.yml`, `sources.yml` and `topics.yml` with Pydantic, so
  errors are clear ("sources.yml line 12: weight must be 0.5–3").
- **Embeddings:** English default `bge-small-en-v1.5`; any other language uses
  `paraphrase-multilingual-MiniLM-L12-v2` (fastembed, ~0.22 GB, 50+ languages, CPU). The clustering
  threshold is stored per model, because similarity scales differ between models. Re-tune it on
  2–3 niches.
- **Pace presets:** `fast` is tomotiki's settings (48h window, 12h half-life). `normal` is
  roughly 4 days / 24h. `slow` is ~10 days / 72h, for low-volume niches. Update intervals follow
  the preset unless overridden.
- **Small-niche behaviour:** with 5–15 sources most "stories" have one outlet. Ranking needs a
  sensible single-outlet mode (recency + weight), and the layout must still look full with ~20
  items. Test this specifically.
- **Rewrite prompt:** a template using subject, language and entity hints ("players, clubs,
  scores"). Same strict rules as tomotiki: specific headlines, no hype. The default model is
  `claude-haiku-5-5`.
- **Theme:** generated wordmark (site name plus an accent "pulse" dot in tomotiki's style, not
  tomotiki's logo itself), generated favicon, accent colours from `site.yml`, light/dark/auto kept,
  `lang` attribute and labels from config. Footer: attribution, "headlines link to their
  publishers", and a contact/takedown line.
- Keep tomotiki's calm design rules: no images, slow motion, phone-friendly.

## 7. Phases

| # | Phase | Done when |
|---|---|---|
| 0 | Scaffold: repo, README, CLAUDE.md, GPL-3.0 LICENSE, this plan | ✅ repo exists (this commit) |
| 1 | **Port engine generically**: copy tomotiki code → `tomopress/`, config loader, remove every hard-coded tech string, tech moves to `examples/tech/` | `tomopress run` with `examples/tech` gives tomotiki's output; engine tests pass on a fixture config |
| 2 | Source resolver + `tomopress init`/`add-source`/`check-sources` | 20 mixed real URLs resolve correctly; failures explained |
| 3 | Topics: `topics.yml` engine, Claude generator with hit-rate check, no-key fallback | generated topics for 3 niches look sensible |
| 4 | Theme: site.yml-driven templates, wordmark/favicon, labels, multilingual embeddings | a non-English example builds and looks right at phone width |
| 5 | Onboarding: first-run issue, Set up my site wizard, Add a source form, friendly Pages error, docs | someone with no terminal goes from template click to live site |
| 6 | **Dogfood**: 3 real throwaway repos from the template (football club, programming language, non-English niche); tune presets and thresholds | each runs 3+ days unattended without errors |
| 7 | Release v0.1: mark repo as template, README with screenshots and a 5-minute guide, Update engine workflow | public announcement |

Later (when the owner says the template is ready): tomotiki itself becomes an instance of the template (its config = `examples/tech`), so
both stop drifting. Multi-section hub (`tomotiki.com` + niche subdomains) builds on this.

## 8. Where subagents help

**Already used for this plan:** two in parallel:
- `coupling-audit` read all ~3,000 lines of tomotiki and produced the table in §1.
- `onboarding-research` did about a dozen web lookups for §2–§6.

That kept the main session's context small. It's a good pattern for read-only fact-finding.

**During the build:**
- **Phase 1: no subagents.** One session does it alone. Every later piece depends on the config
  schema and the package rename, so splitting it would cause merge conflicts.
- **Phases 2–5: 4 parallel builder agents** with strict file ownership. This is the same setup
  tomotiki used on 2026-12-03, and it worked well.
  - `source-resolver`: `tomopress/resolve.py`, `tomopress/collect.py`, `tests/test_resolve.py`
  - `topic-generator`: `tomopress/topics.py`, `tomopress/topicgen.py`, tests
  - `theme-builder`: `templates/`, `static/`, `tomopress/build.py`, `tomopress/brand.py`, tests
  - `onboarding-workflows`: `.github/`, `docs/GUIDE.md`
  - The lead owns `tomopress/config.py`, `tomopress/models.py` and `pyproject.toml` and integrates the rest.
- **Phase 6: one agent per niche** (`niche-football`, `niche-rust`, `niche-<language>`). Each one
  finds and verifies about 15 sources, runs the pipeline locally and reports clustering/ranking
  quality. This is independent work, so it runs in parallel cleanly.
- **Before release:** a `fresh-eyes` agent follows only the README, as a first-time user would,
  and reports every point where it gets stuck. A review agent goes over the diff.

**Not worth a subagent:** small edits, anything that touches the shared config schema, or visual
tuning that needs the owner's taste in the loop.

## 9. Decisions (owner, 2026-12-04)

1. **Name:** the product is **tomopress** (2026-12-04; "tomo" alone is crowded: an AI assistant startup, a crypto
   wallet, timer apps, and `tomo` is taken on PyPI; `tomopress` was free on PyPI, npm and GitHub). Repo
   `tomopress-template` (leaves `tomopress` free for a future engine/docs repo). Package and CLI `tomopress`,
   with `tomo` as a short alias; env vars `TOMOPRESS_*`.
2. **Visibility:** the repo stays **private until the v0.1 release** (phase 7), then becomes public and is marked as a template.
3. **tomotiki migration:** later, **when the owner decides the template is ready**. It is not tied to a phase, so don't migrate on our own initiative.
4. **No Claude key:** the site shows **Top + Latest only**, with original headlines and no topic pages. The setup issue explains how to add topics by hand or with a key. No keyword-mining fallback.
5. **Licence: GPL-3.0** (`LICENSE`). Copies that modify and *distribute* the engine must stay GPL. Running a
   site from a template copy is fine. Each site owner's repo is a GPL'd copy, so the README says so in plain words.

6. **Footer credit:** "Runs on tomopress", linking to the template repo; `credit: false` in site.yml removes it.

---

## Progress log (newest first)

### 2026-12-04
- **Phases 2–5 running as four parallel builders** (`source-resolver`, `topic-generator`,
  `theme-builder`, `onboarding-workflows`) with the file ownership in §8. The lead registered their
  CLI commands in `tomopress/__main__.py` beforehand so no shared file is edited concurrently.
- **Phase 1 done** (commit f88f891). tomotiki's engine is ported as `tomopress/`. Everything
  subject-specific comes from `config/`:
  - `site.yml`: name, tagline, subject, language, accent colours, pace preset, labels, credit, contact,
    entity hint, model, threshold
  - `sources.yml`: feed or `google_news:` helper, weight, kind news/blog
  - `topics.yml`: optional
  Also in phase 1:
  - Non-English sites use the multilingual MiniLM model, with per-model thresholds and vector caches.
  - The wordmark and favicon are generated from the site name.
  - `tomopress check` and `tomopress due` added; 107 tests.
  - `examples/tech` reproduces tomotiki's settings under a neutral name ("techpulse"). A live run gave
    143 feeds → 1,796 articles → 200 stories in 56s, and looks right at desktop and phone width.
- Repo renamed tomo-template → tomopress-template.
