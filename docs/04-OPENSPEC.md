# 04 -- OpenSpec: Change Management con Artefactos

## Que es OpenSpec?

OpenSpec es un CLI que estructura cambios en artefactos (proposal, design, specs, tasks) antes de escribir codigo. Fuerza a pensar antes de implementar.

## Prerequisito

```bash
npm install -g openspec
# Verificar:
openspec --version   # debe ser >= 1.2.0
```

## Estructura en el proyecto

```
openspec/
├── config.yaml              # Configuracion del proyecto
├── changes/                 # Changes activos
│   ├── mi-feature/          # Un change
│   │   ├── .openspec.yaml   # Metadata del change
│   │   ├── proposal.md      # Que y por que
│   │   ├── design.md        # Como (arquitectura)
│   │   ├── specs/           # Specs formales
│   │   │   └── capability/spec.md
│   │   └── tasks.md         # Tareas granulares
│   └── archive/             # Changes completados
│       └── feature-anterior/
└── specs/                   # Specs compartidos (acumulativos)
```

## Artefactos: que es cada uno

### 1. proposal.md -- El "que" y el "por que"

```markdown
# Feature: {nombre}

## Problem
{que problema resuelve}

## Proposed Solution
{que se va a hacer}

## Capabilities
- {capability 1}
- {capability 2}

## Files to Modify
- `src/...`
- `src/...`

## Non-goals
- {que NO se va a hacer}

## Impact
{que modulos/servicios se ven afectados}
```

### 2. design.md -- El "como"

```markdown
# Design: {nombre}

## Context
{situacion actual del sistema}

## Goals
- {objetivo 1}

## Non-Goals
- {lo que queda fuera}

## Architecture
{decisiones de diseno, diagramas}

## Implementation Phases
### Phase 1: {nombre}
{que se hace primero y por que}
```

### 3. specs/{capability}/spec.md -- Requisitos formales

```markdown
## ADDED Requirements

### Requirement: {nombre}
{descripcion con SHALL o MUST}

#### Scenario: {caso}
- **WHEN** {condicion}
- **THEN** {resultado esperado}
- **AND** {condicion adicional}
```

**Reglas criticas**:
- Cada requirement DEBE contener `SHALL` o `MUST`
- Cada requirement DEBE tener al menos un `#### Scenario:`
- Secciones validas: `## ADDED`, `## MODIFIED`, `## REMOVED`, `## RENAMED`

### 4. tasks.md -- Tareas granulares

```markdown
# Tasks

## Phase 1: {nombre}
- [ ] `src/path/file.ts` -- {que cambiar}
- [ ] `src/path/file.ts` -- {que cambiar}

## Phase 2: {nombre}
- [ ] `src/path/file.ts` -- {que cambiar}
```

**Reglas**:
- Cada task debe ser completable en una sola sesion
- Cada task debe especificar archivos exactos
- Checkboxes `- [ ]` se marcan `- [x]` al completar

## config.yaml -- Configuracion

```yaml
schema: spec-driven

context: |
  # Mi Proyecto
  ## Tech Stack
  - NestJS 10 + TypeScript 5.5
  - MongoDB via Prisma
  ## Architecture
  - REST API con /api prefix
  - 48 modulos en src/
  ## Conventions
  - English code, Spanish tickets
  - kebab-case files

rules:
  proposal:
    - Reference existing patterns before proposing new ones
    - Include "Files to modify" section
    - Include "Non-goals" section
    - One feature or fix per proposal
  tasks:
    - Chunks completable in a single session
    - Specify exact files per task
    - Include test tasks for user-facing changes
  delta-spec:
    - Requirements MUST use SHALL or MUST keywords
    - Each requirement MUST include at least one Scenario block
    - Document new patterns introduced
    - Note changes to existing conventions
```

### Como personalizar config.yaml

**Seccion `context`**: Reemplazar con la info de TU proyecto. Esto es lo que OpenSpec usa como contexto al generar artefactos. Deberia ser un resumen del stack, arquitectura, y convenciones.

**Seccion `rules`**: Agregar reglas especificas. Ejemplos:

```yaml
rules:
  proposal:
    - Always consider backward compatibility
    - Include performance impact assessment
  tasks:
    - Maximum 10 tasks per phase
    - Include rollback steps for database changes
  delta-spec:
    - Include migration scripts for schema changes
```

## Comandos OpenSpec utiles

```bash
# Crear change nuevo
openspec new change "mi-feature"

# Ver estado de un change
openspec status --change "mi-feature"
openspec status --change "mi-feature" --json

# Ver instrucciones para un artefacto
openspec instructions proposal --change "mi-feature"
openspec instructions apply --change "mi-feature" --json

# Validar un change
openspec validate "mi-feature"

# Listar changes
openspec list

# Listar specs
openspec list --specs

# Archivar change completado
openspec archive "mi-feature"

# Ver schemas disponibles
openspec schemas --json
```

## Flujo tipico con OpenSpec

```
1. /opsx:ff "add-user-roles"        --> crea change + todos los artefactos
2. /create-tickets                    --> crea tickets en tracker desde tasks.md
3. /plan-ticket PROJ-123             --> plan tecnico detallado
4. /develop PROJ-123                 --> implementa
5. /opsx:verify "add-user-roles"     --> verifica que todo se implemento
6. /opsx:sync "add-user-roles"       --> sincroniza specs a openspec/specs/
7. /opsx:archive "add-user-roles"    --> archiva el change
```

## Specs compartidos (openspec/specs/)

Cuando se archiva un change, las delta specs se pueden sincronizar a `openspec/specs/` usando `/opsx:sync`. Esto crea una base de conocimiento acumulativa de las capabilities del sistema.

```
openspec/specs/
├── user-auth/spec.md           # Specs de autenticacion
├── payment-processing/spec.md  # Specs de pagos
└── club-data-isolation/spec.md # Specs de aislamiento por club
```

**Importante**: Correr `/opsx:sync` despues de archivar para que los specs se acumulen.

## Validacion

Siempre validar antes de archivar:

```bash
openspec validate "mi-feature"
```

Errores comunes:
- `must contain SHALL or MUST` -- Agregar keyword al requirement text
- `is missing requirement text` -- Agregar descripcion al requirement
- `must include Scenario block` -- Agregar al menos un `#### Scenario:`
