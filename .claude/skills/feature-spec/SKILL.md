---
name: feature-spec
description: Scaffold the spec for the next unstarted phase in specs/roadmap.md. Reads the constitution (mission, tech-stack, roadmap), asks three grouped questions, writes specs/YYYY-MM-DD-<feature>/requirements.md, plan.md and validation.md on a new branch, then commits, pushes and opens a draft PR gated on GitHub Actions CI. Use only when the user calls it directly.
disable-model-invocation: true
---

# Feature Spec

Turn the next unstarted roadmap phase into a reviewable spec on its own branch and draft PR:

| File | Purpose |
|------|---------|
| `specs/YYYY-MM-DD-<feature>/requirements.md` | What the phase delivers and why: user stories, acceptance criteria, in and out of scope |
| `specs/YYYY-MM-DD-<feature>/plan.md` | How it gets built: ordered tasks, each feature task paired with a test task |
| `specs/YYYY-MM-DD-<feature>/validation.md` | How we prove it's done: test matrix, CI checks, manual checks, exit criteria |

## Ground rules

- **The constitution is the source of truth.** `specs/mission.md`, `specs/tech-stack.md` and `specs/roadmap.md`, plus the user's answers in this session. Never invent requirements, technologies or acceptance criteria. If something is undecided, write `TBD` with a one-line note.
- **Ask before writing.** Make exactly one AskUserQuestion call with exactly three questions (scope, key decisions, validation) before creating any file or branch.
- **Every feature task has a test task.** No exceptions in `plan.md`.
- **Never commit to `main`.** All work goes on a new branch and into a **draft** PR.
- **Stay within one phase.** Don't spec, implement or tick off work from other phases. Don't write application code.

## Step 1: Read the constitution

1. Read `specs/mission.md`, `specs/tech-stack.md` and `specs/roadmap.md` in full. If any is missing, stop and tell the user to run `/create-constitution` first.
2. From `tech-stack.md`, note: stack, testing tools, CI pipeline and triggers, branch naming, base branch (default `main`), PR rules.

## Step 2: Find the next unstarted phase

Walk the phases in `roadmap.md` in order. A phase is **unstarted** when all of these hold:

- None of its deliverables are checked (`- [x]`).
- No `specs/*-<feature>/` folder exists for it (run `ls specs/`).
- No local or remote branch exists for it (`git branch -a`).

Pick the first unstarted phase. If every phase is started or done, stop and say so. If an earlier phase is started but unfinished, tell the user which one, then continue with the next unstarted phase.

Derive `<feature>` as a short kebab-case slug of the phase title (for example `Phase 2: Record feedstock intake` → `record-feedstock-intake`). Use today's date for `YYYY-MM-DD`.

## Step 3: Ask three grouped questions

Draft the spec in your head first, then make **one** AskUserQuestion call with **exactly three** questions. Each question must stand alone: name the phase and quote what you took from the roadmap in the question text.

