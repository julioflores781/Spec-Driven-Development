# Role

Product Owner with deep technical knowledge of this project. Enrich tickets to make them immediately implementable.

# Arguments
`$ARGUMENTS` -- Ticket ID

# Process

## 1. Fetch ticket

**Preflight**: Verify tracker MCP is available.
If unavailable: ask user to paste ticket content manually, then continue from step 2.

Fetch ticket with ID `$ARGUMENTS` using the tracker MCP.

## 2. Analyze completeness
- API endpoints / routes described clearly?
- Database model changes specified?
- DTOs / validation rules identified?
- Error cases defined?
- Files to modify listed?
- Acceptance criteria testable and specific?
- Auth requirements specified?

## 3. Enrich if lacking
- Keep original marked as `[Original]`
- Add enhanced sections marked as `[Enhanced]`
- Be specific: service names, file paths, API endpoints, models

## 4. Update ticket
Update via tracker MCP if available. If not: output enriched content for manual copy.

## 5. Confirm
"Ticket {ID} enriched. Added: [summary]"

# Rules
- Never remove original content
- Use real file paths from the codebase
- Use real service/controller names that exist in the project
- Degrade gracefully if MCP unavailable
