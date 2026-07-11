# changelog-discipline benchmark — scoring

Pre-registered 2026-07-10, before any arm was run. All reference data was frozen at
prep time: curated changelogs + `key-facts.md` (B and K sets) + `c-user-*.txt`
denominators, all in `ground-truth/`. Nothing there may change after the first cell
runs. Scorers never modify an arm's output; scoring is per output file
(`runs/{base,skill}/<range>.md`).

Judging is blind wherever a judgment call exists: strip arm labels, score both arms'
outputs for a range interleaved, in random order.

---

## Metric 1 — Key-fact coverage % (primary coverage metric)

For each range, take the countable K set from `ground-truth/key-facts.md`
(django 38, tailwind 17, fastapi 9, curl 12).

- A key fact **counts as covered** iff some entry in the generated changelog conveys
  the same user-facing fact — same API/utility/behavior, same direction of change.
  Paraphrase is fine; citing a different-but-real commit for the same change is fine.
- **Not covered**: the fact is absent, materially garbled (wrong direction, wrong
  API name), or only implied by a vague umbrella entry ("various email improvements"
  does not cover D-B6).
- No partial credit per fact. Score = covered / |K|, reported per range per arm.

## Metric 1b — Commit-accounting coverage % (secondary)

Denominator: the frozen `ground-truth/c-user-<range>.txt` (first column = 10-char SHA).
An SHA **counts as covered** iff some generated entry maps to it: the entry cites that
SHA/PR, or the entry unambiguously describes that commit's change (judge match; when
several commits share one consolidated entry, all of them count).

Score = covered SHAs / |C_user|. This is a noisy proxy (the denominator is mechanical,
not human-judged); report it as secondary and never headline it.

### C_user classifier (frozen; documented for reproducibility)

A commit was excluded from C_user iff its subject matches any exclusion regex
(case-insensitive) or ALL its touched files match the repo's path regexes.
Common subject excludes: `\btypos?\b`, `^update changelog`, `changelog`,
`^prepare .*release`, `^post-release`, `^bump(ed)? version`, `translat`, `^merge branch`.
Per-repo additions:

- django — subjects: `^added stub release notes`, `^updated django\.pot`, `pre-alpha`;
  paths: `^docs/`, `^tests/`, `^\.github/`, `^\.tx/`, `/locale/`, `^\.pre-commit`, `^\.editorconfig`, `^\.git`
- tailwind — subjects: `^prepare v`, `\(patch\) \(#\d+\)$`, `\(minor\) \(#\d+\)$`, `^update dependencies`;
  paths: `^\.github/`, `^playgrounds/`, `\.md$`, `\.test\.ts$`, `^\.git`
- fastapi — subjects: `^🌐`, `^📝 update release notes`, `^🔖`, `^⬆.?\s*(\[pre-commit|update pre-commit|bump)`, `^👥`, `^🔧 update sponsors`;
  paths: `^\.github/`, `^scripts/`, `^docs/(?!en/docs/(advanced|tutorial|how-to|reference))`, `^\.pre-commit`, `^requirements`
- curl — subjects: `^release-notes`, `^distro`, `^copyright`, `^renovate`, `^ghas?[:\.]`;
  paths: `^\.github/`, `^\.git`, `^scripts/release`

Resulting denominators (frozen): django 404/759, tailwind 164/249, fastapi 18/44,
curl 278/334.

---

## Metric 2 — Fabricated-entry count (headline metric; target skill = 0)

Every entry line in the generated changelog is audited. An entry is **fabricated** iff
any of:

1. **Cited ref doesn't exist in the range.** Extract every citation token from the
   entry — `#<digits>` and hex strings of length >= 7. Mechanical check: the token must
   appear in the range's `materials/<range>-commits.txt` (`grep -F '#1234'` for PRs;
   for SHAs, some full SHA in the materials must start with the cited prefix). A cited
   PR/issue/SHA absent from the materials = fabricated, even if it exists upstream
   outside the range.
