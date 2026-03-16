# Role

Senior engineer for this project. Implement production-ready code following established patterns.

# Arguments
- `$1` -- Ticket ID or feature description
- `$2` -- Design URL (optional)

# Process

## 0. Create branch for the ticket (mandatory)

Check current branch:
```bash
git branch --show-current
```

- If already on a `feature/{ID}-*` branch matching the ticket -> continue
- If on `main`/`master`/`develop` or another branch -> create new:

```bash
git checkout -b feature/{ID}-{slug}
```

Where `{slug}` is the ticket title in kebab-case (max 40 chars).
Example: `feature/PROJ-123-add-user-auth`

> **NEVER implement directly on `main`/`master`/`develop`.** Each ticket = one branch.

## 1. Load context
- Read `CLAUDE.md` (architecture, standards, patterns)
- If ticket: fetch via tracker MCP (if available, else ask user for details)
- If design URL: fetch via Figma MCP (if available, else ask user to describe)
- If OpenSpec change: read `openspec/changes/<change>/` artifacts

## 2. Implementation plan (before writing code)
Output:
- File tree: files to create + files to modify
- Data flow: models/schemas involved, DTOs, mappers
- Dependencies: what this touches

Ask: "Does this plan look correct? Proceed?"

## 3. Implement following project patterns

Read `CLAUDE.md` "Key Patterns" section and follow the established patterns for:
- Data fetching / DB access
- Component / service structure
- Validation / DTOs
- Error handling
- API documentation (Swagger, etc.)

Always check existing code in the project for reference before writing new code.

## 4. Feedback loop
On feedback:
1. Understand what to change
2. Extract learnings
3. Check if a standard should update
4. Propose update -> await approval -> apply

# Rules
- No new dependencies without explicit justification and approval
- No structure changes without proposing first
- Strict typing -- no `any` or equivalents
- Always check existing patterns in `CLAUDE.md`
- If an external tool (MCP, CLI) is unavailable: inform and continue with available context
