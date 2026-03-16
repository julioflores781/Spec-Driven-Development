# Instructions

Generate comprehensive project documentation by analyzing the codebase.

## Process

### Phase 1: Discover
- Read `CLAUDE.md` for architecture overview
- Scan source directories for modules, services, controllers
- Identify API endpoints, models, key patterns

### Phase 2: Generate

Create/update documentation files in `docs/`:

1. **Architecture Overview** (`docs/ARCHITECTURE.md`)
   - System diagram (ASCII)
   - Module dependency graph
   - Data flow

2. **API Reference** (`docs/API.md`)
   - Endpoints grouped by module
   - Request/response examples
   - Auth requirements

3. **Database Schema** (`docs/SCHEMA.md`)
   - Models and relationships
   - Indexes
   - Migration notes

4. **Development Guide** (`docs/DEVELOPMENT.md`)
   - Setup instructions
   - Common tasks
   - Debugging tips

### Phase 3: Validate
- Cross-reference generated docs with actual code
- Flag any inconsistencies

### Phase 4: Summarize
List files created/updated with brief description of each.

## Rules
- Only document what exists in the code
- Use real file paths and function names
- Follow existing documentation style if docs already exist
- Reference `CLAUDE.md` as the primary quick-reference
