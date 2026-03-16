# Instructions

Review recent code changes and update documentation that should reflect them.

## Process

1. `git diff HEAD~1` or `git status` to see what changed
2. For each changed area:
   | Change type | Update |
   |-------------|--------|
   | New pattern | `CLAUDE.md` Key Patterns section |
   | New endpoint | `CLAUDE.md` Key Files or `docs/API.md` |
   | Architecture change | `CLAUDE.md` Architecture section |
   | New dependency | `CLAUDE.md` Stack section |
   | New module | `CLAUDE.md` Adding a New Resource section |
   | New env var | `CLAUDE.md` Environment Variables section |
3. Update maintaining existing structure and formatting
4. Confirm: "Updated: [files] -- [summary of changes]"

## Rules
- Write in project's technical language
- Never remove existing docs unless directly contradicted
- Keep `CLAUDE.md` as the single source of truth