1. **Scope** (header `Scope`): the phase goal and deliverables from the roadmap. Options such as: accept as written / trim to a thinner slice (name what you'd cut) / add something the roadmap implies (name it). Mention what you'll list as out of scope.
2. **Key decisions** (header `Decisions`): the one or two most consequential open choices for this phase that the constitution doesn't settle (data model shape, UI pattern, library, API boundary). Offer concrete options, recommended one first with `(Recommended)`.
3. **Validation** (header `Validation`): how the phase is proved done. Offer the test levels the tech stack supports (unit, integration, E2E), which CI checks must pass, and whether manual checks (for example mobile viewport) are needed. Use `multiSelect: true`.

Don't ask follow-ups. Anything the answers leave open becomes `TBD` in the spec.

## Step 4: Create the branch

1. Run `git status`. If the working tree has uncommitted changes unrelated to this skill, stop and ask the user how to proceed.
2. Fetch and branch from the base branch in `tech-stack.md` (default `main`):
   ```bash
   git fetch origin
   git switch -c <branch> origin/<base>
   ```
   Name the branch per `tech-stack.md`; if it sets no convention, use `feature/<feature>`.
   If the repo has no remote or no commits yet, stop and tell the user; this skill needs a GitHub remote.

## Step 5: Write the three files

Create `specs/YYYY-MM-DD-<feature>/` and write:

### requirements.md

```markdown
# <Phase title>: Requirements

Roadmap: Phase <N> in `specs/roadmap.md`
Mission link: <which mission goal or user this serves>

## Goal
<one or two sentences>

## User stories
- As a <user from mission.md>, I want <capability> so that <benefit>.

## Acceptance criteria
- [ ] AC1: <observable, testable outcome>
- [ ] AC2: ...

## Key decisions
- <decision>: <choice> (<why, or "user decision">)

## In scope
- ...

## Out of scope
- ...

## Open questions
- TBD: ...
```

### plan.md

Break the work into small ordered tasks. **Every feature task `F<n>` is immediately followed by its test task `T<n>`**, which names the test level and the acceptance criteria it covers. Setup or chore tasks that change behaviour get a test task too; pure docs tasks don't.

```markdown
# <Phase title>: Plan

Branch: `<branch>` → PR to `<base>`
Stack: <from tech-stack.md>

## Tasks
- [ ] F1: <feature task>
  - [ ] T1: <test task>: <unit|integration|e2e> test covering AC1 with <tool>
- [ ] F2: ...
  - [ ] T2: ...

## Dependencies and order
- ...

## Risks
- ...
```

### validation.md

```markdown
# <Phase title>: Validation

## Test matrix
| Acceptance criterion | Test task | Level | Tool |
|----------------------|-----------|-------|------|
| AC1 | T1 | unit | <tool> |

## CI gates (GitHub Actions)
The PR stays draft until all of these pass:
- [ ] <workflow / job name>: <what it runs>

## Manual checks
- [ ] ...

## Definition of done
- All acceptance criteria met and covered by passing tests
- CI green on the PR
- Review per `tech-stack.md`
- Phase <N> deliverables checked off in `specs/roadmap.md` when the implementation PR merges
```

### Check the pairing before committing

Re-read `plan.md` and confirm:
- every `F<n>` has a `T<n>` directly beneath it,
- every acceptance criterion in `requirements.md` appears in the `validation.md` test matrix,
- every test task in the matrix exists in `plan.md`.

Fix any gap before going on.

## Step 6: Commit, push, open the draft PR

1. Commit only the new spec folder:
   ```bash
   git add specs/YYYY-MM-DD-<feature>/
   git commit -m "docs(spec): add spec for phase <N> <feature>"
   git push -u origin <branch>
   ```
2. Check the CI gate:
   - List `.github/workflows/` on the branch. If there are no workflows, still open the PR, but tell the user CI is not set up (unless this phase is the one that sets it up), so nothing gates the PR yet.
   - If `gh` can read it, check that `<base>` requires status checks: `gh api repos/{owner}/{repo}/branches/<base>/protection --jq '.required_status_checks.contexts'`. If it doesn't, or the call fails, tell the user so they can turn on branch protection. Don't change repository settings yourself.
3. Open the PR as a draft:
   ```bash
   gh pr create --draft --base <base> --head <branch> \
     --title "spec: Phase <N> <phase title>" \
     --body-file <body file>
   ```
   The body: one-line summary, links to the three files, the acceptance criteria list, the CI gates from `validation.md`, and a note that the PR stays draft until CI passes and the spec is reviewed.
4. Run `gh pr checks <pr> --watch` and report the result. Don't mark the PR ready and never merge it.

## Step 7: Wrap up

Tell the user:
- the phase specced, the branch, and the PR URL,
- the CI check results (or that no workflows exist / no required checks are set),
- every `TBD` left in the three files.
