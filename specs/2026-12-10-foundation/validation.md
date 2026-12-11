# Phase 0: Foundation: Validation

## Test matrix

| Acceptance criterion | Test task | Level | Tool |
|----------------------|-----------|-------|------|
| AC1 | T1 | unit | Vitest |
| AC2 | T1 | unit | Vitest |
| AC3 | T2 | unit | Vitest |
| AC4 | T3 | TBD | TBD |
| AC5 | T4 | TBD | TBD |
| AC6 | T5 | TBD | TBD |
| AC7 | T5 | TBD | TBD |
| AC8 | T1, T6 | unit | Vitest |
| AC9 | T6 | unit | Vitest |
| AC10 | T7 | unit | Vitest |

Vitest unit tests are the only test level selected for this spec. AC4 to AC7 depend on GitHub
Actions, repository settings and npmjs.com, which unit tests can't reach, so how they are shown is
TBD (see Open questions in `requirements.md`).

## CI gates (GitHub Actions)

The implementation adds this workflow (F3), so these checks first run on the PR that implements this
phase; `tech-stack.md` › CI/CD requires them on every pull request to `main`. That PR stays draft
until all of these pass:

- [ ] `lint-format`: ESLint and the Prettier check
- [ ] `typecheck-build`: `tsc --noEmit` and the plain `tsc` package build
- [ ] `test`: Vitest unit tests with v8 coverage, failing below 90% line or branch coverage on
      `src/`
- [ ] `audit`: dependency vulnerability audit (severity threshold TBD)

## Manual checks

None selected for this spec (the validation answer was unit tests only).

- [ ] TBD: how to show AC4 to AC7 (see Open questions in `requirements.md`)

## Definition of done

- All acceptance criteria met and covered by passing tests (AC4 to AC7 need their verification
  settled first)
- CI green on the PR
- Review per `tech-stack.md`: one approving review (approver TBD)
- D1 done: `tech-stack.md`, `roadmap.md` and their Spanish mirrors record this phase's decisions
- Phase 0 deliverables checked off in `specs/roadmap.md` when the implementation PR merges
