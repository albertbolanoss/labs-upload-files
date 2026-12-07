# Guidelines: turning an idea into a vision

Present this to the user in their language, briefly.

## What SDD asks of you here

In Spec-Driven Development you decide in writing before anyone builds. VISION.md is the first document and the only one you write alone: it captures **what** must exist and **why**. The **how** (stack, architecture, phases) comes afterwards, from it, in `/create-constitution` and `/feature-spec`.

A good vision lets someone who has never heard of the project explain who has the problem, what changes when it is solved, and how you'll know. A bad one describes a system.

## What goes in

- A **problem** that exists today, described without your product.
- **Who** has it, by role, and who else is affected.
- The **outcome**: what is different when it exists.
- **Capabilities**: what each actor can do or gets, one per line.
- **Success criteria** you could check from the outside.
- **Constraints** imposed from outside, each with its source.
- **Non-goals**: what it won't do.

## What stays out

| If you write... | It is... | It goes to |
|-----------------|----------|------------|
| A language, framework, cloud, database, library, protocol, endpoint | how | `tech-stack.md` |
| "A module / service / queue that..." | design | `tech-stack.md` / feature spec |
| Phases, sprints, estimates, versions | plan | `roadmap.md` |
| "Fast", "secure", "scalable", "easy" alone | a wish | a measurable success criterion |
| "Users" | nobody in particular | a named role |

Exception: a technology **imposed from outside** (a regulation, a contract, an existing system you must fit into) is a constraint. Write it with its source.

## How to go from idea to vision

1. Write the problem first, and don't name your product in it.
2. Name the people. If it could be anyone, it is no one.
3. For each thing the product does, ask "who can now do what?" and write that.
4. For each capability, ask "how would I check it works without opening the code?"
5. Write what it won't do. If you can't think of anything, the scope has no edges yet.
6. Read it once more hunting for technology names, adjectives and "should". Then ask for a review.

## The eight sections

Problem · Who it is for · Desired outcome · What users must be able to do · How we will know it works · Constraints · Non-goals · Open questions.

Aim for one or two pages. Unknowns are fine as `TBD: <what is undecided>`; invented answers are not.

## Think first, write later

Before you touch the template, spend a few minutes on these questions, on paper or out loud. If you can't answer the first three, the vision isn't ready to be written yet. Go and talk to the people who have the problem.

1. **Who is having a bad day today, and why?** Picture one real person in one real situation. What were they trying to do, what went wrong, and what did it cost them (time, money, risk, rework)?
2. **What do they do about it now?** A workaround, a manual check, a spreadsheet, a different tool, or nothing. Your product competes with that.
3. **If this works perfectly, what changes for that person?** Answer in one sentence, without naming features.
4. **What would convince a sceptic that it works?** Something you could see, count or test from the outside.
5. **What is out of your hands?** Laws, contracts, existing systems, budget or dates that someone else sets.
6. **What will people ask for that you will say no to?** That answer gives your scope its edges.

Start with the problem and the person. Don't start with the product: the solution you have in mind is the last thing to write down, and the vision almost never names it.

## The template at a glance

Print this table when the vision is missing or empty, so the user knows what each section asks for before they open the file.

| # | Section | What you define | Questions that help | Format | Bad / good |
|---|---------|-----------------|---------------------|--------|------------|
| 1 | **Problem** | The pain that exists today, without your product | What goes wrong, for whom? What does it cost? How do they cope now? | 2-5 sentences | Bad: "There is no tool that does X." Good: "<Role> loses <cost> every time <situation>, and today they <workaround>." |
| 2 | **Who it is for** | The roles that have the problem or are affected by it | Who suffers it (a role, not "users")? Who else is affected or must approve? Who wins if they disagree? | `- **<role>** (primary): <situation and need>` | Bad: "Users." Good: "**Support agent** (primary): …" |
| 3 | **Desired outcome** | What is different for the primary actor | When it exists and works, what changes? Why is it worth building? | 1-2 sentences | Bad: "A modern, scalable platform." Good: "<Role> can <result> without <today's pain>." |
| 4 | **What users must be able to do** | Capabilities, one per line, including failure cases | What must each actor be able to do, or be protected from? What do they see when something goes wrong? | `- <Actor> can <observable result> so that <benefit>.` | Bad: "The system exposes an endpoint…" Good: "<Actor> can <action> and is told why when it is refused." |
| 5 | **How we will know it works** | Success criteria you can check from the outside | How would you check each capability without opening the code? Which number matters? | One bullet per check; unknown number → `TBD: <what is measured>` | Bad: "It is fast and secure." Good: "<Result> happens in under <N> for <M>% of cases." |
| 6 | **Constraints** | What is imposed from outside, with its source | Which regulation, contract, existing system, budget or deadline applies? Who imposes it? | `- <constraint>. Source: <who>.` or "None known." | Bad: "We'll use <framework>." Good: "<Rule>. Source: <regulation / client contract>." |
| 7 | **Non-goals** | What it will not do (at least one) | What will people expect that it won't do? What is someone else's job? | `- <what it won't do> (<why / later>)` | Bad: (empty). Good: "It does not <X> (that is <other team>'s job)." |
| 8 | **Open questions** | Every TBD and every unknown | What can't you answer yet? | Bullets; delete the section if empty | Good: "TBD: maximum <limit>. Depends on <who/what>." |

Final check before you ask for a review: look for technology names, lone adjectives ("secure", "fast", "easy") and "should". Each one is either a how or a wish. Remove it, or turn it into something measurable.
