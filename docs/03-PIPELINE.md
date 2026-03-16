# 03 -- Pipeline SDD: Maquina de Estados

## Que es el pipeline SDD?

SDD (Spec-Driven Development) es una maquina de estados que asegura que cada ticket siga un ciclo completo y ordenado. Ningun paso se puede saltear.

## Estados

```
IDLE --> ARTEFACTOS --> TICKETS --> PLAN --> IMPLEMENTACION --> EVIDENCIA --> COMMIT --> COMPLETADO --> IDLE
```

### Diagrama de flujo

```
                    ┌──────────────────────────────────┐
                    │                                  │
                    v                                  │
                 ┌──────┐                              │
                 │ IDLE │ <-- punto de entrada         │
                 └──┬───┘                              │
                    │ /menu (opcion 1 o 2)             │
                    v                                  │
            ┌─────────────┐                            │
            │ ARTEFACTOS  │ crear specs/design/tasks   │
            └──────┬──────┘                            │
                   │ /create-tickets                   │
                   v                                   │
             ┌──────────┐                              │
             │ TICKETS  │ seleccionar UN ticket        │
             └─────┬────┘                              │
                   │ /plan-ticket                      │
                   v                                   │
              ┌────────┐                               │
              │  PLAN  │ crear branch                  │
              └────┬───┘                               │
                   │ /develop                          │
                   v                                   │
        ┌────────────────────┐                         │
        │  IMPLEMENTACION    │ escribir codigo         │
        └─────────┬──────────┘                         │
                  │ usuario confirma que funciona       │
                  v                                    │
           ┌────────────┐                              │
           │  EVIDENCIA  │ generar docs                │
           └──────┬─────┘                              │
                  │ /commit                            │
                  v                                    │
            ┌──────────┐                               │
            │  COMMIT   │ merge + transicion           │
            └─────┬────┘                               │
                  │                                    │
                  v                                    │
          ┌──────────────┐    hay mas tickets?         │
          │  COMPLETADO  │ ──── si ──> TICKETS ────────┘
          └──────┬───────┘
                 │ no
                 v
              ┌──────┐
              │ IDLE │
              └──────┘
```

## Gates (bloqueos obligatorios)

Cada transicion tiene gates que el MCP server verifica. Si no se cumple el gate, la transicion falla.

### Gate 1: Sprint Gate
**Cuando**: Antes de `sdd_set_active_ticket`
**Que verifica**: Ticket esta en un sprint activo (Scrum) o proyecto es Kanban
**Si falla**: Bloquea -- el usuario debe asignar el ticket a un sprint

### Gate 2: Branch Gate
**Cuando**: Antes de `sdd_advance(IMPLEMENTACION)`
**Que verifica**: Hay una rama registrada con `sdd_register_branch`
**Si falla**: Bloquea -- hay que crear y registrar la rama primero
**Reglas**:
- Nombre debe ser `feature/*`, `hotfix/*`, o `bugfix/*`
- `main`, `master`, `develop` son rechazadas

### Gate 3: Verification Gate
**Cuando**: Antes de `sdd_advance(EVIDENCIA)`
**Que verifica**: `sdd_confirm_implementation` fue llamado (requiere confirmacion del usuario)
**Si falla**: Bloquea -- el usuario debe confirmar que funciona

### Gate 4: Evidence Gate
**Cuando**: Antes de `sdd_advance(COMMIT)`
**Que verifica**: `sdd_register_evidence` fue llamado Y el archivo existe en disco
**Si falla**: Bloquea -- hay que generar la evidencia primero

### Gate 5: Merge Gate
**Cuando**: Antes de `sdd_advance(COMPLETADO)`
**Que verifica**: `sdd_register_merge` fue llamado con tipo correcto
**Reglas**:
- `feature/*` -> `type='direct'`, `targetBranch='dev'`
- `hotfix/*` -> `type='pr'`, `targetBranch='main'`

### Gate 6: Confirmation Gate
**Cuando**: Antes de `sdd_advance(TICKETS)` desde COMPLETADO
**Que verifica**: `sdd_confirm_next` fue llamado (requiere confirmacion del usuario)
**Si falla**: Bloquea -- el usuario debe decidir si continuar o pausar

## Herramientas MCP del pipeline

El pipeline se controla via MCP server. Estas son las herramientas disponibles:

| Tool | Que hace | Cuando se usa |
|------|----------|---------------|
| `sdd_check_config` | Valida configuracion del proyecto | Inicio de CADA invocacion |
| `sdd_get_state` | Lee estado actual + siguiente accion | Inicio de CADA invocacion |
| `sdd_advance(estado)` | Transiciona al siguiente estado | Final de CADA paso |
| `sdd_register_tickets([ids])` | Registra tickets creados | Despues de crear tickets |
| `sdd_set_active_ticket(id)` | Marca ticket activo | Al seleccionar ticket para trabajar |
| `sdd_confirm_sprint()` | Valida sprint (requerido antes de set_active) | Despues de verificar sprint |
| `sdd_register_branch(name)` | Registra rama de feature | Despues de crear rama |
| `sdd_confirm_implementation()` | Marca implementacion como verificada | Despues de que usuario confirma |
| `sdd_register_evidence(path)` | Registra archivo de evidencia | Despues de generar evidencia |
| `sdd_register_merge({...})` | Registra merge/PR | Despues de merge |
| `sdd_confirm_next()` | Autoriza siguiente ticket | Despues de que usuario confirma |
| `sdd_transition_jira(id)` | Transiciona ticket en tracker | Despues de merge |
| `sdd_comment_jira(id, msg)` | Comenta en ticket | Cuando se necesite |

## Archivo de estado

El estado se persiste en `.ai-internal/pipeline-state.json`:

```json
{
  "state": "IDLE",
  "change": null,
  "activeTicket": null,
  "tickets": [],
  "featureBranch": null,
  "screenshotCaptured": false,
  "mergeRecord": null,
  "awaitingVerification": false,
  "sprintValidated": false,
  "evidenceFilePath": null,
  "log": []
}
```

**NUNCA editar este archivo manualmente.** Siempre usar las herramientas MCP.

## Personalizacion del pipeline

### Desactivar Sprint Gate (Kanban)
En `.claude/commands/menu.md`, seccion "Sprint Gate":
- Si tu proyecto es Kanban puro, podes simplificar quitando la validacion
- O dejar el default que auto-detecta Kanban vs Scrum

### Cambiar estrategia de merge
En `.claude/commands/commit.md`, seccion "Determine merge strategy":
- Default: features -> merge directo a develop, hotfix -> PR a main
- Alternativa: todo via PR (cambiar la logica)

### Cambiar branch naming
En `.claude/commands/develop.md`, seccion "Create branch":
- Default: `feature/{ID}-{slug}`
- Alternativa: `feat/{ID}`, `{ID}-{slug}`, etc.

### Agregar/quitar estados
Requiere modificar el MCP server en `.ai-internal/mcp-server/src/pipeline.ts`. No recomendado a menos que entiendas la maquina de estados.

## Protocolo HALT

Despues de CADA paso del pipeline:

1. Llamar `sdd_advance` con el nuevo estado
2. Mostrar resumen breve de lo que se hizo
3. Preguntar al usuario si quiere continuar

Esto asegura que el usuario siempre tenga control y visibilidad.
