# 02 -- Commands: Todos los Slash Commands

## Como funcionan

Cada archivo `.md` dentro de `.claude/commands/` se convierte automaticamente en un `/slash` command en Claude Code.

```
.claude/commands/develop.md    -->  /develop
.claude/commands/commit.md     -->  /commit
.claude/commands/opsx/ff.md    -->  /opsx:ff
```

**No hay registro manual.** Crear el archivo = tener el command.

---

## Catalogo de commands

### Commands del pipeline (afectan el estado)

Estos commands participan en el ciclo de vida del pipeline SDD:

#### `/menu` -- Orquestador principal
**Archivo**: `.claude/commands/menu.md`
**Que hace**: Punto de entrada principal. Detecta el estado del pipeline y ofrece la accion que sigue.
**Cuando se usa**: Al inicio de cada sesion o cuando queres ver que sigue.
**Personalizacion**:
- Cambiar las 7 opciones del menu (agregar/quitar flujos)
- Modificar el Sprint Gate (si no usas Scrum, desactivarlo)
- Ajustar el protocolo HALT (frecuencia de confirmaciones)
- Cambiar nombres de trackers MCP (Jira -> Linear, etc.)

#### `/develop` -- Implementar codigo
**Archivo**: `.claude/commands/develop.md`
**Que hace**: Crea branch, carga contexto, planifica, implementa siguiendo patrones del proyecto.
**Cuando se usa**: Cuando hay un plan listo y se va a escribir codigo.
**Personalizacion**:
- **Seccion "Role"**: Cambiar "Senior engineer" por algo mas especifico (ej: "Senior React engineer", "Backend Go developer")
- **Seccion "Implement following project patterns"**: Agregar snippets de codigo especificos de tu framework. Estos son los patrones que Claude replica.
- **Seccion "Rules"**: Agregar reglas especificas (ej: "siempre usar hooks custom", "nunca importar directamente de @prisma/client")

**Ejemplo de personalizacion (React)**:
```markdown
## 3. Implement following project patterns

### Data fetching
```tsx
const { data, isLoading } = useQuery({
  queryKey: ['resource', id],
  queryFn: () => api.getResource(id),
});
```

### Component structure
```tsx
export function ResourceCard({ resource }: ResourceCardProps) {
  // hooks first
  // derived state
  // handlers
  // render
}
```
```

#### `/plan-ticket` -- Plan tecnico
**Archivo**: `.claude/commands/plan-ticket.md`
**Que hace**: Genera un plan de implementacion detallado sin escribir codigo.
**Cuando se usa**: Antes de `/develop`, para alinear el enfoque.
**Personalizacion**:
- **Template del plan**: Modificar secciones (agregar "Database Migrations", quitar "API Considerations" si no aplica)
- **Donde se guarda**: Default es `openspec/changes/{ticket_id}.md`

#### `/enrich-ticket` -- Enriquecer ticket
**Archivo**: `.claude/commands/enrich-ticket.md`
**Que hace**: Lee un ticket del tracker, analiza completeness, agrega detalles tecnicos.
**Cuando se usa**: Cuando un ticket tiene poca info tecnica.
**Personalizacion**:
- **Seccion "Analyze completeness"**: Cambiar el checklist segun tu proyecto. Ej: si no usas WebSockets, quitar ese check. Si usas GraphQL, agregar check de mutations/queries.
- **Tracker MCP**: Cambiar el prefix si no usas Jira (ej: Linear, GitHub Issues)

#### `/create-tickets` -- Crear tickets
**Archivo**: `.claude/commands/create-tickets.md`
**Que hace**: Lee artefactos OpenSpec y crea tickets en el tracker.
**Cuando se usa**: Despues de `/opsx:ff` cuando los artefactos estan listos.
**Personalizacion**:
- **Template del ticket**: Modificar campos (agregar "Story Points", quitar "Parent Epic")
- **Tracker MCP**: Adaptar al tracker que uses

#### `/commit` -- Commit + merge + transicion
**Archivo**: `.claude/commands/commit.md`
**Que hace**: Stage, commit, merge a develop (o PR para hotfix), transiciona ticket.
**Cuando se usa**: Al final de la implementacion, despues de evidencia.
**Personalizacion**:
- **Formato del commit message**: Cambiar el template (conventional commits, gitmoji, etc.)
- **Estrategia de merge**:
  - Default: feature -> merge directo a develop, hotfix -> PR a main
  - Alternativa: TODO via PR (cambiar seccion "Determine merge strategy")
- **Branch naming**: Cambiar patron (default: `feature/{ID}-{slug}`)
- **Transicion de ticket**: Cambiar estado destino (default: "QA Review")

