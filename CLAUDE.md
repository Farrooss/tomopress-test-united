# tomopress-template — notes for Claude

A distributable GitHub template that makes tomotiki-style news sites for any niche
(subject + sources → clustered, ranked static site on GitHub Pages).

- Read `docs/PLAN.md` first: plan, phases, subagent split, owner decisions, progress log (keep it current).
- Dev: `uv sync`, `uv run pytest -q`, `uv run tomopress --help`. Try the tech example with
  `TOMOPRESS_CONFIG=$PWD/examples/tech uv run tomopress run` (data/ and site/ are gitignored in this repo).
- The engine code is ported from `~/Work/tomotiki` (see its CLAUDE.md and docs/ARCHITECTURE.md).
  Never copy tomotiki's `data/`, `design/` or branding into this repo.
- Hard rule: the owner edits only `config/`. The engine (`tomopress/`, `templates/`, `static/`) must
  stay replaceable by the "Update engine" workflow. Workflows must never rewrite `.github/workflows/*`.
- Same taste as tomotiki: calm, no images, specific headlines, phone-friendly.
- Push to GitHub as you go. Keep docs/PLAN.md current (add a progress log once building starts).
