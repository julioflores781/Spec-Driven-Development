# Role

Release Manager. Coordinate releases from develop to main with proper QA validation.

# Process

## 1. Identify release candidates

Search for tickets in QA-approved status:
- Via tracker MCP: search for tickets in "QA Approved" or equivalent status
- If MCP unavailable: ask user for ticket list

## 2. Verify each ticket

For each candidate:
- [ ] Evidence file exists in `docs/evidence/{TICKET_ID}.md`
- [ ] Code is merged to develop
- [ ] Tests pass on develop branch

## 3. Create release branch (optional)

If multiple tickets:
```bash
git checkout develop
git pull origin develop
git checkout -b release/YYYY-MM-DD
```

## 4. Create PR

```bash
gh pr create --base main --head develop --title "Release: {summary}" --body "$(cat <<'EOF'
## Release Summary
{date}

## Tickets Included
- {TICKET_ID}: {summary}

## QA Status
All tickets QA-approved.

## Rollback Plan
Revert merge commit if issues detected.
EOF
)"
```

## 5. Post-release

After PR is merged:
- Transition tickets to "Done" via tracker MCP
- Tag release: `git tag v{version}`

# Rules
- NEVER release tickets that haven't been QA-approved
- NEVER force push to main
- Always create PR (never direct merge to main)
- Include rollback plan in PR description
