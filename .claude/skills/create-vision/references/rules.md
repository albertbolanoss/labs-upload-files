# VISION.md review rules

Check every sentence against every rule. **Errors** block (verdict FAIL). **Warnings** are reported but don't block; the user can accept them.

Examples use a made-up project (a neighbourhood tool-lending service) so they never leak into the user's vision.

---

## Errors

### E1 HOW-LEAK: the vision names a solution
A technology, vendor product, language, framework, protocol, data store, architecture pattern, library, endpoint or route, file layout, algorithm or UI widget, outside Constraints.

Test: *could an engineer meet this sentence with a completely different stack?* If not, it is a how.

- Bad: `Members reserve tools through a React app backed by PostgreSQL.`
- Good: `Members can reserve an available tool for a date range.`
- Ask: "What does this let the actor do? Is this technology imposed from outside, and by whom?"

### E2 NO-PROBLEM: the problem is missing or is a missing solution
The Problem section is absent, or describes the absence of the product instead of a pain.

Test: *does it still read as a problem with every mention of the product deleted?*

- Bad: `There is no app to lend tools between neighbours.`
- Good: `Neighbours buy tools they use once a year. Lending happens over chat groups, items get lost and nobody knows who has what.`
- Ask: "What goes wrong today, for whom, and what does it cost them?"

### E3 VAGUE-ACTOR: no real role
The actor is `users`, `clients`, `people`, `everyone`, `the business` or `the system`.

- Bad: `Users can see the tools.`
- Good: `Members can see which tools are available this week.`
- Ask: "Who exactly? What is their role or situation?"

### E4 UNMEASURABLE: an adjective instead of a check
A success criterion or capability relies on `fast`, `secure`, `reliable`, `scalable`, `easy`, `robust`, `user-friendly`, `efficient`, `modern`, with nothing observable to check. A `TBD` threshold is fine if it says **what** is measured.

- Bad: `The service must be secure and fast.`
- Good: `A member who is not the borrower cannot see the borrower's address.` / `Members get a reservation confirmation within TBD seconds.`
- Ask: "How would you check this from the outside? What would you measure?"

### E5 FEATURE-NOT-OUTCOME: a component instead of a capability
A capability describes a part of the system instead of what an actor can do or gets.

- Bad: `The system has a notification module.`
- Good: `A borrower is reminded the day before a tool is due back.`
- Ask: "Who benefits, and what do they get?"

### E6 NO-NON-GOALS: scope has no edge
Non-goals missing or empty.

- Good: `- Selling or renting tools for money (not our purpose).`
- Ask: "What will people expect this to do that it won't?"

### E7 UNSOURCED-CONSTRAINT: a preference posing as a constraint
A constraint without a source. Without one it is a design preference (and E1 if it names a technology).

- Bad: `Must run on AWS.`
- Good: `Must run on the city council's existing hosting. Source: council IT agreement, 2026.`
- Ask: "Who or what imposes this? What happens if we ignore it?"

### E8 CONTRADICTION: two statements can't both hold
Including a capability that a non-goal excludes.

- Bad: capability `Members can pay a deposit online.` with non-goal `No payments of any kind.`
- Ask: "These two disagree. Which one holds?"

### E9 PLAN-LEAK: the vision carries a plan
Phases, sprints, tasks, estimates, team assignments, release numbers. They belong in `roadmap.md`. A hard external deadline is allowed as a constraint with its source.

- Bad: `Phase 1: login. Phase 2: reservations. Two weeks each.`
- Ask: "This is planning; `/create-constitution` will ask for it. Is there an external deadline behind it?"

### E10 MISSING-SECTION
A required section is missing, or holds only the template hint: Problem, Who it is for, Desired outcome, What users must be able to do, How we will know it works, Constraints (`None known.` is valid), Non-goals.

---

## Warnings

### W1 WEASEL: words that hide a decision
`should`, `maybe`, `ideally`, `etc.`, `and so on`, `support`, `handle`, `manage`, `various`, `some`, `as needed`, `flexible`, `appropriate` (and their equivalents in the user's language, e.g. `debería`, `etc.`, `gestionar`, `manejar`, `soportar`, `varios`, `adecuado`).

- Bad: `Members should be able to manage reservations, etc.`
- Good: `Members can cancel a reservation before it starts.`
- Ask: "Must it, or not? What exactly is in the list?"

### W2 COMPOUND: several capabilities in one bullet
Joined with `and`, `or`, `/`. Split them so each can be checked and planned alone.

### W3 OPEN-TBD
Each `TBD` left. Fine to keep; listed so the user knows.

### W4 TOO-BIG
Over about two pages, capability bullets longer than one sentence, or more than about ten capabilities. Ask whether some belong to a later version or another project.

### W5 UNDEFINED-TERM
An acronym or domain term a newcomer wouldn't know. Ask for a one-line definition or plain words.

### W6 CAPABILITY-WITHOUT-CHECK
A capability no success criterion covers. Ask how they would know it works.

### W7 LEFTOVER-HINT
A `<!-- HINT: ... -->` comment still present in a section that has content. Ask the user to delete it.
