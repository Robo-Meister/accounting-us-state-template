# accounting-us-state-template

Starter skeleton for creating a new U.S. state package without improvisation.

## How to use
1. Copy this folder to `apps/accounting-us-state-<state-code-lowercase>`.
2. Replace placeholders in all `*.template.*` files.
3. Rename templates to runtime files:
   - `manifest.template.json` -> `manifest.json`
   - `metadata.template.json` -> `metadata.json`
   - `checklist.template.json` -> `checklist.json`
   - `reminders-tasks.template.json` -> `reminders-tasks.json`
   - `notes.template.md` -> `notes.md`
   - `TODO.template.md` -> `TODO.md`
4. Ensure dependency chain is preserved (`accounting-us-base` -> `accounting-us-federal` -> state pack).

## Required sections (ACC-US-26)
- Manifest
- Metadata
- Checklist
- Reminders/tasks
- State-specific notes
- TODO markers

Do not publish or demo a new state pack until all required sections are non-empty.
