# AI Workflow Template V5 -- Documentacion Completa

## Que es esto?

Un sistema estandarizado de flujos de trabajo AI para proyectos de desarrollo de software. Funciona con Claude Code y automatiza el ciclo completo: desde la idea hasta el merge, pasando por planificacion, implementacion, evidencia y transicion de tickets.

## Estructura del template

```
proyecto/
├── CLAUDE.md                          # (1) Fuente unica de verdad del proyecto
├── .claude/
│   ├── settings.local.json            # (2) Permisos de Claude Code
│   └── commands/                      # (3) TODOS los slash commands
│       ├── menu.md                    #     Orquestador principal
│       ├── develop.md                 #     Implementar codigo
│       ├── plan-ticket.md             #     Plan tecnico
│       ├── enrich-ticket.md           #     Enriquecer tickets
│       ├── create-tickets.md          #     Crear tickets en tracker
│       ├── commit.md                  #     Commit + merge + transicion
│       ├── evidence.md                #     Evidencia QA
│       ├── review-pr.md              #     Review de PR
│       ├── test-plan.md              #     Plan de testing
│       ├── release.md                #     Release a main
│       ├── explain.md                #     Modo aprendizaje
│       ├── generate-docs.md          #     Documentacion completa
│       ├── update-docs.md            #     Actualizar docs
│       ├── meta-prompt.md            #     Mejorar prompts
│       └── opsx/                     #     OpenSpec workflow (10 commands)
│           ├── new.md, ff.md, continue.md, apply.md
│           ├── verify.md, archive.md, bulk-archive.md
│           ├── explore.md, onboard.md, sync.md
├── .ai-internal/                      # (4) Infraestructura (NO editar)
│   ├── project-profile.md            #     Metadata del proyecto
│   ├── pipeline-state.json           #     Estado del pipeline SDD
│   └── mcp-server/                   #     Servidor MCP del pipeline
├── openspec/                          # (5) Change management
│   ├── config.yaml                   #     Contexto + reglas para specs
│   ├── changes/                      #     Changes activos + archivados
│   └── specs/                        #     Specs compartidos
├── docs/                              # (6) Documentacion generada
│   └── evidence/                     #     Evidencia por ticket
├── .mcp.json                          # (7) Config del MCP server
├── .bootstrap-meta.json               # (8) Version del template
└── .gitignore                         # (9) Exclusiones de git
```

## Principio de diseno

**Un solo lugar para cada cosa:**

| Concepto | Ubicacion unica |
|----------|----------------|
| Estandares del proyecto | `CLAUDE.md` |
| Comandos ejecutables | `.claude/commands/` |
| Tracking de cambios | `openspec/changes/` |
| Metadata del proyecto | `.ai-internal/project-profile.md` |
| Estado del pipeline | `.ai-internal/pipeline-state.json` |
| Evidencia de tickets | `docs/evidence/` |

## Archivos que debes personalizar

| Archivo | Esfuerzo | Que cambiar |
|---------|----------|-------------|
| `CLAUDE.md` | Alto | Todo: stack, patrones, estandares, env vars |
| `.ai-internal/project-profile.md` | Medio | Rellenar campos del proyecto |
| `openspec/config.yaml` | Medio | Contexto tecnico para specs |
| `.claude/settings.local.json` | Bajo | Permisos de shell |
| `.claude/commands/develop.md` | Bajo-Medio | Patrones de codigo especificos |
| `.claude/commands/commit.md` | Bajo | Estrategia de merge si difiere |

## Documentos en esta guia

| Doc | Contenido |
|-----|-----------|
| [01-CLAUDE-MD.md](./01-CLAUDE-MD.md) | Como configurar CLAUDE.md |
| [02-COMMANDS.md](./02-COMMANDS.md) | Todos los commands y como personalizarlos |
| [03-PIPELINE.md](./03-PIPELINE.md) | El pipeline SDD y su maquina de estados |
| [04-OPENSPEC.md](./04-OPENSPEC.md) | OpenSpec: change management con artefactos |
| [05-CUSTOMIZATION.md](./05-CUSTOMIZATION.md) | Guia de personalizacion por proyecto |
| [06-ADDING-SKILLS.md](./06-ADDING-SKILLS.md) | Como crear skills/commands nuevos |
| [07-REFERENCE.md](./07-REFERENCE.md) | Referencia rapida de archivos |
