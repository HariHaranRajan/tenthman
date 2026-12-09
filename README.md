# Tenth Man

> When nine people agree, the tenth must argue the opposite.

A code review skill for AI coding agents. Six reviewers look at a change from different sides. Then a skeptic tries to disprove every finding. Only the findings that survive reach you.

| Lens | Checks |
|---|---|
| A. Security | Access control, tokens and secrets, input validation |
| B. Spec | Feature doc and external specs, read online |
| C. Errors | Failures reported as success, data loss |
| D. Performance | Work on the request thread, calls per request, multi-server safety, leaks |
| E. Simplicity | Dead or duplicate code (uses `ponytail-review`) |
| G. Cross-check | Independent full review, no focus area |

It only reads code. It supports a second round that checks which earlier issues are fixed.

## Install

**Claude Code** (send as two separate prompts):

```
/plugin marketplace add HariHaranRajan/tenthman
```

```
/plugin install tenthman@tenthman
```

**Codex, Cursor or any other agent:** copy `skills/tenthman-review/SKILL.md` into the agent's skills or rules folder, or tell the agent "Follow `<path>/SKILL.md`".

**Prerequisite:** [ponytail](https://github.com/DietrichGebert/ponytail) for lens E:

```
/plugin marketplace add DietrichGebert/ponytail
```

```
/plugin install ponytail@ponytail
```

Start a new session after you install.

## Use

> Review branch `feature-x` against `main` with tenthman-review. Spec: `docs/feature-x.md`.

Second round:

> Re-review `feature-x` with tenthman-review. Previous review: `review-round1.md`.

## Credits

Lens E adapts the lean checklist of [ponytail-review](https://github.com/DietrichGebert/ponytail) (MIT).

## License

MIT
