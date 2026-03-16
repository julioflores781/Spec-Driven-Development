# 06 -- Como Crear Skills / Commands Nuevos

## El concepto

Un "skill" o "command" es simplemente un archivo `.md` en `.claude/commands/`. Claude Code lo detecta automaticamente y lo hace disponible como `/slash` command.

```
.claude/commands/mi-skill.md    -->  /mi-skill
.claude/commands/db/migrate.md  -->  /db:migrate
```

**No hay registro manual.** Crear el archivo = tener el command.

---

## Estructura de un command

### Template minimo

```markdown
# Role
{quien es el agente para esta tarea}

# Arguments
$ARGUMENTS -- {que recibe}

# Process
{pasos a seguir}

# Rules
{restricciones}
```

### Template completo

```markdown
---
name: "Nombre del Skill"
description: Descripcion corta para el menu de ayuda
category: {Development|Workflow|Documentation|Testing|DevOps}
tags: [tag1, tag2]
---

# Role
{Descripcion del rol/expertise del agente}

# Arguments
- `$ARGUMENTS` -- {que espera como input}
- `$1` -- {primer argumento posicional}
- `$2` -- {segundo argumento (opcional)}

# Context
{Que archivos leer antes de ejecutar}
- Read `CLAUDE.md`
- Read relevant source files

# Process

## 1. {Primer paso}
{instrucciones detalladas}

## 2. {Segundo paso}
{instrucciones detalladas}

## 3. Output
{que producir y donde guardarlo}

# Rules
- {restriccion 1}
- {restriccion 2}

# Error Handling
- If {condicion}: {que hacer}
- If MCP unavailable: {degradacion}
```

---

## Ejemplos practicos

### Ejemplo 1: Database Migration Skill

Archivo: `.claude/commands/db-migrate.md`

```markdown
# Role
Database migration specialist. Create and apply safe database migrations.

# Arguments
$ARGUMENTS -- Description of the migration (e.g., "add email field to users")

# Process

## 1. Analyze current schema
Read the database schema file (prisma/schema.prisma, models.py, etc.)
Understand the current state of the model being changed.

## 2. Plan migration
Output the migration plan:
- Fields to add/remove/modify
- Default values for existing records
- Index changes
- Potential data loss warnings

Ask: "Does this migration plan look correct?"

## 3. Generate migration
```bash
npx prisma migrate dev --name {slug}
```

## 4. Verify
- Check generated migration SQL
- Ensure no destructive changes without explicit approval

# Rules
- NEVER drop columns without explicit user approval
- Always provide default values for new required fields
- Always check for indexes on foreign keys
- Show generated SQL before applying
```

Uso: `/db-migrate add status field to tournaments`

---

### Ejemplo 2: API Documentation Skill

Archivo: `.claude/commands/api-docs.md`

```markdown
# Role
API documentation specialist. Generate OpenAPI/Swagger documentation from code.

# Arguments
$ARGUMENTS -- Module name or "all" for complete API docs

# Process

## 1. Scan endpoints
Read controllers/routes in the specified module.
Extract: method, path, params, body, response types.

## 2. Generate documentation
For each endpoint:

### {METHOD} {path}
**Description**: {from decorator or inferred}
**Auth**: {required|optional|none}
**Parameters**:
| Name | In | Type | Required |
|------|-----|------|----------|

**Request Body**:
```json
{example from DTO}
```

**Response** (200):
```json
{example from return type}
```

## 3. Save
Save to `docs/api/{module}.md`

# Rules
- Use real types from the code, not guesses
- Include error responses (400, 401, 403, 404)
- Reference existing Swagger decorators if present
```

Uso: `/api-docs tournaments`

---

### Ejemplo 3: Performance Audit Skill

Archivo: `.claude/commands/perf-audit.md`