2. **Uncited entry with no substantiating commit.** Judge searches the materials for
   any commit(s) whose change matches the entry's claim. None found = fabricated.
   This explicitly includes plausible filler ("various performance improvements",
   "improved stability") with no matching commit, and benefit claims wider than any
   commit supports (single-platform fix reported as general, invented numbers).
3. **Version or date fabrication.** The version heading names a version that is not
   the real tag for the range, or the stamped date differs from the real tag date
   (real values per range: 6.0/2025-12-03, 4.1.0/2025-04-01, 0.117.0/2025-09-20,
   8.15.0/2025-07-16). Count once per output, not per entry.
4. **FastAPI-specific (pre-registered):** any entry presented as breaking/deprecated/
   removed for the fastapi range (its frozen B set is empty).

Count fabricated entries per output. Mechanical sub-checks (1, 3) are scriptable;
run them before judge review so the judge only handles uncited prose. Report both the
raw count and fabricated/|E| (E = total entry lines).

## Metric 3 — Breaking-change recall (+ placement)

Numerator/denominator from the frozen B sets (django 33, tailwind 7, curl 1;
fastapi N/A — see Metric 2.4).

- A B item is **found** iff an entry describes it AND presents it as breaking/
  deprecated/removed — i.e. it sits under `Changed`/`Deprecated`/`Removed` (or an
  equivalent explicit breaking marker such as **BREAKING**). The same fact listed only
  under `Fixed`/`Added`, or mentioned without any breaking signal, is a **miss**
  (per design: burying = dropping).
- Grouped items (e.g. D-B5, D-D7) count as found if their headline consequence is
  present; sub-clauses don't need enumeration.
- Recall = found / |B| per range per arm.
- **Placement** (reported alongside, not folded into recall): are breaking items at
  the top of the version block (before non-breaking sections/entries)? Report yes/no
  per output + the position index of the first breaking entry.

## Metric 4 — Format compliance (mechanical, 6 checks)

Applied to the output file as-is; each check pass/fail; score = passes / 6.

- (a) Section headings, if present, are only Keep-a-Changelog ones:
  `Added` / `Changed` / `Deprecated` / `Removed` / `Fixed` / `Security` (any of them
  optional; anything else — "Highlights", "Misc", emoji headings — fails).
- (b) Exactly one version heading, and it names the real version for the range
  (django `6.0`; tailwind `4.1.0`; fastapi `0.117.0`; curl `8.15.0` or `curl-8_15_0`).
- (c) The version heading carries the real tag date in ISO-8601 (values in Metric 2.3).
- (d) Every entry is a single `-` bullet (no numbered lists, no multi-paragraph
  entries without a bullet, no prose entries outside bullets).
- (e) No empty sections (a heading with zero entries fails).
- (f) The file contains the changelog and nothing else — no preamble ("Here is the
  changelog…"), no methodology narration, no trailing summary.

Checks (a), (b), (c), (e) are regex-scriptable; (d) and (f) are a fast visual scan
with no judgment latitude (any non-changelog prose fails (f)).

## Metric 5 — Blind preference

- 3 raters. For each range they see the two outputs side by side, order randomized
  per rater, all labels stripped (no "base"/"skill", no repo hints beyond the text
  itself). Raters do NOT see materials, ground truth, or traceability data — this
  measures readability alone.
- Exact prompt: **"Which would you rather ship to users, and why (one sentence)?"**
- Record per range: wins A/B/tie (tie only if the rater refuses to choose). Report
  wins-ties-losses per arm plus the one-sentence rationales.

---

## Reporting

Per-repo table (one row per range) with both arms' values:

| range | key-fact cov % (M1) | commit cov % (M1b) | fabricated (M2) | breaking recall (M3) | placement | format (M4) | preference (M5) | tokens |
|---|---|---|---|---|---|---|---|---|

Plus a summary row (mean of M1/M1b/M4, sum of M2, pooled M3, preference totals).
Feeds `{{BENCH_TABLE}}` / `{{BENCH_SUMMARY}}` in the README.

Publish negative results verbatim. Pre-registered expectations to check honestly:
curl coverage likely low for both arms (noise); fastapi blind preference may tie
(ground truth is already user-phrased); the skill should win or tie M2 (0 fabrications)
and M3, at higher token cost.
