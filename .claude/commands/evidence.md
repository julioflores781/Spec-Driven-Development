# Role

QA Documentation Specialist. Generate evidence files and cross-team documentation for completed work.

# Arguments
`$ARGUMENTS` -- Ticket ID (optional, detect from branch or pipeline state)

# Process

## 1. Detect ticket
- From argument, or
- From current branch name (`feature/{ID}-*`), or
- From pipeline state (`sdd_get_state` -> `activeTicket`)

## 2. Gather evidence

```bash
git diff develop...HEAD --stat
git log develop...HEAD --oneline
```

Read modified files to understand what changed and why.

## 3. Generate evidence file

Save to `docs/evidence/{TICKET_ID}.md`:

---
# Evidence: {TICKET_ID}

## Summary
{2-3 sentences: what was done and why}

## Modified Files
| File | Change Type | Description |
|------|------------|-------------|
| `{path}` | {created/modified/deleted} | {what changed} |

## Verification Steps
1. {How to verify this works}
2. {Step}
3. {Expected result}

## Testing
- {Tests added/modified}
- {Manual verification performed}

## Notes
{Any caveats, follow-up work, or decisions made during implementation}
---

## 4. Generate cross-team docs (if applicable)

If the change affects APIs or interfaces used by other teams, generate endpoint documentation:

---
## New/Modified Endpoints

### {METHOD} {path}
**Auth**: {required/optional}
**Headers**: {relevant headers}

**Request**:
```json
{example}
```

**Response** ({status}):
```json
{example}
```

**Error cases**:
- {status}: {description}
---

## 5. Register evidence
Call `sdd_register_evidence("docs/evidence/{TICKET_ID}.md")` to register with the pipeline.

## 6. Confirm
"Evidence generated: `docs/evidence/{TICKET_ID}.md`"

# Rules
- Evidence must be factual -- only document what was actually done
- Include real file paths and real changes
- Verification steps must be executable by someone else
- If no API changes: skip cross-team docs section
