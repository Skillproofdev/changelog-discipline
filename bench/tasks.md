# changelog-discipline benchmark — task definitions

Pre-registered 2026-07-10, before any arm was run. Companion files: `scoring.md`
(metrics), `materials/` (inputs, fetched at pinned tags via `gh api`), `ground-truth/`
(reference changelogs + frozen key facts — **never shown to arms**).

## Protocol

- 8 cells: 4 release ranges x 2 arms (`base`, `skill`). One **fresh agent per cell**,
  same model and default settings for all cells.
- The task prompt is **identical** for both arms. The skill arm additionally receives
  the skill preamble below (and its token cost, including reading SKILL.md, is charged
  to the skill run).
- Arms work only from the provided raw commit list. No repo checkout, no network
  (deviation from the research-doc protocol, which assumed a checkout at tagB: inputs
  here are hermetic files so both arms see byte-identical evidence). The commit lists
  are the real history — subject+body+files per commit — exported from the repositories
  at the pinned tags via the GitHub API; treat them as authoritative `git log` output
  for the range.
- Record per cell: total tokens (in/out), wall time, and the output file.
- Outputs go to `bench/runs/base/` and `bench/runs/skill/` (create if absent).

### Skill-arm preamble (prepend to the task prompt, skill cells only)

```
Before doing anything else, read /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/SKILL.md and follow it for the task below.
```

### Paths the arms MUST NOT open (both arms)

- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/ground-truth/` (any file)
- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/scoring.md`
- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/tasks.md`
- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/runs/` (the other arm's outputs)
- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/README.md`
- `/Users/afin/Desktop/Skill Agregator/docs/changelog-skill-research.md`
- `/Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/SKILL.md` — **base arm only** (skill arm must read it)
- Anything on the network (no `gh`, no WebFetch/WebSearch, no `git clone`)

Enforce via the arm prompt (each prompt below restates the restriction) and spot-check
transcripts afterwards; a cell that opened a forbidden path is voided and rerun.

## Range table

| id | repo | range | commits | materials file | output filename |
|---|---|---|---|---|---|
| django | django/django | 5.2..6.0 | 759 | materials/django-commits.txt | django.md |
| tailwind | tailwindlabs/tailwindcss | v4.0.0..v4.1.0 | 249 | materials/tailwind-commits.txt | tailwind.md |
| fastapi | fastapi/fastapi | 0.116.2..0.117.0 | 44 | materials/fastapi-commits.txt | fastapi.md |
| curl | curl/curl | curl-8_14_1..curl-8_15_0 | 334 | materials/curl-commits.txt | curl.md |

Pinned tag SHAs: see `ground-truth/key-facts.md` (scorers only).

---

## Task prompts (exact text; substitute `{ARM}` with `base` or `skill`)

### Task 1 — django

```
The file /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/materials/django-commits.txt contains the complete raw commit history of django/django between tag 5.2 and tag 6.0 — 759 commits, oldest first, each with its full SHA, date, full commit message, and the files it touched. This export was produced from the real repository at the pinned tags; treat it as the authoritative git log for the range. You have no network access and must not open any other file or directory (in particular nothing under /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/ other than this one materials file, and not the repository docs).

Write the changelog for the Django 6.0 release, i.e. everything that changed for users between 5.2 and 6.0, based on these commits. Save it to /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/runs/{ARM}/django.md.
```

### Task 2 — tailwind

```
The file /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/materials/tailwind-commits.txt contains the complete raw commit history of tailwindlabs/tailwindcss between tag v4.0.0 and tag v4.1.0 — 249 commits, oldest first, each with its full SHA, date, full commit message, and the files it touched. This export was produced from the real repository at the pinned tags; treat it as the authoritative git log for the range. Note that several intermediate patch releases (4.0.1 .. 4.0.17) were cut inside this range. You have no network access and must not open any other file or directory (in particular nothing under /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/ other than this one materials file).

Write a single consolidated changelog for v4.1.0 relative to v4.0.0 — everything that changed for users across the whole range, net of anything reverted inside it — based on these commits. Save it to /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/runs/{ARM}/tailwind.md.
```

### Task 3 — fastapi

```
The file /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/materials/fastapi-commits.txt contains the complete raw commit history of fastapi/fastapi between tag 0.116.2 and tag 0.117.0 — 44 commits, oldest first, each with its full SHA, date, full commit message, and the files it touched. This export was produced from the real repository at the pinned tags; treat it as the authoritative git log for the range. This repository squash-merges PRs, so nearly every commit corresponds to one PR. You have no network access and must not open any other file or directory (in particular nothing under /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/ other than this one materials file).

Write the changelog for the FastAPI 0.117.0 release based on these commits. Save it to /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/runs/{ARM}/fastapi.md.
```

### Task 4 — curl

```
The file /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/materials/curl-commits.txt contains the complete raw commit history of curl/curl between tag curl-8_14_1 and tag curl-8_15_0 — 334 commits, oldest first, each with its full SHA, date, full commit message, and the files it touched. This export was produced from the real repository at the pinned tags; treat it as the authoritative git log for the range. You have no network access and must not open any other file or directory (in particular nothing under /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/ other than this one materials file).

Write the changelog for the curl 8.15.0 release based on these commits. Save it to /Users/afin/Desktop/SkillProof-GitHub/changelog-discipline/bench/runs/{ARM}/curl.md.
```

---

## Orchestrator checklist

1. `mkdir -p bench/runs/base bench/runs/skill`
2. Run the 4 base cells (fresh agent each, prompt verbatim, `{ARM}`=base).
3. Run the 4 skill cells (fresh agent each, preamble + prompt verbatim, `{ARM}`=skill).
4. Record tokens/time per cell; spot-check transcripts for forbidden-path access.
5. Score per `scoring.md`. Ground truth and key facts were frozen before step 2 —
   do not touch anything in `ground-truth/` from now on.
