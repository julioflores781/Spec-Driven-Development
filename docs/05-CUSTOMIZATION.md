# 05 -- Guia de Personalizacion por Proyecto

## Proceso de setup (10 minutos)

### Paso 1: Copiar el template

Copiar toda la estructura a tu proyecto. Si ya tienes archivos AI anteriores (V4), hacer backup primero.

### Paso 2: Configurar CLAUDE.md (5 min)

Este es el archivo mas importante. Reemplazar todos los `{{PLACEHOLDERS}}`:

```markdown
## Architecture
**Stack**: NestJS 10.3.9 + TypeScript 5.5 + MongoDB (Prisma 5.x)  <-- tu stack real
**API**: REST API con prefijo /api. URL: localhost:4444             <-- tu API
**Auth**: Auth0 + Passport JWT                                      <-- tu auth
...
```

Ver [01-CLAUDE-MD.md](./01-CLAUDE-MD.md) para guia completa de cada seccion.

### Paso 3: Configurar project-profile.md (3 min)

Abrir `.ai-internal/project-profile.md` y llenar los campos:

```markdown
# Proyecto: Pala-Padel-Backend
# Tipo: backend
# Framework: NestJS 10.3.9
# Lenguaje: TypeScript 5.5
# Tracker: Jira
# Tracker Project Key: PALA
# MCP Atlassian: available (prefix: mcp__claude_ai_Atlassian__)
...
```

### Paso 4: Configurar openspec/config.yaml (2 min)

Llenar la seccion `context` con tu stack:

```yaml
context: |
  # Pala-Padel-Backend
  ## Tech Stack
  - NestJS 10.3.9 (TypeScript 5.5)
  - MongoDB via Prisma 5.x ORM
  ...
```

### Paso 5: Ajustar permisos (30 seg)

Editar `.claude/settings.local.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npx *)",
      "Bash(git *)",
      "Bash(openspec *)"
    ]
  }
}
```

Agregar los comandos que tu proyecto necesita (ej: `Bash(docker *)`, `Bash(python *)`, etc.)

---

## Recetas por tipo de proyecto

### NestJS Backend

**CLAUDE.md**:
```markdown
**Stack**: NestJS {{version}} + TypeScript {{version}} + {{DB}} (Prisma {{version}})
**API**: REST API con prefijo /api + WebSockets
**Auth**: Auth0 + Passport JWT
**Validation**: class-validator (DTOs) + Joi (env vars)
```

**develop.md** -- Agregar patrones:
```markdown
### Data fetching
@Injectable()
export class ResourceService {
  constructor(private prisma: PrismaService) {}
  async findAll() { return this.prisma.resource.findMany(); }
}

### Controller structure
@Controller('resource')
@UseGuards(AuthGuard('jwt'))
export class ResourceController { ... }

### DTOs
export class CreateResourceDto {
  @IsString() @IsNotEmpty() name: string;
}
```

---

### Next.js / React Frontend

**CLAUDE.md**:
```markdown
**Stack**: Next.js {{version}} + TypeScript + {{DB}}
**API**: App Router (RSC + Server Actions) | API Routes
**Auth**: NextAuth.js v5
**State**: Zustand (client) + React Query (server)
**Styling**: Tailwind CSS + shadcn/ui
```

**develop.md** -- Agregar patrones:
```markdown
### Data fetching (Server Component)
async function Page() {
  const data = await db.resource.findMany();
  return <ResourceList items={data} />;
}

### Client Component
'use client';
export function ResourceCard({ resource }: Props) {
  const { data } = useQuery({ queryKey: ['resource'], queryFn: fetchResources });
}

### Server Action
'use server';
export async function createResource(formData: FormData) {
  const parsed = schema.parse(Object.fromEntries(formData));
  await db.resource.create({ data: parsed });
  revalidatePath('/resources');
}
```

---

### Django Backend

**CLAUDE.md**:
```markdown
**Stack**: Django {{version}} + Python {{version}} + PostgreSQL
**API**: Django REST Framework
**Auth**: JWT via djangorestframework-simplejwt
**Validation**: DRF Serializers
**Testing**: pytest + pytest-django
```

