# Project state

Updated: 2026-12-06. Sources: `git log origin/master`, `gh-axi pr list -R beardedgingerdesigns/calendarize` (merged and open), `CHANGELOG.md`, this wiki.

## Built and live

- Craft 5 port of the recurring-date field, released as 3.0.0 (2026-09-18): requires `craftcms/cms` ^5.0 and PHP ^8.2, field type moved to the Craft 5 field API. The `craft_calendarize` table shape and the public Twig/PHP API are unchanged. Source: https://github.com/beardedgingerdesigns/calendarize/pull/1, `CHANGELOG.md`.
- Agent guide (`AGENTS.md`) and lab/decision docs on `master` (2026-10-17). Source: https://github.com/beardedgingerdesigns/calendarize/pull/2, [verification-lab.md](verification-lab.md), [decisions/README.md](decisions/README.md).
- "Live" is unverified: no deploy path, staging URL or release procedure is recorded (see [decisions/README.md](decisions/README.md#release-boundaries)). Whether a 3.0.0 tag or Packagist release exists is not in the wiki; not checked.

## In progress

- Nothing. No open PRs on `beardedgingerdesigns/calendarize` (`gh-axi pr list`).
- Remote branch `origin/fm/agents-shape-calendarize` still exists; it is presumably the head of the merged PR #2, not confirmed.

## Open items

- Source disagreement: a session-start summary listed open issues #91-#93 and PRs #86, #89, #94 for this repo, but `gh-axi issue list -R beardedgingerdesigns/calendarize` reports issues disabled and `gh-axi pr list` shows none open. They look like upstream `unionco/calendarize` items; not verified here. Issue #92 ("Craft 5 compatible?") and #93 (Craft 5 field conversion) would be answered by 3.0.0 if they are upstream.
- No release or hosting contract: ask the owner for release/hosting access and record a verified procedure in `decisions/README.md`.
- No reproducible lab: `lab/` and `.ddev/` are git-ignored; a fresh worker copy needs lab provisioning from the maintainer ([verification-lab.md](verification-lab.md)).
- No tests or lint scripts in `package.json` / `composer.json`; verification is manual.
- Wiki has no `index.md` or `log.md`; this file is the only state page.

## Next step

Confirm with the owner how 3.0.0 reaches consuming sites (tag/Packagist/path repo), and record it in `decisions/README.md`. No other work is queued in the sources.
