# Buzzword weather

A Streamlit toy from ahmedavais.com: how often Hacker News mentions each engineering buzzword, and its weather now.
`README.md` explains how it works and how it's put together; read it before changing behavior.

## Checks

- CI (`.github/workflows/ci.yml`) runs on every pull request and push to main: `uv run ruff check .` and
  `uv run pytest`, which includes the sensors in `sensors/`. Run both before calling any change done.
- `uv run pytest -m integration` checks the real Hacker News search API. CI leaves it out.
- Duplication: the `duplication` job in `.github/workflows/ci.yml`, shared from
  [karkhana](https://github.com/ahmedavais/karkhana), fails when a change adds code duplicated elsewhere in the repo,
  tests included. `.jscpd.json` lists the lock and generated files it skips.
- Habit Hooks: `.habit-hooks/config.toml` opts this repo into Ahmed's global Claude Code Stop hook. When Claude stops,
  it checks what the branch changed for structural smells (too many parameters, high complexity, oversized functions and
  files, unused imports and dependencies) and hands Claude a coaching guide for each. Habit Hooks picks the Ruff rules;
  the limits are Ruff's defaults, such as 5 parameters, because this repo's Ruff config sets none. It needs `uv sync`,
  so deptry is in `.venv`.
- Adversarial review: `.github/workflows/adversarial-review.yml` has Claude Code review every pull request with the
  shared workflow and brief from [karkhana](https://github.com/ahmedavais/karkhana). It comments, and an open finding
  blocks the merge. The reviewer takes this repo's checks and conventions from this file, so keep them current here.
  `REVIEW.md` tells the review what failure looks like here and how many nits to post; update it when a finding comes
  back a second time.
- Review by risk: the `risk-tier` job in `.github/workflows/ci.yml` labels each pull request `risk: low`, `medium` or
  `high` from its changed files, with this project's own high-risk paths in `.github/risk-paths`; high gets an Opus
  review and a security pass. `.github/workflows/body-check.yml` fails a pull request whose body lacks Testing, Risk
  and How to revert sections. The ruleset requires the body check and every review thread resolved, so a finding
  blocks the merge until it is fixed or resolved with a reason. All shared from
  [karkhana](https://github.com/ahmedavais/karkhana)
- When the review runs: on a pull request that isn't a draft, when it opens or becomes ready for review, and when the
  `review-requested` label is added. Renovate's pull requests are also reviewed on every push and when reopened, because
  they merge themselves; don't add the label there, since it cancels the push's review and the cancelled run blocks the
  merge. On any other pull request a later push isn't reviewed: after pushing more than a trivial fix, or any change to
  a high-risk path (see Review by risk), remove the label if it's there and add it again, and wait for that review
  before merging. Never merge one until a whole review job has finished and passed (the data bot's never get one). Green
  checks don't show that: a commit pushed during a review, or after a failed one, shows the review as skipped. A running
  review covers only the commit it started on, so the rule above still decides whether to ask again. After a failed one,
  always ask again.
- Fast checks: `./check-fast` runs Ruff and the unit tests in seconds. Ahmed's global Claude Code Stop hook runs it when
  Claude stops on a branch that differs from main, and blocks the stop once with the failing output. Run it before
  saying a change is done
- Dependency updates: `renovate.json` follows the shared Renovate policy in
  [karkhana](https://github.com/ahmedavais/karkhana), for `pyproject.toml` and `uv.lock`, `.python-version` and the
  Actions. Patch and minor updates arrive as one pull request on Mondays and merge themselves once every check passes
  and no review finding is open, which deploys them. The lock file refresh and any major arrive the same day and stay
  open, assigned to Ahmed. When CI fails on one, the `failed-update-alarm` job in `.github/workflows/ci.yml` assigns it
  to Ahmed; its `needs` lists every other pull request job, so add a new job there too. Once a day,
  `.github/workflows/watch-stalled-updates.yml`, shared from karkhana, assigns Ahmed any Renovate pull request still
  open and unassigned three days after it opened, with a comment naming the checks holding it. The adversarial review
  skips a Renovate pull request only when it changes nothing but dependency manifests and lock files.
- The refresh Action runs the tests before it proposes a new almanac. The weekly words Action runs the integration
  tests and then the tests before it proposes `weekly_words.json`, and before each candidate pull request it opens.
  Both open their pull requests as the buzzword-weather data bot, so CI runs on them; the data ones merge themselves
  once CI passes. main takes changes only through a pull request with `test`, `duplication / new-clones` and the body check passing
  and every review thread resolved.
  Keep-awake visits the app every 4 hours and makes up to 10 tries to wake it.

## Brand

Follow the design rules in `~/brand/DESIGN.md`, and write in the voice described in
`~/Documents/Development/dynamicalchange/docs/brand.md`. `~/brand` is a link on Ahmed's Mac to a private repo, so the
deployed app can't read it: copy a value from `~/brand/tokens/` into the code when you need one.

The chart keeps its own colors in `buzzword_weather/chart.py`. The line colors tell the buzzwords apart, for colorblind
readers too, and the gray guide sits quietly behind them.

## Conventions

- Community Cloud deploys main on its own, so a push or merge to main is a deploy.
- Logic lives in `buzzword_weather/` as small modules, each with a `*_test.py` next to it. `app.py` reloads the code after a
  deploy, then only renders.
- Tests are sociable and state-based. No mocking libraries: outside systems are nullables with `create()` and
  `create_null()`, as `hacker_news.py` and `http_client.py` do. Tests never touch the network unless marked
  `integration`.
- No comments in code. Names and small functions carry the meaning.
- Counts are mentions per 10,000 posts, never raw counts: Hacker News posts far more now than in 2008. Weekly words
  are per 10,000 story titles.
- Ruff is lint only, no formatter.
- New features start as an [OpenSpec](https://github.com/Fission-AI/OpenSpec) change in `openspec/changes/` (`/opsx:propose`,
  then `/opsx:apply`, then `/opsx:archive` once it ships). `.claude/skills/openspec-*` and `.claude/commands/opsx/` are
  generated by `openspec init`. `openspec/specs/` holds the living specs. Archived changes in `openspec/changes/archive/`
  are a frozen record, so `.jscpd.json` skips them.
- `playground/` is for throwaway exploration. Ahmed's global gitignore keeps it out of git, not this repo's `.gitignore`.
