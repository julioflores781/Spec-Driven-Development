# 01 -- CLAUDE.md: Fuente Unica de Verdad

## Que es?

`CLAUDE.md` es el archivo principal que Claude Code lee al inicio de cada conversacion. Contiene TODO lo que el AI necesita saber sobre tu proyecto: arquitectura, stack, estandares, patrones, variables de entorno, y referencia de comandos.

**Antes (V4)** esta informacion estaba dispersa en 6 archivos. **Ahora** todo vive aqui.

## Ubicacion

```
proyecto/
└── CLAUDE.md    <-- raiz del proyecto
```

## Secciones y como llenarlas

### 1. Commands (obligatorio)

Los comandos de shell que usa el proyecto. Claude los usa para buildear, testear, etc.

```markdown
## Commands

```bash
npm run dev             # Start development server
npm run build           # Build for production
npm run test            # Run tests
npm run lint            # Lint
npm run format          # Format code
npm run db:push         # Push schema to DB
npm run db:seed         # Seed database
```
```

**Que poner**: Todos los scripts de `package.json` (o `Makefile`, `pyproject.toml`, etc.) que son relevantes para desarrollo.

---

### 2. Architecture (obligatorio)

Describe el stack y la estructura de alto nivel.

```markdown
## Architecture

**Stack**: NestJS 10.3.9 + TypeScript 5.5 + MongoDB (Prisma 5.x)
**API**: REST API con prefijo /api + WebSockets. URL: localhost:4444
**Auth**: Auth0 + Passport JWT
**Validation**: class-validator (DTOs) + Joi (env vars)
**Cloud**: AWS S3 (media) + AWS SES (email) + Firebase (push)
**Testing**: Jest
```

**Campos clave**:
- **Stack**: Framework + lenguaje + base de datos
- **API**: Tipo de API, prefijos, puertos
- **Auth**: Metodo de autenticacion
- **Validation**: Librerias de validacion
- **Cloud**: Servicios cloud que usa
- **Testing**: Framework de tests

---

### 3. Adding a New Resource (recomendado)

Receta paso a paso para agregar un nuevo modulo/componente/recurso. Esto es lo que Claude sigue cuando crea codigo nuevo.

```markdown
### Adding a New Resource
1. Crear modulo: `src/{resource}/{resource}.module.ts`
2. Service: `src/{resource}/{resource}.service.ts` (inyectar PrismaService)
3. Controller: `src/{resource}/{resource}.controller.ts` (decoradores Swagger)
4. DTOs: `src/{resource}/dto/create-{resource}.dto.ts`
5. Registrar en `src/app.module.ts` imports
```

**Adaptar a tu framework**:
- **NestJS**: module + service + controller + DTOs
- **Next.js**: page + API route + components + hooks
- **Django**: app + model + serializer + views + urls
- **Express**: router + controller + model + middleware

---

### 4. Key Patterns (recomendado)

Describe los patrones que tu proyecto ya usa. Claude los replica en codigo nuevo.

```markdown
### Key Patterns
- Data layer: Prisma ORM con MongoDB. Servicios inyectan PrismaService
- Validation: DTOs con class-validator decoradores. Pipe global ValidationPipe
- Routing: Decoradores NestJS @Controller(), @Get(), @Post()
- Error handling: PrismaClientExceptionFilter + BadRequestException
- Pagination: Helper createPaginator en src/common/pagination/
- Auth guard: @UseGuards(AuthGuard('jwt')) + @GetUser() decorator
```

**Por que importa**: Sin esta seccion, Claude inventa patrones. Con ella, sigue los que ya existen.

---

### 5. Standards (obligatorio)

Absorbe lo que antes estaba en `AGENTS.md` + `base-standards.mdc`.

```markdown
## Standards

### Core Principles
- Small, focused changes -- never rewrite working code
- Strict typing -- no `any`
- Consistent naming conventions
- Check existing patterns before creating new ones

### Language
| Context | Language |
|---------|----------|
| Code, comments, commits, docs | English |
| User-facing text | Spanish |
| Tickets | Spanish |

### Naming Conventions
| Element | Convention | Example |
|---------|-----------|---------|
| File | kebab-case | `user-auth.service.ts` |
| Class | PascalCase | `UserAuthService` |
| Function | camelCase | `getUserById` |
| Directory | kebab-case | `user-auth/` |
```

---

### 6. Key Files (recomendado)

Mapa de archivos importantes para que Claude sepa donde buscar.

```markdown
## Key Files
| File | Purpose |
|------|---------|
| `src/app.module.ts` | Root module |
| `src/main.ts` | Bootstrap |
| `prisma/schema.prisma` | Database schema |
| `src/auth/` | Auth strategies |
| `src/common/` | Shared utilities |
```

---

### 7. Environment Variables (recomendado)

```markdown
## Environment Variables
| Variable | Required | Description |
|----------|----------|-------------|
| `NODE_ENV` | Yes | development / production / test |
| `PORT` | Yes | Server port (default: 4444) |
| `DATABASE_URL` | Yes | MongoDB connection string |
```

---

### 8. Workflow Reference (no modificar)

Esta seccion lista todos los `/slash` commands disponibles. Viene pre-configurada en el template y no necesita cambios a menos que agregues commands nuevos.

---

## Checklist de configuracion

- [ ] Reemplazar TODOS los `{{PLACEHOLDERS}}`
- [ ] Llenar seccion Commands con scripts reales
- [ ] Describir Architecture con tu stack real
- [ ] Agregar receta "Adding a New Resource" para tu framework
- [ ] Documentar Key Patterns con patrones reales de tu proyecto
- [ ] Definir Standards (principios, lenguaje, naming)
- [ ] Mapear Key Files de tu proyecto
- [ ] Listar Environment Variables

## Errores comunes

| Error | Consecuencia | Solucion |
|-------|-------------|----------|
| Dejar `{{PLACEHOLDERS}}` | Claude no sabe tu stack | Reemplazar todos |
| No poner Key Patterns | Claude inventa patrones | Documentar los existentes |
| Copiar patterns de otro proyecto | Codigo inconsistente | Usar patterns de TU proyecto |
| Seccion Commands vacia | Claude no puede buildear/testear | Copiar de package.json |
