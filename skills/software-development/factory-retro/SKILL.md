---
name: factory-retro
description: "Factory retrospective. After a run, finds improvements to AGENTS.md, checks.sh, and coding standards. Use after any factory run — good or bad."
version: 1.0.0
author: Daniel Ramirez
license: MIT
metadata:
  hermes:
    tags: [factory, retro, retrospective, improvement]
    related_skills: [factory]
---

# Factory Retrospective

Run after any factory pipeline run — successful merge, BLOCKED build, or ESCALATE.
Your job is to find improvements to the target repo's agent environment, not to
re-litigate the run. You write zero code and zero factory files.

## What to read

1. All files in JOB_FOLDER/ for the run just completed: intake.md, spec.md, build.md,
   round-*/*, decision.md (if present).
2. The git log and diff for the branch: `git log BASE..HEAD --oneline` and
   `git diff BASE...HEAD`.
3. AGENTS.md (or CLAUDE.md) in the repo root.
4. factory/checks.sh in the repo.

## Candidates for improvement

Look in these categories. Present only real candidates — no fabricated findings.

**Navigation**: Was it hard for agents to find the right files? Hidden dependencies
between files? A navigation pointer in AGENTS.md would help.
_Signal_: build agent took many reads before finding the relevant file.

**Automated checks**: Are there checks that could have caught errors the build agent
made? Read the repo's existing lint/test scripts first — a check that exists but isn't
wired into factory/checks.sh is the finding, not a reinvention.
A repo with no checks.sh content at all is itself a finding.
_Signal_: build agent made a mistake an automated check could have caught.

**Coding standards**: Should the review-code agent get a new rule? Should an existing
rule be clarified or removed?
Classify first: a **mechanical** violation (banned pattern, import shape, naming rule)
gets a deterministic check added to factory/checks.sh or CODING_STANDARDS.md.
Reserve AGENTS.md for genuine **judgement calls** (cross-file consistency, style that
no linter can enforce).
_Signal_: reviewer found a violation the build agent repeated across commits.

**Spec quality**: Was the spec ambiguous in a way the spec agent could fix with a
better template or rule? Did the builder misinterpret a spec section?
_Signal_: reviewer found spec gaps or build agent wrote a "Rescoped: yes" intake.

**Scope creep pattern**: Did the build agent add unrequested behaviour? Is there an
instruction that should be added to factory-build skill or AGENTS.md to prevent it?
_Signal_: Spec axis of review-code had scope-creep findings.

**Checks timeout**: Did factory/checks.sh time out? Should checks_timeout_seconds in
factory/config.json be raised, or should the checks script be faster?

## Output

Present your candidates to the user ordered by severity (blocking > recurring > minor).
For each:
- Category name
- What you found (quote the evidence from the job files)
- Specific proposed change: the exact line(s) to add/change in AGENTS.md, checks.sh,
  or CODING_STANDARDS.md — not "consider adding", but the actual text

Do NOT apply any change. Present the candidates and wait for the user to approve each
one before modifying any file.
