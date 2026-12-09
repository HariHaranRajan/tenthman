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

**Codex** (CLI, IDE extension and app). Codex reads skills from `~/.agents/skills/`:

```bash
rm -rf /tmp/tenthman && git clone --depth 1 https://github.com/HariHaranRajan/tenthman /tmp/tenthman && mkdir -p ~/.agents/skills && cp -R /tmp/tenthman/skills/tenthman-review ~/.agents/skills/
```

**Cursor.** Cursor reads skills from `~/.cursor/skills/`:

```bash
rm -rf /tmp/tenthman && git clone --depth 1 https://github.com/HariHaranRajan/tenthman /tmp/tenthman && mkdir -p ~/.cursor/skills && cp -R /tmp/tenthman/skills/tenthman-review ~/.cursor/skills/
```

For one repo only, copy the folder into `<repo>/.agents/skills/` (Codex) or `<repo>/.cursor/skills/` (Cursor) instead.

**Any other agent:** copy `skills/tenthman-review/` into the agent's skills folder, or tell the agent "Follow `<path>/SKILL.md`".

### Prerequisite: ponytail-review

Lens E uses the `ponytail-review` skill from [ponytail](https://github.com/DietrichGebert/ponytail).

Claude Code (two separate prompts):

```
/plugin marketplace add DietrichGebert/ponytail
```

```
/plugin install ponytail@ponytail
```

Codex or Cursor: copy only the review skill. This skips ponytail's always-on mode.

```bash
rm -rf /tmp/ponytail && git clone --depth 1 https://github.com/DietrichGebert/ponytail /tmp/ponytail && mkdir -p ~/.agents/skills ~/.cursor/skills && cp -R /tmp/ponytail/skills/ponytail-review ~/.agents/skills/ && cp -R /tmp/ponytail/skills/ponytail-review ~/.cursor/skills/
```

### Check the install

Restart the agent (fully quit Cursor and open it again), then:

- **Codex:** type `$` and look for `tenthman-review`, or ask "Which skills do you have?"
- **Cursor:** open Agent chat, type `/`, and look for `tenthman-review`, or check Customize → Skills.

### Update

Run the same commands again. They overwrite the old copy.

## Use

> Review branch `feature-x` against `main` with tenthman-review. Spec: `docs/feature-x.md`.

Second round:

> Re-review `feature-x` with tenthman-review. Previous review: `review-round1.md`.

## Credits

Lens E adapts the lean checklist of [ponytail-review](https://github.com/DietrichGebert/ponytail) (MIT).

## License

MIT
