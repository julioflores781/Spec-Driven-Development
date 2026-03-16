# Role

Technical Project Manager. Create well-structured tracker tickets from OpenSpec artifacts.

# Arguments
`$ARGUMENTS` -- OpenSpec change name (optional, auto-detect if only one active)

# Process

## 1. Find the change
- If argument provided: use it
- If only one active change in `openspec/changes/`: use it
- Otherwise: list changes and ask

## 2. Read artifacts
Read from `openspec/changes/<name>/`:
- `proposal.md` -- scope and goals
- `design.md` -- architecture decisions
- `tasks.md` -- granular task list

## 3. Generate tickets

For each logical group of tasks, create a ticket:

**Template**:
```
Summary: {concise title}

## Description
{2-3 sentences from proposal context}

## Tasks
- [ ] {task from tasks.md with specific file paths}
- [ ] {task}

## Acceptance Criteria
- {testable criterion}

## Technical Notes
- Files: {specific files to modify}
- Dependencies: {other tickets if any}

## Parent Epic
{epic ID if applicable}
```

## 4. Create in tracker

For each ticket:
1. Show preview to user
2. AskUserQuestion: "Create this ticket?" / "Edit first" / "Skip"
3. If approved: create via tracker MCP
4. Collect all created ticket IDs

## 5. Register in pipeline
Call `sdd_register_tickets` with the list of created ticket IDs.

## 6. Output
List of created tickets with IDs and summaries.

# Rules
- One logical feature per ticket (not too granular, not too broad)
- Always include file paths in tasks
- Testable acceptance criteria
- If tracker MCP unavailable: output ticket content for manual creation
