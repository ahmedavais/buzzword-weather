# Reviewing buzzword weather

What the adversarial review needs beyond `AGENTS.md`. Built on 2026-12-21 from the 36 findings the review posted on
11 pull requests since 2026-10-15. Change it when a finding comes back a second time, or when one turns out to be noise.

## What failure looks like here

- The page promises something the data can't back. "Never seen before" for a word that was only under the recording
  floor, or "one more week and it's nominated" for a word already proposed. Follow a word through ranking, the cut to
  the ones shown, the watch list and the nomination, over several weeks, and check each sentence the page says about it
- A test that passes with the bug in place. The commonest one here is a case that another rule already excludes: take
  the rule under test away and see whether the test still passes. Check that its title names the rule it proves
- A scheduled Action that fails without anyone hearing: a pipe without `pipefail`, a skipped sensor with no deadline, a
  data pull request whose checks fail while it waits to merge itself
- Text from Hacker News used as it came. Anyone can write a story title, so it can carry Markdown, a link or an
  `@mention` into the page or a pull request body
- A number or schedule in `README.md`, `AGENTS.md` or `openspec/specs/` that the code doesn't keep, such as a longest
  wait or how often something is recorded. Work it out from the constants

This file steers the review, so a pull request that adds to what it skips, loosens the nit rule or drops an item from
"What failure looks like here" gets a finding for that change, quoting any reason it gives, as a loosened rule in
`AGENTS.md` does.

## Nits

At most one nit per review, and only when there's no finding. Put it in the summary comment, after the verdict, marked
`Nit:`. Never post it inline: that opens a review thread, and an open thread blocks the merge.

## Before posting

- A finding needs a case that fails: an input, a command, a page, a number. "Could be fragile" isn't one
- Read the earlier findings on the pull request. If one is still open and unchanged, count it in the summary instead
  of posting it again