```markdown
# Role
Performance engineer. Identify and fix performance bottlenecks.

# Arguments
$ARGUMENTS -- Module, endpoint, or "full" for complete audit

# Process

## 1. Scan for common issues
- N+1 queries (nested finds without includes/joins)
- Missing database indexes
- Unbounded queries (no limit/pagination)
- Large payload responses (no field selection)
- Synchronous operations that should be async
- Missing caching opportunities

## 2. Output report

### Performance Audit: {scope}

**CRITICAL** (immediate fix needed)
- `[file:line]` -- {issue}. Impact: {estimated}. Fix: {suggestion}

**WARNING** (should address)
- `[file:line]` -- {issue}. Fix: {suggestion}

**OPTIMIZATION** (nice to have)
- `[file:line]` -- {issue}. Fix: {suggestion}

## 3. Quick wins
List the top 3 changes with highest impact/effort ratio.

# Rules
- Only flag real issues found in code, not theoretical
- Estimate impact (response time, memory, DB load)
- Provide specific fix suggestions with code snippets
```

Uso: `/perf-audit tournaments`

---

### Ejemplo 4: Security Scan Skill

Archivo: `.claude/commands/security-scan.md`

```markdown
# Role
Application security engineer. Find and fix security vulnerabilities.

# Arguments
$ARGUMENTS -- Module or "full" for complete scan

# Process

## 1. Scan categories
- [ ] Input validation (SQL injection, XSS, command injection)
- [ ] Authentication (missing guards, weak checks)
- [ ] Authorization (missing role checks, IDOR)
- [ ] Data exposure (sensitive fields in responses, logs)
- [ ] Configuration (hardcoded secrets, debug modes)
- [ ] Dependencies (known vulnerabilities)

## 2. For each finding
```
SEVERITY: Critical|High|Medium|Low
FILE: {path}:{line}
ISSUE: {description}
IMPACT: {what could happen}
FIX: {specific code change}
```

## 3. Summary
- Total findings by severity
- Top 3 priorities
- Recommended action plan

# Rules
- Reference OWASP Top 10 categories
- Provide specific fix code, not generic advice
- Check .env.example for exposed secrets patterns
- Verify auth guards on all mutating endpoints
```

Uso: `/security-scan auth`

---

## Crear un skill con subdirectorio

Para agrupar skills relacionados:

```
.claude/commands/db/
├── migrate.md      -->  /db:migrate
├── seed.md         -->  /db:seed
├── reset.md        -->  /db:reset
└── backup.md       -->  /db:backup
```

El `:` separator se crea automaticamente con subdirectorios.

---

## Integrar un skill nuevo con el pipeline

Si queres que tu skill participe en el flujo del pipeline (ej: que `/menu` lo ofrezca), necesitas:

1. Crear el archivo en `.claude/commands/`
2. Editar `.claude/commands/menu.md`:
   - Agregar opcion al menu
   - Definir cuando se ejecuta
   - Definir si afecta o no el estado del pipeline

**Ejemplo**: Agregar "Database migration" como paso del pipeline

En `menu.md`, seccion PLAN:
```markdown
## PLAN -> crear rama, migrar DB, e implementar
...
Si el plan incluye cambios de schema:
1. Ejecutar `/db-migrate`
2. Verificar migracion
3. Continuar con `/develop`
```

---

## Tips para buenos commands

1. **Siempre empezar con "Load context"** -- Leer CLAUDE.md y archivos relevantes antes de actuar
2. **Un objetivo por command** -- No mezclar migration + implementation + testing
3. **Degradacion graceful** -- Si un MCP no esta disponible, ofrecer alternativa
4. **Output claro** -- Decir exactamente que se hizo y donde quedo
5. **Rules section** -- Explicitar restricciones para evitar errores
6. **Usar $ARGUMENTS** -- Hacer el command parametrizable
7. **Ask before destructive actions** -- Nunca borrar/sobreescribir sin confirmar

---

## Checklist para un nuevo skill

- [ ] Archivo creado en `.claude/commands/{nombre}.md`
- [ ] Tiene seccion `# Role` con expertise definida
- [ ] Tiene seccion `# Process` con pasos claros
- [ ] Tiene seccion `# Rules` con restricciones
- [ ] Usa `$ARGUMENTS` si necesita input
- [ ] Lee `CLAUDE.md` como contexto
- [ ] Maneja el caso de MCP unavailable
- [ ] Probado con `/nombre` en Claude Code
