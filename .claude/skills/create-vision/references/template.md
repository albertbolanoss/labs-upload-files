# VISION.md template

The sections, the questions for each (used in the guided interview), and the skeleton to create when the user writes it themselves. Translate headings, questions and hints to the user's language.

The section names line up with `specs/mission.md`, which `/create-constitution` writes from this file: Problem → Problems we solve, Who it is for → Target users, Desired outcome → Purpose, How we will know it works → Success criteria, Non-goals → Non-goals. Capabilities become the v1 scope in the roadmap; constraints feed the tech stack.

## Questions per section

1. **Problem**: What goes wrong today, and for whom, without mentioning your product? What does it cost them? How do they cope today?
2. **Who it is for**: Who has the problem (a role, not "users")? Who else is affected or must approve? Who wins if they disagree?
3. **Desired outcome**: When it exists and works, what is different for the primary actor? Why is it worth building, in one sentence?
4. **What users must be able to do**: What must each actor be able to do or be protected from? One at a time. What should they see or get when something goes wrong?
5. **How we will know it works**: How would you check each capability from the outside? Which number matters (a limit, a time, a rate)? If unknown, what would you measure?
6. **Constraints**: What is imposed from outside (regulation, contract, existing system, budget, hard deadline)? Who imposes each one?
7. **Non-goals**: What will people expect it to do that it won't? What is someone else's job?
8. **Open questions**: What can't you answer yet?

## Skeleton

Create the file with exactly this (translated). The hint comments must be deleted as each section is filled; the review flags any left.

```markdown
# Vision: <project name>

## Problem
<!-- HINT: 2-5 sentences. The pain that exists today, who suffers it, what it costs, how they cope now. Do not mention your product. -->

## Who it is for
<!-- HINT: one bullet per role. "- **<role>** (primary): <their situation and need>". Never just "users". -->

## Desired outcome
<!-- HINT: 1-2 sentences. What is different for the primary actor once this exists. -->

## What users must be able to do
<!-- HINT: one capability per bullet. "- <Actor> can <observable action or result> so that <benefit>." Include what happens when things go wrong. No technologies. -->

## How we will know it works
<!-- HINT: one bullet per check you could do from the outside. Unknown numbers: "TBD: <what is measured>". Every capability needs at least one. -->

## Constraints
<!-- HINT: only what is imposed from outside. "- <constraint>. Source: <who or what imposes it>." Write "None known." if none. -->

## Non-goals
<!-- HINT: at least one. "- <what it will not do> (<why, or 'later'>)." -->

## Open questions
<!-- HINT: every TBD and anything you can't answer yet. Delete the section if empty. -->
```
