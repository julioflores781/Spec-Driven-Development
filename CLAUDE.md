# CLAUDE.md -- {{PROJECT_NAME}}

<!-- ============================================================
     INSTRUCTIONS: Replace all {{PLACEHOLDERS}} with your values.
     Delete sections that don't apply to your project.
     This is the SINGLE SOURCE OF TRUTH for AI agents.
     ============================================================ -->

## Commands

```bash
# <!-- CUSTOMIZE: Add your project's shell commands -->
npm run dev             # Start development server
npm run build           # Build for production
npm run test            # Run tests
npm run lint            # Lint
npm run format          # Format code
```

## Architecture

**Stack**: {{FRAMEWORK}} + {{LANGUAGE}} + {{DATABASE}}
<!-- Example: NestJS 10.3.9 + TypeScript 5.5 + MongoDB (Prisma 5.x) -->

**API**: {{API_TYPE}}
<!-- Example: REST API with prefix /api + WebSockets (Socket.io). URL: localhost:4444 -->

**Auth**: {{AUTH_METHOD}}
<!-- Example: Auth0 + Passport JWT -->

**Validation**: {{VALIDATION}}
<!-- Example: class-validator (DTOs) + Joi (env vars) -->

**Cloud**: {{CLOUD_SERVICES}}
<!-- Example: AWS S3 (media) + AWS SES (email) + Firebase Admin (push notifications) -->

**Testing**: {{TESTING_FRAMEWORK}}
<!-- Example: Jest -->

### Adding a New Resource
<!-- CUSTOMIZE: Step-by-step recipe for your framework -->
1. Create module: `src/{resource}/{resource}.module.ts`
2. Service: `src/{resource}/{resource}.service.ts`
3. Controller: `src/{resource}/{resource}.controller.ts`
4. DTOs: `src/{resource}/dto/`
5. Register in root module

### Key Patterns
<!-- CUSTOMIZE: Describe your project's patterns -->
- Data layer: {{ORM/DB_PATTERN}}
- Validation: {{VALIDATION_PATTERN}}
- Routing: {{ROUTING_PATTERN}}
- Error handling: {{ERROR_PATTERN}}
- Auth guard: {{AUTH_PATTERN}}

## Standards

### Core Principles
- Small, focused changes -- never rewrite working code
- Strict typing -- no `any` (TypeScript) or equivalents
- Consistent naming conventions
- Check existing code patterns before creating new ones
- Question assumptions before acting

### Language
| Context | Language |
|---------|----------|
| Code, comments, commits, docs | {{CODE_LANG}} <!-- Example: English --> |
| User-facing text | {{UI_LANG}} <!-- Example: Spanish --> |
| Tickets | {{TICKET_LANG}} <!-- Example: Spanish --> |

### Naming Conventions
<!-- CUSTOMIZE: Add your project's naming table -->
| Element | Convention | Example |
|---------|-----------|---------|
| File | kebab-case | `user-auth.service.ts` |
| Class | PascalCase | `UserAuthService` |
| Function | camelCase | `getUserById` |
| Directory | kebab-case | `user-auth/` |

## Key Files

<!-- CUSTOMIZE: Map your project's important files -->
| File | Purpose |
|------|---------|
| `src/main.ts` | Application entrypoint |
| `src/app.module.ts` | Root module |
| `prisma/schema.prisma` | Database schema |

## Environment Variables

<!-- CUSTOMIZE: List your env vars -->
| Variable | Required | Description |
|----------|----------|-------------|
| `NODE_ENV` | Yes | development / production / test |
| `PORT` | Yes | Server port |
| `DATABASE_URL` | Yes | Database connection string |

## Workflow Reference

All commands are available as `/slash` commands in Claude Code:

| Command | Description |
|---------|-------------|
| `/menu` | Main orchestrator -- detects state and offers next step |
| `/develop` | Implement code for a ticket |
| `/plan-ticket` | Generate technical implementation plan |
| `/enrich-ticket` | Enrich a tracker ticket with technical details |
| `/create-tickets` | Create tickets in tracker from OpenSpec artifacts |
| `/commit` | Commit + merge + transition ticket |
| `/evidence` | Generate QA evidence + cross-team docs |
| `/review-pr` | Review a pull request |
| `/test-plan` | Generate test strategy |
| `/release` | Release to main branch |
| `/explain` | Learning mode -- understand concepts |
| `/generate-docs` | Generate full project documentation |
| `/update-docs` | Update docs after code changes |
| `/opsx:ff` | Fast-forward: create all OpenSpec artifacts at once |
| `/opsx:new` | New change (step by step) |
| `/opsx:apply` | Implement tasks from OpenSpec change |
| `/opsx:verify` | Verify implementation matches artifacts |
| `/opsx:archive` | Archive completed change |
