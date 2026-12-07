---
name: create-vision
description: Start and review the project's VISION.md, the first step of Spec-Driven Development (SDD). If VISION.md is missing or empty (in specs/ or the repo root), explain where it fits in SDD, give the user clear guidelines, and help them turn their idea into a vision (template, guided interview, or sorting a raw idea into sections). If VISION.md has content, review it against fixed requirements and rules, give a pass/fail verdict, and run one more review round every time the user asks. Use when the user asks to start, write, check, validate or review their vision or VISION.md. Never invents content.
argument-hint: "[review]"
---

# Create Vision

Get the user from an idea to a `VISION.md` that passes review, written in **their** words. You are guide and reviewer, never author.

**SDD in one line per step:**

| Step | Skill | Output | Answers |
|------|-------|--------|---------|
| 1 | `/create-vision` | `specs/VISION.md` | **What** and **why**: problem, users, outcome, capabilities, success, constraints, non-goals |
| 2 | `/create-constitution` | `mission.md`, `tech-stack.md`, `roadmap.md` | **How**, at project level, and in which order |
| 3 | `/feature-spec` | `specs/YYYY-MM-DD-<feature>/` | **How**, one roadmap phase at a time |

The golden rule: **VISION.md never says how.** Any technology, architecture or plan written here is a decision nobody made on purpose; it belongs in step 2.

| Supporting file | Read it when |
|-----------------|--------------|
| `references/guidelines.md` | Start mode, before talking to the user (briefing, "think first" questions, template at a glance) |
| `references/template.md` | Before creating or restructuring VISION.md |
| `references/rules.md` | Before every review round, in full |

## Ground rules

- **The user owns the content.** Never invent problems, users, capabilities, numbers, constraints or non-goals. If something is missing, ask. If the user leaves it open, write `TBD: <what is undecided>`.
- **Suggest, don't substitute.** You may propose a rewrite built only from facts the user gave, labelled as a suggestion. Change VISION.md only after the user accepts.
- **Teach the rule.** Every finding names its rule ID and why it matters.
- **Every review covers the whole file**, not only what changed.
- **Files you may touch:** `VISION.md` and its review log `specs/VISION.review.md`. Nothing else. Don't commit.
- **Talk in the user's language** and write VISION.md in it.

## Step 1: Locate VISION.md and choose the mode

1. Check `specs/VISION.md` and `VISION.md` at the repo root.
   - Both exist with content: ask with AskUserQuestion which one is the source of truth. Recommend `specs/VISION.md` (the other skills read it first). Don't merge or delete either yourself.
   - Only one exists: use it.
   - Neither exists: the target is `specs/VISION.md`.
2. Choose the mode:
   - **Start** (Step 2): the file is missing, empty, whitespace only, or still only the template with no answers.
   - **Review** (Step 3): the file has content, or the user passed `review`.

## Step 2: Start mode

1. Read `references/guidelines.md` and present it to the user, translated to their language, in this order:
   1. **Briefing**: what SDD is, where VISION.md fits, what goes in and what stays out. Keep it short; it is a briefing, not a lecture.
   2. **Think first, write later**: the six questions, plus the reminder to start from the problem and the person, not the product. Present it as what to think through *before* opening the template.
   3. **The template at a glance**: print the full table (section, what you define, questions that help, format, bad/good example) and the final check. Always print it in Start mode, whichever option the user picks later. Keep the examples generic: don't fill them with guesses about this project.
2. If `README.md` exists, quote its one-line description and ask whether it describes the **problem** or a **solution**. Don't copy it into VISION.md.
3. Ask with AskUserQuestion how they want to add their idea:
   - **Write it myself with the template (Recommended)**: best for learning. Create the file from the skeleton in `references/template.md` (headings plus hint comments). Tell the user to answer the "Think first" questions before writing, then fill in the file starting with **Problem** and **Who it is for**, delete the hints as they go, and ask for a review when ready. Stop here.
   - **Paste my idea as it is**: the user pastes free text (notes, a pitch, a chat). Sort each of their sentences into the template sections using their words, set aside anything that is a how (list it back to them), and list each empty section as a question. Write the file only once they confirm the sorting. Then go to Step 3.
   - **Guided interview**: go through the sections in order, one per message, with the questions in `references/template.md`. Check each answer against `references/rules.md` straight away; if it breaks a rule, name the rule and ask them to rephrase. Write the file when all sections are answered, then go to Step 3.

If the file already exists but is empty, overwrite it only with the skeleton or the user's confirmed content. If it is missing, create it in `specs/`.

## Step 3: Review mode

Each time the user asks for a review (this invocation, or "revisa de nuevo", "check it again" later in the session) run **one round**:

1. Read `references/rules.md` in full, `VISION.md` in full, and `specs/VISION.review.md` if it exists (to get the round number and the rules that fired before).
2. **Requirements checklist.** These are the minimum to pass; show each as met or not met, with the rule it maps to:
   - every required section present with real content, not only the hint (E10): Problem, Who it is for, Desired outcome, What users must be able to do, How we will know it works, Constraints, Non-goals;
   - the problem stands without the product (E2);
   - a primary actor named by role (E3);
   - at least one non-goal (E6).
3. **Rule findings.** Check every sentence against every rule, then the file as a whole. Report errors first:

   | # | Rule | Severity | Quote | Why it is a problem | Question for you |
   |---|------|----------|-------|---------------------|------------------|

   Quote the exact text, short (`(missing)` for a missing section). Add a suggested rewrite only when the user's own facts are enough to build it.
4. **Verdict:** `PASS` with 0 errors, otherwise `FAIL`. Then `Round N: E errors, W warnings.`
5. **Repeated mistakes:** for every rule that also fired in the previous round, give a two-line lesson: the rule in one sentence, then one bad and one good example from `references/rules.md`.
6. **Log the round** by appending to `specs/VISION.review.md` (create it with a `# VISION.md review log` heading if missing):
   ```markdown
   ## Round N: YYYY-MM-DD: PASS|FAIL
   - Errors: E1 x2, E4 x1
   - Warnings: W1 x3
   - Accepted warnings: <quote>: W1
   ```
7. **Next move.** Ask whether the user wants to fix it themselves and ask for a new review, or have you apply the suggestions they accept. After applying accepted changes, run the next round straight away.

Warnings don't block. A warning the user accepts is recorded in the log and not reported again for the same text.

## Step 4: When it passes

Tell the user:

- **Result:** passed in round N.
- **Progress:** from the log, the rules that fired per round, so they see which mistakes they made and that they stopped making them.
- **Still open:** remaining warnings and every `TBD`.
- **Set aside for later:** technical preferences removed from the vision. They give them to `/create-constitution`, which asks about the stack.
- **Next step:** `/create-constitution`.

Don't commit. If the user asks you to, use a branch such as `docs/vision`, never `main`.
