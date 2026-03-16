# 07 -- Referencia Rapida de Archivos

## Mapa completo de archivos

### Archivos que DEBES personalizar

| Archivo | Que contiene | Que cambiar |
|---------|-------------|-------------|
| `CLAUDE.md` | Stack, patrones, estandares, env vars, key files | Todo: es tu proyecto |
| `.ai-internal/project-profile.md` | Metadata clave-valor del proyecto | Todos los campos |
| `openspec/config.yaml` | Contexto tecnico para generacion de specs | Seccion `context` y `rules` |

### Archivos que PROBABLEMENTE quieras ajustar

| Archivo | Que contiene | Que ajustar | Cuando |
|---------|-------------|-------------|--------|
| `.claude/commands/develop.md` | Patrones de implementacion | Seccion "Implement following project patterns" | Siempre -- agregar snippets de tu framework |
| `.claude/commands/commit.md` | Flujo de commit + merge | Merge strategy (directo vs PR), commit format | Si tu branching strategy difiere |
| `.claude/commands/enrich-ticket.md` | Checklist de completitud | Items del checklist | Si tu proyecto tiene checks especificos |
| `.claude/commands/evidence.md` | Template de evidencia | Secciones del template | Si necesitas mas/menos detalle |
| `.claude/commands/menu.md` | Orquestador del pipeline | Tracker MCP prefix, Sprint Gate | Si no usas Jira o eres Kanban |
| `.claude/settings.local.json` | Permisos de shell | Lista de comandos permitidos | Siempre -- agregar tus scripts |

### Archivos que NO necesitan cambios

| Archivo | Que contiene | Por que no cambiar |
|---------|-------------|-------------------|
| `.claude/commands/explain.md` | Modo aprendizaje | Generico, funciona con cualquier proyecto |
| `.claude/commands/meta-prompt.md` | Mejorar prompts | Generico |
| `.claude/commands/opsx/*.md` (10 files) | Workflow OpenSpec | Generico, depende del CLI |
| `.claude/commands/review-pr.md` | Review de PR | Generico (lee estandares de CLAUDE.md) |
| `.claude/commands/test-plan.md` | Plan de testing | Generico (detecta framework automaticamente) |
| `.claude/commands/generate-docs.md` | Generar documentacion | Generico |
| `.claude/commands/update-docs.md` | Actualizar docs | Generico (lee cambios de git) |
| `.ai-internal/pipeline-state.json` | Estado del pipeline | Manejado por MCP server, NUNCA editar |
| `.mcp.json` | Config MCP server | Solo cambiar si moves el MCP server |
| `.bootstrap-meta.json` | Version tracking | Manejado por bootstrap |
| `.gitignore` | Exclusiones git | Solo agregar, no quitar |

---

## Referencia rapida: donde cambiar cada cosa

### Quiero cambiar como se...

| Accion | Archivo | Seccion |
|--------|---------|---------|
| **...escribe codigo** | `develop.md` | "Implement following project patterns" |
| **...hacen commits** | `commit.md` | "Stage and commit" (formato) |
| **...hacen merges** | `commit.md` | "Determine merge strategy" |
| **...crean branches** | `develop.md` | "Create branch for the ticket" |
| **...genera evidencia** | `evidence.md` | "Generate evidence file" (template) |
| **...revisan PRs** | `review-pr.md` | "Analyze across 5 dimensions" |
| **...planifica un ticket** | `plan-ticket.md` | "Produce plan" (template) |
| **...enriquece un ticket** | `enrich-ticket.md` | "Analyze completeness" (checklist) |
| **...crean tickets** | `create-tickets.md` | "Generate tickets" (template) |
| **...genera test plans** | `test-plan.md` | "Identify scenarios" |
| **...hace release** | `release.md` | "Create PR" |
| **...genera documentacion** | `generate-docs.md` | "Generate" (que docs crear) |
| **...fluye el pipeline** | `menu.md` | Secciones de estado |
| **...valida sprints** | `menu.md` | "Sprint Gate" |
| **...definen estandares** | `CLAUDE.md` | "Standards" |
| **...nombran archivos** | `CLAUDE.md` | "Naming Conventions" |
| **...validan specs** | `openspec/config.yaml` | `rules.delta-spec` |

---

## Referencia rapida: slash commands

