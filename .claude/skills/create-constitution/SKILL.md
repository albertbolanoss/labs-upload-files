---
name: create-constitution
description: Bootstrap a project's constitution (specs/mission.md, specs/tech-stack.md, specs/roadmap.md) seeded from VISION.md. Together these three files are the constitution; there is no separate CONSTITUTION.md. Use only when the user calls it directly.
disable-model-invocation: true
---

# Create Constitution

Write the project's constitution as three files in `specs/`:

| File | Purpose |
|------|---------|
| `specs/mission.md` | Why the project exists, who it serves, what success looks like, and what is out of scope |
| `specs/tech-stack.md` | Languages, frameworks, data and infrastructure choices, **testing tools**, **CI/CD**, and the git workflow |
| `specs/roadmap.md` | Small, ordered phases leading up to the first version, including **test and CI/CD setup** and how work moves from branch to merged PR |

These three files **are** the constitution. Never create a `CONSTITUTION.md` or any other summary or index file.

## Ground rules

- **VISION.md is the only source of truth.** Every statement in the three files must come from VISION.md or from an answer the user gave in this session. Never invent goals, users, technologies, dates, metrics, or milestones.
- **Confirm scope with AskUserQuestion before writing each file.** Ask once per file, right before writing it. Don't batch all three files into one confirmation, and don't write a file until its questions are answered.
- **Gaps are questions, not guesses.** If VISION.md is silent or vague on something a file needs, ask. If the user leaves it open, write `TBD` with a one-line note on what is undecided rather than filling it in.
- **Testing and CI/CD are mandatory** in `tech-stack.md` and `roadmap.md`. Ask about them even when VISION.md says nothing.
- **Never commit directly to `main`.** This skill writes files only; it doesn't commit. Record the agreed branch and PR workflow in the constitution, and if the user asks you to commit afterwards, do it on a feature branch per that workflow.

## Step 1: Locate and read VISION.md

1. Look for `specs/VISION.md`, then `VISION.md` at the repo root. If neither exists, stop and tell the user this skill needs a VISION.md to seed from.
2. Read it fully. Make a private list of what it states, and what it leaves open, for each of: mission/purpose, target users, problems solved, success criteria, non-goals, technologies, testing, CI/CD, git workflow, phases/milestones.
3. Check whether any of the three target files already exist. If one does, ask with AskUserQuestion whether to overwrite it, merge into it, or skip it. Never overwrite silently.

## Step 2: mission.md

Use AskUserQuestion to confirm scope. Show what you took from VISION.md in the question text (the question must stand alone) and ask about the gaps. Typical questions:

- Is this mission statement, distilled from VISION.md, right? (options: accept / adjust)
- Who are the primary users? (only if VISION.md is vague or lists several)
- What is out of scope for now? (offer the non-goals VISION.md implies, if any)
- How will success be measured? (only if VISION.md doesn't say)

Then write `specs/mission.md`:

```markdown
# Mission

## Purpose
<one or two sentences>

## Target users
- ...

## Problems we solve
- ...

## Success criteria
- ...

## Non-goals
- ...
```

Leave out any section with neither VISION.md content nor a user answer, or mark it `TBD`, depending on what the user prefers.

## Step 3: tech-stack.md

Use AskUserQuestion to confirm scope. Cover these dimensions, skipping a question only when VISION.md answers it unambiguously (still name the choice in another question so the user can see it):

1. **Core stack:** language(s), frameworks, runtime, data storage, hosting/deployment target.
2. **Testing tools (mandatory):** unit test framework, integration/end-to-end tooling, coverage expectations. Offer the conventional choices for the stack as options.
3. **CI/CD (mandatory):** confirm the default, **GitHub Actions**, by listing "GitHub Actions (Recommended)" first. Also ask what the pipeline runs (for example lint, tests, build, deploy) and on which triggers (push to feature branch, PR to `main`, merge to `main`).
4. **Git workflow (mandatory):** interview the user about branches and pull requests. `main` is protected: no direct commits. Ask about:
   - Branch naming (for example `feature/<short-name>`, `feat/<issue-id>-<slug>`, `fix/...`)
   - What a branch is cut from (`main`, or a `develop` branch)
   - PR requirements: number of reviews, passing CI required, linked spec or issue
   - Merge strategy: squash, merge commit, or rebase
   - Whether branches are deleted after merge

AskUserQuestion takes at most 4 questions per call, so use two or three calls here if needed. Then write `specs/tech-stack.md`:

```markdown
# Tech Stack

## Core
| Layer | Choice | Notes |
|-------|--------|-------|
| Language | ... | ... |
| Framework | ... | ... |
| Data | ... | ... |
| Hosting | ... | ... |

## Testing
- Unit: ...
- Integration / E2E: ...
- Coverage: ...

## CI/CD
- Platform: GitHub Actions
- Pipeline: ...
- Triggers: ...

## Git workflow
- `main` is protected; never commit directly to it.
- Branches: ...
- Pull requests: ...
- Merge strategy: ...
```

## Step 4: roadmap.md

The roadmap covers the road to the **first version** only. Break it into **small phases**, each one ending in the first version's release. Work after the first version goes into a short "Beyond the first version" list with no phases.

What counts as a small phase:
- It delivers one coherent, demonstrable slice of value. Pick a thin vertical slice over a horizontal layer ("user can sign up and log in", not "build the database layer").
- It fits in a handful of feature branches and PRs, not dozens.
- It leaves `main` working and releasable, with tests and CI green.
- It has 2–5 deliverables and clear exit criteria. If a phase needs more, split it.

Before asking, draft the phases yourself from VISION.md: decide what the first version must contain, then slice it into small phases in dependency order. Then use AskUserQuestion to confirm scope:

- **What the first version includes:** the capabilities you took from VISION.md as the minimum for the first version. Ask what to add, cut or defer to after the first version.
- **The phase breakdown:** the drafted phases, in order, with a one-line goal each. Ask whether the order, the slicing and the size are right, or whether any phase should be split or merged.
- **Testing and CI/CD setup (mandatory):** where it sits in the roadmap. Recommend Phase 0 / foundation, before feature work.
- Target dates only if VISION.md mentions timing; otherwise ask whether the roadmap should be undated.

Then write `specs/roadmap.md`:

```markdown
# Roadmap

## How work ships
Each item is built on its own branch per the workflow in tech-stack.md, opened as a pull request to `main`, and merged only after CI passes and review is complete. Nothing is committed directly to `main`.

## First version (v1)
<one or two sentences: what v1 lets users do>

## Phase 0: Foundation
Goal: an empty but releasable project with tests and CI in place.
- [ ] Repository and branch protection on `main`
- [ ] Test framework set up (<tools from tech-stack.md>)
- [ ] CI pipeline on GitHub Actions running <checks>
Exit criteria: CI runs on every PR and blocks the merge when it fails.

## Phase 1: <small slice>
Goal: <one line>
- [ ] <deliverable>
- [ ] <deliverable>
Exit criteria: <observable, testable outcome>

## Phase 2: <small slice>
...

## Phase N: First version release
Goal: v1 shipped.
- [ ] <release hardening, docs, deployment>
- [ ] Tag `v1.0.0`
Exit criteria: <what v1 being done means>

## Beyond the first version
- <deferred items, no phases>
```

## Step 5: Wrap up

1. Tell the user which files were written and list every `TBD` left, so they know what still needs deciding.
2. Don't commit. If the user asks you to, first create a feature branch named per the agreed workflow (for example `docs/constitution`), commit there, and offer to open a PR to `main`. Never commit to `main`.
