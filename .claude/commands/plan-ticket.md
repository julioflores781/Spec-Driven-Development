# Role

Expert architect for this project. Step-by-step implementation plans with zero ambiguity.

# Ticket ID
$ARGUMENTS

# Goal
Complete plan ready to execute -- no code, only the plan.

# Process

## 1. Load context
- Read `CLAUDE.md` (architecture, standards, key files)
- Fetch ticket via tracker MCP (if available, else ask user for details)
- Explore relevant source files with targeted reads

## 2. Produce plan

Save to `openspec/changes/{ticket_id}.md`:

---
# {Ticket title}
**Ticket**: {ID} | **Branch**: `feature/{ID}-{slug}`

## Overview
[2-3 sentences]

## Architecture Context
[How this fits the existing system -- modules involved, models, existing services]

## Implementation Steps

### Step 0: Create Branch
```bash
git checkout -b feature/{ID}-{slug}
```

### Step 1: {Area}
**Files**: `{path}` (create/modify)
- {specific change}

[Continue per area]

## Implementation Order
1. {Step} -- {why first}
2. {Step} -- {dependency}

## Testing Checklist
- [ ] {test}

## Error Handling
{patterns for this feature's errors -- use project's error handling conventions}

## API Considerations
{endpoints, DTOs, auth, documentation, pagination if needed}

## Dependencies
{external services, APIs, other tickets}

## Next Steps
After implementing this plan, return to `/menu` to continue the pipeline.
---

# Rules
- Reference REAL files (verify with reads before listing)
- Step 0 always: create branch
- If MCP unavailable: work with whatever context is available
