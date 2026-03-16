---
name: "OPSX: Continue"
description: Continue working on a change - create the next artifact
category: Workflow
tags: [workflow, artifacts, experimental]
---

**Input**: Optional change name. If omitted, infer or prompt.

**Steps**

1. **Select change** -- provided name, infer from context, auto-select if only one, or prompt.

2. **Check status**: `openspec status --change "<name>" --json`

3. **Find next artifact** with status `ready`.
   - If none ready: show status and suggest next steps.
   - If all done: suggest `/opsx:apply`.

4. **Get instructions**: `openspec instructions <artifact-id> --change "<name>" --json`
   - Parse: `context` + `rules` = constraints, `template` = structure, `outputPath`, `dependencies`

5. **Read dependencies** for context.

6. **Create the artifact** at `outputPath` using `template` as structure.
   - If user input needed: AskUserQuestion.

7. **Show updated status**: `openspec status --change "<name>"`

**Output**: Artifact created, updated status, next steps.

**Guardrails**
- `context` and `rules` are constraints for YOU, not content for files
- One artifact per invocation
- Verify file exists after writing
