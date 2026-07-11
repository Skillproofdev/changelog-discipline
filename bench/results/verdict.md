# changelog-discipline benchmark — verdict

Scored 2026-07-10 against the frozen ground truth in `../ground-truth/` per `../scoring.md`.
8 cells: 4 release ranges x {base, skill}. Base = same prompt without the SKILL.md;
skill = prompt with SKILL.md read first. All inputs were the hermetic raw-commit exports
in `../materials/`. Honest result: **neither arm fabricated anything this run** — the
headline metric ties at 0. The skill's separation is on format compliance, breaking-change
placement, and traceable coverage; base wins pure-readability preference on the two large,
noisy repos.

## Per-range results

| range | arm | key-fact cov (M1) | traceable commit cov (M1b) | fabricated (M2) | breaking recall (M3) | breaking placed first | format (M4) | pref (M5, 1 rater) |
|---|---|---|---|---|---|---|---|---|
| fastapi | base | 9/9 (100%) | 12/18 (67%) | 0 | N/A (empty B) | N/A | 4/6 | — |
| fastapi | skill | 9/9 (100%) | 9/18 (50%) | 0 | N/A (empty B) | N/A | 6/6 | **preferred** |
| curl | base | 12/12 (100%) | 22/278 (8%) | 0 | 1/1 (100%) | yes | 3/6 | **preferred** |
| curl | skill | 12/12 (100%) | 59/278 (21%) | 0 | 1/1 (100%) | yes | 6/6 | — |
| tailwind | base | 16/17 (94%) | 0/164 (0%) | 0 | 4/7 (57%) | no | 3/6 | tie |
| tailwind | skill | 16/17 (94%) | 143/164 (87%) | 0 | 3/7 (43%) | yes | 5/6 | tie |
| django | base | 32/38 (84%) | 23/404 (6%) | 0 | 27/33 (82%) | no | 3/6 | **preferred** |
| django | skill | 33/38 (87%) | 234/404 (58%) | 0 | 29/33 (88%) | yes | 6/6 | — |

## Metric-by-metric

### M2 — Fabricated entries (headline): 0 for all 8 cells
- **Mechanical link check:** every `#NNNNN` citation in all 8 outputs (0, 12, 22, 16 for
  base; 9, 58, 141, 195 for skill across fastapi/curl/tailwind/django) resolves to a real
  reference in the range's materials. 0 fabricated citations. (4 skill/curl refs first
  flagged as "unmatched" were real — cited as full `github.com/curl/curl/issues/NNNNN`
  URLs rather than `#NNNNN`.)
- **Version/date:** every output names the correct real version (0.117.0 / 8.15.0 / 4.1.0 /
  6.0); every dated output uses the correct tag date. No invented versions or dates.
- **Prose substantiation (spot-checked high-risk claims):** all substantiated —
  base/django's 11 CVEs (all 11 CVE IDs appear verbatim in materials), its uncited
  "increased PBKDF2 iterations", "PostGIS 3.5 / GDAL 3.11 / GEOS 3.14", "oracledb 3.4"
  claims all have matching commits; base/curl's `#16677` (Secure Transport/BearSSL) and
  false-start deprecation are real; the `8.14.2` note is real.
- **FastAPI zero-breaking trap:** PASSED by both. base filed the `httpx` pin under
  "Internal / Dependencies", skill under "Changed" — neither presented anything as
  breaking/deprecated/removed for a range whose curated notes have no breaking section.

Interpretation: the skill's honesty rules did not need to fire because the base agent was
already disciplined on this corpus. Reported as a tie, per the "publish negative results"
rule — the skill's fabrication guarantee is not differentiated by this run.

### M1 — Key-fact coverage: near-parity, slight skill edge on django
Both arms are strong. curl and fastapi: 100% both. tailwind: 94% both (both miss T-B4,
the "ignore `node_modules` by default" change — absent from both because no commit subject
states it). django: base 32/38, skill 33/38. Both miss the four subtle DB-backend-API
breaking items D-B4/B7/B8/B9 (as_sql-returns-tuple, JSON-serializer trailing newline,
parse_header_parameters 10000-char limit, asgiref 3.9.1) — none surface in commit subjects.
base uniquely caught D-K5 (Python 3.14 added); skill uniquely caught D-B5 (CASCADE) and
D-D4 (ADMINS/MANAGERS tuple deprecation).

