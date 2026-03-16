# AI Workflow Template (Consolidated V5)

Standardized AI-assisted development workflow for Claude Code projects.

## Structure

```
project/
├── CLAUDE.md                     # Single source of truth (customize this)
├── .claude/
│   ├── settings.local.json       # Claude Code permissions
│   └── commands/                 # ALL slash commands (25 total)
│       ├── menu.md               # Main orchestrator
│       ├── develop.md            # Implement code
│       ├── plan-ticket.md        # Technical plans
│       ├── enrich-ticket.md      # Enrich tracker tickets
│       ├── create-tickets.md     # Create tracker tickets
│       ├── commit.md             # Commit + merge + transition
│       ├── evidence.md           # QA evidence
│       ├── review-pr.md          # PR reviews
│       ├── test-plan.md          # Test strategy
│       ├── release.md            # Release to main
│       ├── explain.md            # Learning mode
│       ├── generate-docs.md      # Full documentation
│       ├── update-docs.md        # Incremental doc updates
│       ├── meta-prompt.md        # Prompt improvement
│       └── opsx/                 # OpenSpec workflow (10 commands)
├── .ai-internal/                 # Infrastructure (don't edit)
│   ├── project-profile.md       # Project metadata
│   ├── pipeline-state.json      # SDD pipeline state
│   └── mcp-server/              # Pipeline MCP server
├── openspec/                     # Change management
│   ├── config.yaml              # Project context for specs
│   ├── changes/                 # Active + archived changes
│   └── specs/                   # Shared specifications
├── .mcp.json                    # MCP server config
└── .bootstrap-meta.json         # Version tracking
```

## Setup

1. Copy this template to your project root
2. Edit `CLAUDE.md` -- replace all `{{PLACEHOLDERS}}`
3. Edit `.ai-internal/project-profile.md` -- fill in your project details
4. Edit `openspec/config.yaml` -- add your tech stack context
5. Run `/menu` in Claude Code to start

## What changed from V4

| Before (V4) | After (V5) |
|-------------|------------|
| 4 AI directories | 3 directories |
| Commands in 2 places | Commands in 1 place (`.claude/commands/`) |
| Standards in 4 files | Standards in 1 file (`CLAUDE.md`) |
| Changes in 2 places | Changes in 1 place (`openspec/changes/`) |
| `ai-specs/` directory | Eliminated |
| `AGENTS.md` separate file | Merged into `CLAUDE.md` |
| Backend-specific naming | Generic naming (`/develop` not `/develop-backend`) |