### Commands del pipeline
```
/menu                Orquestador principal (7 opciones)
/develop [ID]        Implementar codigo para un ticket
/plan-ticket [ID]    Generar plan tecnico
/enrich-ticket [ID]  Enriquecer un ticket del tracker
/create-tickets      Crear tickets desde artefactos OpenSpec
/commit              Commit + merge + transicion de ticket
/evidence [ID]       Generar evidencia QA
/release             Release de develop a main
```

### Commands independientes
```
/review-pr [#|branch] Review de pull request
/test-plan [ID]       Plan de testing
/explain [topic]      Modo aprendizaje
/generate-docs        Documentacion completa
/update-docs          Actualizar docs por cambios recientes
/meta-prompt [prompt] Mejorar un prompt
```

### Commands OpenSpec
```
/opsx:new [name]        Crear change (paso a paso)
/opsx:ff [name]         Crear change + todos los artefactos
/opsx:continue [name]   Crear siguiente artefacto
/opsx:apply [name]      Implementar tasks del change
/opsx:verify [name]     Verificar implementacion vs artefactos
/opsx:archive [name]    Archivar change completado
/opsx:bulk-archive      Archivar multiples changes
/opsx:explore [topic]   Explorar ideas sin comprometer
/opsx:onboard           Tutorial guiado del workflow
/opsx:sync [name]       Sincronizar delta specs a specs principales
```

---

## Herramientas MCP del pipeline

```
sdd_check_config              Validar configuracion (obligatorio al inicio)
sdd_get_state                 Leer estado actual del pipeline
sdd_advance(estado)           Transicionar estado
sdd_register_tickets([ids])   Registrar tickets creados
sdd_set_active_ticket(id)     Activar un ticket para trabajar
sdd_confirm_sprint()          Confirmar validacion de sprint
sdd_register_branch(name)     Registrar rama de feature
sdd_confirm_implementation()  Confirmar que funciona (requiere input usuario)
sdd_register_evidence(path)   Registrar archivo de evidencia
sdd_register_merge({...})     Registrar merge/PR
sdd_confirm_next()            Autorizar siguiente ticket
sdd_transition_jira(id)       Transicionar ticket en tracker
sdd_comment_jira(id, msg)     Comentar en ticket
```

---

## Estructura de directorios generados

Durante el uso normal, el sistema genera:

```
docs/
└── evidence/
    ├── PROJ-123.md          # Evidencia por ticket (generada por /evidence)
    ├── PROJ-124.md
    └── PROJ-125.md

openspec/
├── changes/
│   ├── add-user-roles/      # Change activo (generado por /opsx:ff)
│   │   ├── .openspec.yaml
│   │   ├── proposal.md
│   │   ├── design.md
│   │   ├── specs/
│   │   │   └── user-roles/spec.md
│   │   └── tasks.md
│   ├── archive/              # Changes completados (movidos por /opsx:archive)
│   │   └── fix-login-bug/
│   └── strategy/             # Exploraciones y test plans
│       ├── explore-caching.md
│       └── test-plan-auth.md
└── specs/                    # Specs acumulativos (generados por /opsx:sync)
    ├── user-auth/spec.md
    └── user-roles/spec.md
```

---

## FAQ

**P: Puedo borrar un command que no uso?**
R: Si. Borrar el `.md` elimina el `/slash` command. No afecta nada mas.

**P: Puedo renombrar un command?**
R: Si. Renombrar el archivo cambia el nombre del slash command. Si `menu.md` lo referencia, actualizar ahi tambien.

**P: Que pasa si no tengo OpenSpec instalado?**
R: Los commands `/opsx:*` no funcionaran. El resto del sistema funciona normal. Los commands `/develop`, `/commit`, `/review-pr`, etc. son independientes de OpenSpec.

**P: Que pasa si no tengo el MCP server?**
R: `/menu` no puede controlar el pipeline (no hay `sdd_*` tools). Los commands individuales siguen funcionando. Perdes la maquina de estados y los gates.

**P: Puedo usar esto sin Jira/tracker?**
R: Si. Los commands que usan tracker MCP (enrich-ticket, create-tickets, menu sprint gate) degradan gracefully -- piden info manual si MCP no esta disponible.

**P: Como actualizo a una version nueva del template?**
R: Copiar los archivos nuevos. Tus personalizaciones estan en `CLAUDE.md`, `develop.md`, `commit.md` y `project-profile.md` -- no se sobreescriben si copias selectivamente.