#### `/evidence` -- Evidencia QA
**Archivo**: `.claude/commands/evidence.md`
**Que hace**: Genera archivo de evidencia con archivos modificados, pasos de verificacion, docs cross-team.
**Cuando se usa**: Despues de implementar y antes de commit.
**Personalizacion**:
- **Template de evidencia**: Modificar secciones del archivo `docs/evidence/{TICKET_ID}.md`
- **Docs cross-team**: Agregar/quitar secciones (ej: si no tienes APIs publicas, quitar endpoint docs)
- **Directorio de evidencia**: Cambiar de `docs/evidence/` a otro path

#### `/release` -- Release a main
**Archivo**: `.claude/commands/release.md`
**Que hace**: Busca tickets QA-approved, verifica evidencia, crea PR de develop a main.
**Cuando se usa**: Cuando hay tickets listos para produccion.
**Personalizacion**:
- **Status de QA**: Cambiar nombre del status ("QA Approved", "Ready for Production", etc.)
- **Branch strategy**: Cambiar source/target si no usas develop/main

---

### Commands independientes (NO afectan el pipeline)

Estos commands son atomicos -- no cambian el estado del pipeline SDD:

#### `/review-pr` -- Review de PR
**Archivo**: `.claude/commands/review-pr.md`
**Personalizacion**: Agregar/quitar dimensiones de analisis, cambiar formato de output.

#### `/test-plan` -- Plan de testing
**Archivo**: `.claude/commands/test-plan.md`
**Personalizacion**: Cambiar framework de testing, agregar tipos de test (visual, accessibility, etc.)

#### `/explain` -- Modo aprendizaje
**Archivo**: `.claude/commands/explain.md`
**Personalizacion**: Generalmente no se toca. Es generico.

#### `/generate-docs` -- Documentacion completa
**Archivo**: `.claude/commands/generate-docs.md`
**Personalizacion**: Cambiar que documentos se generan y donde se guardan.

#### `/update-docs` -- Actualizar docs
**Archivo**: `.claude/commands/update-docs.md`
**Personalizacion**: Cambiar la tabla de "que cambio -> que actualizar".

#### `/meta-prompt` -- Mejorar prompts
**Archivo**: `.claude/commands/meta-prompt.md`
**Personalizacion**: No se toca. Es generico.

---

### Commands OpenSpec (`/opsx:*`)

Estos 10 commands manejan el workflow de artefactos de OpenSpec:

| Command | Archivo | Que hace |
|---------|---------|----------|
| `/opsx:new` | `opsx/new.md` | Crear change nuevo (paso a paso) |
| `/opsx:ff` | `opsx/ff.md` | Crear change + todos los artefactos de una vez |
| `/opsx:continue` | `opsx/continue.md` | Crear siguiente artefacto de un change |
| `/opsx:apply` | `opsx/apply.md` | Implementar tasks de un change |
| `/opsx:verify` | `opsx/verify.md` | Verificar que la implementacion matchea los artefactos |
| `/opsx:archive` | `opsx/archive.md` | Archivar change completado |
| `/opsx:bulk-archive` | `opsx/bulk-archive.md` | Archivar multiples changes |
| `/opsx:explore` | `opsx/explore.md` | Explorar ideas sin commitear al pipeline |
| `/opsx:onboard` | `opsx/onboard.md` | Tutorial guiado del workflow |
| `/opsx:sync` | `opsx/sync.md` | Sincronizar delta specs a specs principales |

**Personalizacion**: Estos commands son **genericos** y normalmente no necesitan cambios. Funcionan con cualquier proyecto que tenga OpenSpec instalado.

---

## Anatomia de un command

Todo command sigue esta estructura:

```markdown
# Role                          <-- Quien es el agente (opcional pero recomendado)
Senior engineer for this project.

# Arguments                     <-- Que recibe como input
$ARGUMENTS -- Ticket ID or description

# Process                       <-- Pasos a seguir (el corazon del command)
## 1. Load context
## 2. Do the thing
## 3. Output result

# Rules                         <-- Restricciones (opcional)
- No new dependencies without approval
- Strict typing
```

**Variables disponibles**:
- `$ARGUMENTS` -- Lo que el usuario escribe despues del slash (ej: `/develop PROJ-123` -> `$ARGUMENTS` = `PROJ-123`)

---

## Resumen de personalizacion

| Nivel de cambio | Commands afectados |
|-----------------|-------------------|
| **Siempre personalizar** | `develop.md` (patrones de codigo) |
| **Personalizar si necesario** | `commit.md` (merge strategy), `enrich-ticket.md` (completeness checks), `evidence.md` (template), `menu.md` (tracker MCP) |
| **Raramente personalizar** | `plan-ticket.md`, `review-pr.md`, `test-plan.md`, `create-tickets.md`, `release.md` |
| **Nunca personalizar** | `explain.md`, `meta-prompt.md`, `opsx/*.md` |
