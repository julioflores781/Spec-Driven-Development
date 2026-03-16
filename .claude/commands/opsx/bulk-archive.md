---
name: "OPSX: Bulk Archive"
description: Archive multiple completed changes at once
category: Workflow
tags: [workflow, artifacts]
---

**Input**: Optional list of change names. If omitted, show all and let user select.

**Steps**

1. **List changes**:
   ```bash
   openspec list --json
   ```

2. **Filter completed**: Show only changes where all tasks are done.

3. **Confirm with user**: AskUserQuestion with multiSelect of completed changes.

4. **Archive each**:
   ```bash
   openspec archive "<name>"
   ```

5. **Summary**: List of archived changes.

**Guardrails**
- Only suggest archiving changes with all tasks complete
- Show count before proceeding
- Report any failures individually
