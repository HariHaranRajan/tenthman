<div align="center">

# Tenth Man

**A code review skill for AI coding agents.**

*"When nine people agree, the tenth must argue the opposite."*

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-d97757)
![Codex](https://img.shields.io/badge/Codex-skill-111111)
![Cursor](https://img.shields.io/badge/Cursor-skill-555555)

</div>

---

Six reviewers look at your change from six different angles. Then a skeptic, the tenth man, tries to **disprove every finding**. Only the findings that survive reach you, ranked by severity.

- **Read-only.** It never edits, commits or pushes.
- **Evidence first.** Every finding has a `file:line`, a failure scenario and proof from the code.
- **Re-review.** A second round checks which earlier issues are really fixed.

## How it works

```mermaid
flowchart LR
    D[Your change] --> M[Context map]
    M --> A[A · Security]
    M --> B[B · Spec]
    M --> C[C · Errors]
    M --> P[D · Performance]
    M --> E[E · Simplicity]
    M --> G[G · Cross-check]
    A & B & C & P & E & G --> V{{Tenth man<br/>tries to disprove each}}
    V -->|survives| R[Ranked report]
    V -->|refuted| X[Dropped]
```

| Lens | Looks for |
|---|---|
| **A · Security** | Access control, tokens and secrets, input validation |
| **B · Spec** | Gaps against the feature doc and external specs, read online |
| **C · Errors** | Failures reported as success, data loss |
| **D · Performance** | Heavy work on the request thread, calls per request, multi-server safety, leaks |
| **E · Simplicity** | Dead or duplicate code, via `ponytail-review` |
| **G · Cross-check** | An independent full review with no focus area |

## Install

Install the [prerequisite](#prerequisite-ponytail-review) as well.

<details open>
<summary><b>Claude Code</b></summary>

<br>

Send these as **two separate prompts**:

```
/plugin marketplace add HariHaranRajan/tenthman
```

```
/plugin install tenthman@tenthman
```

</details>

<details>
<summary><b>Codex</b> (CLI, IDE extension and app)</summary>

<br>

Codex reads skills from `~/.agents/skills/`:

```bash
rm -rf /tmp/tenthman
git clone --depth 1 https://github.com/HariHaranRajan/tenthman /tmp/tenthman
mkdir -p ~/.agents/skills
cp -R /tmp/tenthman/skills/tenthman-review ~/.agents/skills/
```

For one repo only, copy the folder into `<repo>/.agents/skills/` instead.

</details>

<details>
<summary><b>Cursor</b></summary>

<br>

Cursor reads skills from `~/.cursor/skills/`:

```bash
rm -rf /tmp/tenthman
git clone --depth 1 https://github.com/HariHaranRajan/tenthman /tmp/tenthman
mkdir -p ~/.cursor/skills
cp -R /tmp/tenthman/skills/tenthman-review ~/.cursor/skills/
```

For one repo only, copy the folder into `<repo>/.cursor/skills/` instead.

</details>

<details>
<summary><b>Any other agent</b></summary>

<br>

Copy `skills/tenthman-review/` into the agent's skills folder, or tell the agent:

> Follow `<path>/skills/tenthman-review/SKILL.md`.

</details>

### Prerequisite: ponytail-review

Lens E uses the `ponytail-review` skill from [ponytail](https://github.com/DietrichGebert/ponytail).

<details open>
<summary><b>Claude Code</b></summary>

<br>

```
/plugin marketplace add DietrichGebert/ponytail
```

```
/plugin install ponytail@ponytail
```

</details>

<details>
<summary><b>Codex and Cursor</b></summary>

<br>

This copies only the review skill and skips ponytail's always-on mode:

```bash
rm -rf /tmp/ponytail
git clone --depth 1 https://github.com/DietrichGebert/ponytail /tmp/ponytail
mkdir -p ~/.agents/skills ~/.cursor/skills
cp -R /tmp/ponytail/skills/ponytail-review ~/.agents/skills/
cp -R /tmp/ponytail/skills/ponytail-review ~/.cursor/skills/
```

</details>

### Check the install

Restart the agent. Quit Cursor fully and open it again. Then:

| Agent | How to check |
|---|---|
| Claude Code | Type `/` and look for `tenthman:tenthman-review` |
| Codex | Type `$` and look for `tenthman-review` |
| Cursor | Type `/` in Agent chat, or open **Customize → Skills** |

### Update

- **Claude Code:** `/plugin marketplace update tenthman`
- **Codex and Cursor:** run the install commands again. They replace the old copy.

## Use

Ask in plain words:

```text
Review branch feature-x against main with tenthman-review. Spec: docs/feature-x.md
```

After the author pushes fixes:

```text
Re-review feature-x with tenthman-review. Previous review: review-round1.md
```

You get one comment that you can paste into the MR or PR. Findings are grouped by topic and numbered, and each one has a severity, `file:line` links, the issue and the fix.

## Credits

Lens E adapts the lean checklist of [ponytail-review](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert (MIT).

## License

[MIT](LICENSE)
