# Give this knowledge to Antigravity

Repository: https://github.com/jinhame7/awesome-reverse-engineering-2026

This repo is already in Antigravity's native format:

- `AGENTS.md` — always-on standing rules (prime directives, workflow,
  reporting, shorthand commands). Antigravity reads root `AGENTS.md`
  automatically in a workspace.
- `.agents/skills/reverse-engineering/SKILL.md` — the reverse-engineering
  skill Antigravity loads when a task matches its description.
- `.agents/skills/reverse-engineering/references/toolchain-2026.md` — the
  verified 2026 toolchain the skill consults.
- `README.md` — the same toolchain list for humans.

## Option A — per project (recommended)

1. Clone the repo, or copy `AGENTS.md` and the `.agents/` folder into the
   root of the project folder you open in Antigravity.
2. Open that folder as the Antigravity workspace/project.
3. Check Project → Customizations: the rules and the `reverse-engineering`
   skill should be listed as loaded.
4. Paste the starter prompt below once, then give tasks normally.

## Option B — global, every project

1. Merge `AGENTS.md` into `~/.gemini/AGENTS.md` (do not blindly overwrite an
   existing file; append or merge so you keep your other global rules).
2. Copy `.agents/skills/reverse-engineering/` to
   `~/.gemini/config/skills/reverse-engineering/`
   (Antigravity also scans `~/.agents/skills/` globally).
3. Restart Antigravity and check Customizations shows the skill.

## Starter prompt to paste into Antigravity

```text
Read AGENTS.md and the reverse-engineering skill in .agents/skills/ in this
workspace, plus references/toolchain-2026.md. These are your standing rules
and toolchain knowledge for all my reverse-engineering work, always: no
invented app data, honest verified-vs-assumed status, preserve originals,
fingerprint first, finish autonomously without handing small blockers back
to me, and report RESULT / EVIDENCE / DELIVERABLE / REMAINING BLOCKER.
Confirm in one short message what you loaded, then wait for my task.
```

After that, just give the task, for example:
`/triage this APK`, `/patch ...`, `/rebuild`, `/verify`, `/handoff`.
