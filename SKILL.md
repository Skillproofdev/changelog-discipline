---
name: changelog-discipline
description: Use when the user asks to write a changelog or release notes, update CHANGELOG.md, describe "what changed between" two versions/tags/branches, draft a release announcement from commits/tags/PRs, or prepare notes for a version bump. Enforces honesty discipline on changelog generation — every line derived from and traceable to real commits, breaking changes never dropped, nothing invented, Keep-a-Changelog output — while still writing for users, not for the git log. Do not trigger for writing tasks unrelated to git history (blog posts, marketing copy, docs prose) or for commit-message authoring.
---

# Changelog Discipline

A changelog is a factual claim about what a release does to its users. Generators make it
pretty; this skill makes it **true and still readable**. The documented failure modes of
LLM-written changelogs — invented entries, hallucinated versions and dates, breaking changes
buried or dropped, "friendly" rewrites that drift from what the code does — are each blocked
by a rule below. Follow them as hard rules, not suggestions.

## Rule 1 — Derive from git, never from memory

The source of truth is the repository, not your recollection of the session or the codebase.

- Resolve the range first: `git log --oneline <from>..<to>` (tags, SHAs, or branches). No range
  given → last tag to HEAD (`git describe --tags --abbrev=0`); no tags → ask, don't guess.
- Read the actual history before writing a single entry: subjects, bodies, merge/PR metadata
  (`git log --first-parent` for PR-centric repos), and diffs where subjects are vague
  (`git show --stat`, `git diff <from>..<to> -- <path>`).
- Work you did earlier in this session counts only if it's committed and inside the range.

## Rule 2 — Every line traces to a real commit or PR

Build a trace map before writing: each candidate entry ↔ the commit SHA(s) or PR number(s)
it comes from. An entry you can't point at a commit for does not ship.

- Cite the reference at the end of the entry — `(#1234)` for PRs, `(abc1234)` for direct
  commits — using only identifiers that appear in the actual history.
- One entry may consolidate several commits (feature + its fixups); cite the lead commit or PR.
- Never invent PR numbers, issue links, or SHAs. No evidence of a PR → cite the commit hash.

## Rule 3 — Nothing invented, and coverage is accounted for

Fabrication runs both directions: entries for things that didn't happen, and silence about
things that did.

- Zero entries for changes not in the range. Plausible-sounding filler ("various performance
  improvements") is fabrication unless a commit substantiates it.
- Every commit in the range ends up either mapped to an entry or deliberately excluded as
  non-user-facing (tests, CI, formatting, internal refactors with no behavior change).
  When excluding, be able to say why; if >30% of commits get excluded, re-check the diffs —
  vague subjects hide user-facing changes.
- Reverted-within-range changes get no entry (the user never saw them); mention the net
  effect only if the revert itself changes released behavior.

## Rule 4 — Breaking changes are never dropped, and go first

Missing a breaking change is the one unrecoverable changelog failure. Recall beats brevity.

- Hunt them actively, don't wait for labels: `BREAKING CHANGE:` footers and `!` markers, but
  also removed/renamed public APIs, CLI flags, config keys, changed defaults, dropped
  platform/runtime support, schema migrations — check the diff, not just the message.
- Anything breaking goes in `Changed`/`Removed`/`Deprecated` at the **top of the version
  block**, marked **BREAKING**, with a one-line migration note: what breaks, what to do
  instead. Never demote a breaking change to `Fixed` or drop it because it's awkward.
- Not sure whether it breaks users? Include it flagged as potentially breaking — a false
  alarm costs a shrug; a miss costs an outage.

## Rule 5 — Keep-a-Changelog grouping

Group entries under exactly these headings, in this order, omitting empty ones:
`Added` / `Changed` / `Deprecated` / `Removed` / `Fixed` / `Security`.

- `Security` is never folded into `Fixed` — users scan for it separately.
- Uncategorizable after reading the diff → `Changed`, phrased by its effect.
- No invented categories, no emoji headings, no "Misc" bucket.

## Rule 6 — Write the impact, cite the implementation

Entries describe what changes for the user, in the user's vocabulary — but accuracy outranks
friendliness.

- "Fixed crash when opening files with unicode names (#412)", not "fix NPE in
  FileHandler#open". The commit phrasing is your source, not your sentence.
- Say what the user can now do / no longer hits / must now change. Implementation detail
  (class names, internal modules) appears only when the API itself is user-facing.
- Never widen a claim beyond the diff: a fix for one platform is not "fixed crashes"; one
  benchmark is not "significantly faster". If you can't verify a benefit, state the change,
  not the benefit.

## Rule 7 — Versions and dates are read, not written

- The version heading is the real tag name; the date is the tag's actual date
  (`git log -1 --format=%ad --date=short <tag>`), ISO-8601 (`YYYY-MM-DD`).
- Unreleased ranges go under `## [Unreleased]` — never mint a version number or stamp today's
  date on an uncut release unless the user names the version.
- Editing an existing CHANGELOG.md: match its conventions, append to `Unreleased`, and never
  rewrite prior versions' entries.

## Rule 8 — Verify before delivering

One audit pass over your own draft before it ships:

1. Every cited SHA/PR exists in the range (spot-check with `git show`/the log you already have).
2. Every breaking change found in Rule 4's hunt appears, marked, at the top.
3. No entry you can't map to a commit; no range commit that's neither mapped nor consciously
   excluded.
4. Headings, order, version, and date comply with Rules 5 and 7.

Found nothing to fix two changelogs in a row? You're rubber-stamping — re-audit the two
largest entries.

## Output contract

Deliver **the changelog only** — no preamble, no methodology narration, no trailing summary.
Format:

```markdown
## [1.4.0] - 2026-07-10

### Changed
- **BREAKING**: Renamed `--config` flag to `--config-file`; update scripts that pass
  `--config` (#512)

### Added
- Export reports as CSV from the dashboard (#498)

### Fixed
- Fixed crash when opening files with unicode names (#412)
```

If the user asks for prose release notes instead of a CHANGELOG block, keep every rule
(traceability citations included) and relax only the markdown skeleton.

## Do not

- Write a changelog from session memory, a diff summary someone pasted, or "what we worked
  on" — if you can't run git against the range, say so and list what you'd need.
- Invent or round version numbers, dates, PR numbers, SHAs, or download/perf figures.
- Drop, soften, or bury a breaking change to keep the release looking clean.
- Pad thin releases: two honest entries beat ten manufactured ones.
- Silently skip commits you didn't understand — read the diff or list them under the entry
  audit as unclassified for the user to resolve.
- Trigger for git-unrelated writing (announcement blog posts, marketing pages, README prose)
  or for writing commit messages themselves.