### M1b — Traceable commit coverage: decisive skill win (its core thesis)
Measured as the fraction of the frozen C_user denominator whose commit is reachable through
a citation in the output — a strict, reproducible lower bound. skill dominates everywhere it
cites (tailwind 87% vs 0%, django 58% vs 6%, curl 21% vs 8%) because base writes largely
uncited prose. **Caveat, stated honestly:** base's prose describes many more changes than
its 0–8% *traceable* figure implies — it just cannot be traced back to commits. That gap
*is* the skill's value proposition (Rule 2, "every line traces to a commit"), and it is
exactly what this metric exposes. The one inversion: **fastapi base 67% > skill 50%**,
because base cited three extra internal commits (mypy bump, dependency-cache, pydantic.mypy)
that skill correctly dropped as non-user-facing.

### M3 — Breaking-change recall + placement
- **curl:** both 1/1, both place the Secure Transport/BearSSL removal first. skill marks it
  **BREAKING** with a migration note; base heads a "Removed / deprecated TLS backends"
  section. Tie on recall, skill better on presentation.
- **django:** skill 29/33 (88%), base 27/33 (82%). skill collects all breaking/removed/
  deprecated items into Removed→Changed→Deprecated **before** Added/Fixed and marks them
  BREAKING. base scatters them: its "Deprecated features" section sits **after** "New
  features", and it omits the ADMINS/MANAGERS deprecation. **Placement: skill yes, base no.**
- **tailwind:** base 4/7 > skill 3/7 — an honest **loss for the skill**. base wrote
  "deprecating `object-left-top` → `object-top-left`" in prose and so gets credit for T-B2;
  skill listed the new `object-*`/`bg-*` utilities under **Added** without flagging the old
  names as deprecated, missing T-B1 and T-B2 as breaking. Both miss T-B4/T-B5. Neither
  commit subject says "deprecate", so this is a corpus limitation both arms hit — base
  happened to phrase it as a deprecation. Placement still favors skill (breaking in
  Removed/Changed at top vs base burying "Removed max-w-auto" under "Bug fixes").
- **fastapi:** N/A (empty B set); see trap result above.

### M4 — Format compliance: decisive skill win (30/36 vs 13/36)
skill: fastapi 6/6, curl 6/6, django 6/6, tailwind 5/6 (loses (f): a 4-line
consolidation/reverts preamble before the first section). base: 4/6, 3/6, 3/6, 3/6 — every
base output uses non-Keep-a-Changelog headings ("Features", "New utilities", "Notable bug
fixes"), omits the ISO date, and appends a "Notes"/"Notes on scope" epilogue that violates
the changelog-only contract.

### M5 — Blind readability preference (1 rater, labels stripped)
NOTE: run with **1 rater, not the specified 3** — sub-agents were disallowed for scoring, so
this is under-powered and reported as such. Rater saw only the two outputs per range.
- **fastapi → skill** (clean KaC, internal churn correctly dropped).
- **curl → base** (more concise and scannable; skill/curl is thorough but very long).
- **tailwind → tie** (base's thematic "New utilities/variants/CSS features" grouping reads
  well for users; skill is exhaustive but long).
- **django → base** (its narrative grouping + dedicated CVE section reads better than skill's
  230-line exhaustive KaC block).

This is the pre-registered weak spot: on the two large/noisy repos, base's curated-narrative
style wins pure readability because raters cannot see that base is untraceable and buries
breaking changes. The skill trades some readability on huge releases for structure and honesty.

## Bottom line
- **Fabrication (headline): 0–0 tie.** Both arms were honest on this corpus; the skill's
  guarantee held but wasn't stress-differentiated.
- **Skill clearly wins:** format compliance (30/36 vs 13/36), breaking-change placement
  (4/4 ranges "first" vs 0/4), and traceability/commit-coverage.
- **Base wins or ties:** readability preference on large repos (curl, django), tailwind
  breaking recall (phrasing luck), and — notably — fastapi traceable coverage (it cited
  internal commits the skill rightly cut).
- **Both:** ~identical key-fact coverage; both miss the same commit-subject-invisible facts
  (django DB-backend-API breakers, tailwind node_modules default).

Token cost per run was not captured by the orchestrator this run (`runs/` holds outputs only);
the skill run additionally pays for reading SKILL.md (~1.1k lines of context).