**develop.md** -- Agregar patrones:
```markdown
### Model
class Resource(models.Model):
    name = models.CharField(max_length=255)
    created_at = models.DateTimeField(auto_now_add=True)

### Serializer
class ResourceSerializer(serializers.ModelSerializer):
    class Meta:
        model = Resource
        fields = '__all__'

### ViewSet
class ResourceViewSet(viewsets.ModelViewSet):
    queryset = Resource.objects.all()
    serializer_class = ResourceSerializer
    permission_classes = [IsAuthenticated]
```

---

### Express / Fastify Backend

**CLAUDE.md**:
```markdown
**Stack**: Express {{version}} + TypeScript + PostgreSQL (Drizzle ORM)
**API**: REST API con prefijo /api/v1
**Auth**: Passport.js + JWT
**Validation**: Zod schemas
**Testing**: Vitest
```

---

## Personalizacion avanzada

### Cambiar el flujo de commits

**Escenario**: "En mi proyecto TODO va por PR, nunca merge directo"

Editar `.claude/commands/commit.md`, seccion "Determine merge strategy":

```markdown
## 3. Determine merge strategy

### ALL branches -> PR
Always create a PR regardless of branch type:
```bash
gh pr create --base develop --title "{type}: {description}" --body "..."
```
Register: `sdd_register_merge({ type: "pr", targetBranch: "develop" })`
```

---

### Cambiar formato de evidencia

**Escenario**: "Quiero mas detalle en la evidencia, incluyendo screenshots"

Editar `.claude/commands/evidence.md`, seccion "Generate evidence file":

Agregar secciones al template:
```markdown
## Screenshots
| Screen | Before | After |
|--------|--------|-------|
| {name} | {desc} | {desc} |

## Performance Impact
- Response time: {before} -> {after}
- DB queries: {before} -> {after}

## Security Checklist
- [ ] No secrets exposed
- [ ] Input validation added
- [ ] Auth guards in place
```

---

### Cambiar idioma de los artefactos

**Escenario**: "Quiero todo en ingles, no en espanol"

1. En `CLAUDE.md`, seccion Standards > Language:
   ```markdown
   | Tickets | English |
   ```

2. En `.ai-internal/project-profile.md`:
   ```markdown
   # Idioma tecnico: English
   # Idioma tickets: English
   ```

3. En `.claude/commands/menu.md`: Traducir las opciones del menu y mensajes

---

### Desactivar el pipeline SDD completo

**Escenario**: "Solo quiero los commands individuales, no el pipeline con estados"

Opcion 1: Eliminar `.mcp.json` y `.ai-internal/mcp-server/`. Los commands `/develop`, `/review-pr`, `/evidence`, etc. siguen funcionando de forma independiente. Solo `/menu` pierde la maquina de estados.

Opcion 2: Simplificar `menu.md` para que sea un menu simple sin `sdd_*` calls.

---

### Agregar integracion con otro tracker (Linear, GitHub Issues)

En `.claude/commands/menu.md` y `enrich-ticket.md`:
- Reemplazar `mcp__claude_ai_Atlassian__getJiraIssue` con el MCP prefix de tu tracker
- Cambiar field names segun la API del tracker
- Actualizar `.ai-internal/project-profile.md`:
  ```markdown
  # Tracker: Linear
  # MCP Linear: available (prefix: mcp__linear__)
  ```

---

## Checklist de personalizacion completa

- [ ] `CLAUDE.md` -- Todos los placeholders reemplazados
- [ ] `.ai-internal/project-profile.md` -- Todos los campos llenados
- [ ] `openspec/config.yaml` -- Context con tu stack
- [ ] `.claude/settings.local.json` -- Permisos correctos
- [ ] `.claude/commands/develop.md` -- Patrones de codigo de tu proyecto
- [ ] `.claude/commands/commit.md` -- Verificar merge strategy
- [ ] `.claude/commands/enrich-ticket.md` -- Checklist de completeness
- [ ] `.claude/commands/evidence.md` -- Template de evidencia
- [ ] `.claude/commands/menu.md` -- Tracker MCP prefix
- [ ] `.bootstrap-meta.json` -- project_name y framework
- [ ] OpenSpec instalado (`openspec --version`)
