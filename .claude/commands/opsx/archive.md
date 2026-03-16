---
name: "OPSX: Archive"
description: Archive a completed change
category: Workflow
tags: [workflow, artifacts]
---

**Input**: Optional change name. If omitted, prompt.

**Steps**

1. **Select change** -- prompt if not provided.

2. **Verify completeness**:
   ```bash
   openspec status --change "<name>" --json
   ```
   - All tasks should be `[x]`
   - Warn if incomplete tasks remain

3. **Archive**:
   ```bash
   openspec archive "<name>"
   ```

4. **Show result**: Archived location, files moved.

**Guardrails**
- Warn before archiving if tasks are incomplete
- Never delete -- only move to archive/
