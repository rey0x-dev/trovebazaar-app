# TroveBazaar POS: frontend (`trovebazar-app`)

> Última actualización: 6 de diciembre de 2026.
> **Sin avances en el frontend desde el 27 de octubre de 2026.** Este archivo resume el proyecto, el estado en que quedó, el trabajo que se descartó por decisión del PM y las decisiones pendientes.
> Las líneas marcadas con **VERIFICAR** son cosas que no se pudieron confirmar: comprueba el repositorio antes de apoyarte en ellas.

---

## 1. Qué es el proyecto

TroveBazaar es un punto de venta (POS) web multi-sucursal para un negocio de **ropa de paca** (ropa de segunda mano).

- La mercancía **no se lleva por prenda**, sino por **nivel de precio** (por ejemplo "playeras a $50"). No hay inventario ni stock.
- Cada nivel de precio es un "producto" con un **código QR** que el vendedor escanea para armar el ticket.
- Toda venta queda asociada a la **sucursal** donde ocurrió.
- Hay dos vistas: **admin** (productos, sucursales, promociones, ventas, dashboard) y **vendedor** (móvil: escanear, carrito, cobro).

Documento de requerimientos de referencia: "TroveBazaar: alcance del demo" (22 de agosto de 2026).

### Reglas del negocio que condicionan la interfaz

| Tema | Regla |
|---|---|
| Sucursales | El campo `domain` se **renombró a `location`** y guarda el **municipio**. La ubicación **puede repetirse**; el **nombre** es el que **no** debe repetirse. |
| Archivar | Una sucursal o producto con ventas **no se elimina, se archiva**. |
| Ventas por sucursal | **No** son un campo de la sucursal: se consultarán desde la tabla de ventas más adelante. |
| Producto | Su identificador es corto, opaco, no secuencial y **nunca se reutiliza**. El QR solo contiene ese código; el precio lo resuelve el servidor al escanear. |
| Precios | El precio **incluye IVA** (16 %). Base = precio / 1.16 (no restar 16 %). Ejemplo: $150 -> base $129.31, IVA $20.69. |
| Redondeo | Una sola vez, al peso, sobre el total del ticket. |
| Dinero | **Enteros en centavos** (`$150.00` = `15000`). Nunca decimales. |
| Zona horaria | El día calendario del negocio es `America/Mexico_City`. |
| Promociones | Por sucursal, automáticas, una sola activa por producto (porcentaje o 2x1). |
| Demo | Acceso abierto, sin contraseñas; los datos de ejemplo se restauran periódicamente. |

**Contradicción sin resolver (importante para Productos):** el documento de requerimientos dice **precios globales**; el README del backend describe **precios por sucursal** y sesiones de caja. Aclararlo con el equipo antes de modelar Productos.

---

## 2. Estado actual

### Alcance de la tarea asignada
Desarrollar la **interfaz de Sucursales y de Productos** del panel de admin.

### PR integrados en GitHub (todos fusionados)
| PR | Título | Fecha |
|---|---|---|
| #1 | estructura de proyecto | 7 oct |
| #2 | feat: configura TanStack Router, Tailwind v4 y alias @ | 13 oct |
| #3 | Configuracion de TankStack Router, alias @, Shadcn/ui (Radix, Nova) y prueba con botones | 20 oct |
| #4 | Feat/msw branches schema | 20 oct |
| #5 | feat: formulario de alta de sucursal con validación y mutación | 26 oct |

Los primeros PR fueron hacia `main` y los siguientes hacia **`development`**, que es la rama de integración actual (**VERIFICAR** cuál PR fue a cuál rama). Ramas existentes: `main` (por defecto), `development`, `uriel-development`, `feat/msw-branches-schema`, `docs/claude-md`.

### Lo que está hecho y se conserva
- Proyecto base, enrutamiento, Tailwind, shadcn/ui y layout de admin (PR #1 a #3; ver sección 4).
- MSW con datos de sucursales y esquema Zod de `Branch` (PR #4). Es el commit desde el que se decidió reiniciar.
- **VERIFICAR:** el PR #5 (formulario de alta) se fusionó el 26 de octubre, un día antes de la reunión. Comprueba con `git log` si `development` todavía lo contiene o si se revirtió al reiniciar. Lo que se describe más abajo como "trabajo descartado" puede estar, en parte, ya integrado en `development`.

### Reinicio decidido por el PM (reunión del 27 de octubre de 2026)
El equipo decidió **reiniciar el frontend desde el commit** `feat: agrega MSW con datos de sucursales y esquema Zod de Branch`. El primer cambio acordado: **los datos mock deben estar en `branches.tsx`** (la página de Sucursales), en lugar de en handlers de MSW.

Estado del código en ese commit (según el historial de trabajo):
- Existe: MSW configurado (plugin `msw/vite`, `src/mocks/handlers.ts` con un `GET /api/branches`, `src/mocks/data/branches.ts`), `src/features/branches/schemas.ts` con el **contrato original del mock** (no el del backend), y los cambios de `vite.config.ts`, `main.tsx` y `tsconfig.app.json`.
- **Todavía no existen:** `client.ts`, `api.ts`, `queries.ts`, `providers.tsx`, las tarjetas, el formulario ni la conexión con el backend.

**VERIFICAR:** si el reinicio ya se aplicó (`git log --oneline`) y si existe una rama de respaldo con el trabajo completo (se sugirió `respaldo/frontend-completo`).

### Propuestas del PM (pendientes de aplicar)

El PM quiere **menos archivos**. Propuestas y valoración técnica (son recomendaciones, no decisiones):

| Propuesta | Valoración |
|---|---|
| `client.ts` con la conexión a la API (URL base, cabeceras, errores) | Viable y recomendable. Es el lugar natural para añadir el JWT cuando haya autenticación. |
| Unir `api.ts` y `queries.ts` | Viable y razonable: cambian juntos. Dejar las llamadas a la API como funciones **no exportadas** dentro de `queries.ts`. |
| Lógica de queries "en `branch.tsx`" | **No recomendada si se refiere a la página de la ruta**: crea dependencia circular (la ruta importa `BranchForm`, que importaría los hooks de la ruta) y acopla el dashboard a la página de Sucursales. Aclarar qué se busca; unir `api.ts` y `queries.ts` ya reduce archivos. |
| Axios en vez de `fetch` | Viable; el beneficio real llegará con autenticación (interceptores). Ver advertencia de seguridad abajo. |
| `VITE_API_URL` en `.env.development` | Viable con el valor **`/api`** (pasa por el proxy y MSW sigue funcionando). Con `http://localhost:8080` se salta el proxy y el backend necesita CORS. |
| Desarrollar sin handlers de MSW | Viable para Sucursales (el backend ya existe). No para Productos ni Ventas hasta que el backend los tenga. |
| Mocks en `branches.tsx` | Decidido en la reunión. Sirve para maquetar; no prueba cliente HTTP, esquemas, estados de carga/error ni escrituras. |

**Advertencia de seguridad sobre Axios:** en marzo de 2026 el paquete fue comprometido (versiones maliciosas **1.14.1** y **0.30.4**; últimas legítimas previas 1.14.0 y 0.30.3; correcciones posteriores, según una fuente, desde 1.14.2). Si se usa: comprobar la versión instalada, fijar el número exacto en `package.json` (sin `^`) y versionar `bun.lock`.

### Trabajo descartado por la decisión de reiniciar

Todo lo siguiente se construyó **después** del commit de reinicio y quedó fuera de la rama de trabajo. Se describe para poder recuperarlo o rehacerlo (idealmente desde la rama de respaldo, si existe):

| Pieza | Qué era |
|---|---|
| `shared/api/client.ts` | `request()` con `fetch`, `ApiError`, lectura de `errorMessage` del backend y `safeParse` + `z.prettifyError` para detectar diferencias de contrato. |
| `features/branches/api.ts` y `queries.ts` | `useBranches`, `useCreateBranch` (invalida la caché con `await`), clave de caché `["branches"]`. |
| `app/providers.tsx` | `QueryClientProvider` (cliente fuera del componente, `retry: false`) + `RouterProvider`. |
| `shared/lib/money.ts` y `date.ts` | `formatMXN` (centavos a pesos) y `formatShortDate` (zona `America/Mexico_City`). |
| Componentes shadcn | `card`, `badge`, `field`, `input`. |
| `BranchCard` | Tarjeta de sucursal (nombre, ubicación, estado, fecha de alta/archivo). |
| `BranchForm` | Formulario de alta con React Hook Form + Zod: `Controller` + `Field`; el nombre duplicado se asigna al campo con `form.setError`. |
| `createBranchSchema` | Esquema de envío (nombre 5 a 50 caracteres, ubicación 2 a 60, con `trim`). |
| Handler `POST` de MSW | Rechaza nombres duplicados comparando sin mayúsculas ni acentos (`normalize("NFD")`). |
| Alineación con el backend | Esquema con `branchId`, `ACTIVO`/`ARCHIVADO`, `creationDate`; mocks con la forma real; proxy de Vite hacia `http://localhost:8080`; interruptor `VITE_USE_MOCKS`. |
| Archivar y reactivar | Diseño acordado (confirmación al archivar, `onSettled` para invalidar, mensajes en español, `AlertDialog`). **Nunca se implementó ni se revisó.** |
| Guía técnica en PDF | Documento de ~27 páginas con todo lo anterior (puede no estar en el repositorio). |

**Qué se aprendió de ese trabajo (sigue siendo válido):** el contrato real del backend (sección 5), el diagnóstico del `403` por CSRF y los hallazgos para el equipo del backend. No dependen del código descartado.

---

## 3. Stack y comandos

| Capa | Tecnología |
|---|---|
| Gestor de paquetes | **Bun** |
| Build / dev server | Vite 8 |
| UI | React 19, TypeScript 6 |
| Estilos | Tailwind CSS v4 (plugin de Vite, sin `tailwind.config`) |
| Componentes | shadcn/ui (Radix UI, preset **Nova**, color base `stone`), iconos `lucide-react` |
| Rutas | TanStack Router (por archivos, `autoCodeSplitting`) |
| Datos del servidor | TanStack Query |
| Formularios | React Hook Form + `@hookform/resolvers` + Zod 4 |
| Simulación de API | MSW 3 (plugin `msw/vite`) |
| Pendientes del stack | Zustand (carrito), Recharts (dashboard), `@zxing/browser` (escaneo con `BarcodeDetector`) |

```powershell
bun run dev      # servidor de desarrollo (http://localhost:5173)
bun run build    # tsc -b + vite build: revisa tipos
bun run lint     # ESLint
bunx --bun shadcn@latest add <componente>   # agrega un componente a src/shared/ui
```

**Entorno de trabajo:** Windows, **PowerShell**, Docker Desktop, Node (Vite corre sobre Node), Git. En PowerShell, `curl` es un alias: usar `curl.exe`. Los bloques de varias líneas pegados a la terminal pueden romperse: preferir **un comando por bloque**.

### Antes de cada commit
```powershell
bun run build
bun run lint
git branch --show-current    # NO estar en main
git add .
git status                   # no deben aparecer .env.development.local ni scratch.ts
```

---

## 4. Estructura y convenciones del frontend

### Carpetas (organización por área de negocio)
```
src/
  main.tsx                 arranque (MSW solo en desarrollo)
  routeTree.gen.ts         GENERADO por el plugin: se versiona, NO se edita
  styles/index.css         Tailwind + tema shadcn + tokens propios
  app/                     router.tsx, providers.tsx, layouts/admin-layout.tsx
  routes/                  UNA ruta por archivo (el nombre define la URL)
    __root.tsx, index.tsx (redirige a /admin)
    admin/                 route.tsx (layout), index, sales, products, promotions, branches
    sell/index.tsx         vista de vendedor (marcador)
  features/<area>/         schemas, consultas, componentes de cada área de negocio
  shared/
    api/                   cliente HTTP
    lib/                   cn(), utilidades (dinero, fechas)
    ui/                    componentes de shadcn y PageHeader
  mocks/                   MSW
```
Carpetas vacías llevan un `.gitkeep` (Git no versiona carpetas vacías); se borra cuando la carpeta recibe su primer archivo.

### Reglas de código
- **Alias `@` -> `src/`** en Vite y en `tsconfig` (`paths` va en `tsconfig.app.json`; `baseUrl: "."` en `tsconfig.json` lo exige la CLI de shadcn).
- **Estilo:** sin punto y coma, comillas dobles, sangría de 2 espacios. Texto de la interfaz **en español**; URLs y código en inglés (`/admin/branches`).
- **`tsconfig`:** `verbatimModuleSyntax` (usar `import type`), `erasableSyntaxOnly` (**prohíbe** `constructor(public x)`: asignar los campos a mano), `noUnusedLocals` (un import sin usar es error de build).
- **Colores:** solo **tokens del tema** (`bg-background`, `text-muted-foreground`, `bg-primary`, `bg-sidebar`, `bg-warning`...). Nunca colores fijos (`bg-gray-100`) ni el nombre de la variable (`--background`) como clase. En `:root` se define el valor; en `@theme inline` se conecta con Tailwind.
- **Tokens propios:** `--warning` y `--warning-foreground` (avisos). Verde de marca `--primary: #0b6b4f`; fondo `--background: #f4f4f2`; activo `--accent: #e3f1ec`.
- **Rutas:** `createFileRoute` solo en archivos de `src/routes`. Los `Link` son **tipados**: guardar la ruta completa (`to: LinkProps["to"]`), no armarla con una plantilla de texto. `__root.tsx` es la ruta raíz; `route.tsx` dentro de una carpeta es el **layout** de esa carpeta.
- **Lo común va en el layout; lo de una pantalla, en su ruta** (una vez salieron tarjetas de sucursales en todas las páginas por ponerlas en el layout).
- **Un solo `<h1>` por página:** usar `PageHeader` (`title`, `description?`).
- **Enlaces activos:** variante `data-[status=active]` de Tailwind (con `activeProps` hay conflicto de clases de color); `activeOptions={{ exact: true }}` solo para el Dashboard.
- **`Button asChild`** con `Link` para botones que navegan (no meter un enlace dentro de un `<button>`).
- **Lint:** la regla `react-refresh/only-export-components` está **apagada solo** en `src/routes/**` y `src/shared/ui/**` (ahí exportar `Route` o `buttonVariants` es intencional).
- **Formularios:** patrón vigente de shadcn: `Controller` + `Field` / `FieldLabel` / `FieldError` (el componente `Form` está en desuso).
- **Datos del servidor:** `QueryClient` creado **fuera** del componente; invalidar con `await` dentro de `onSuccess` para que el botón siga "pendiente" hasta que la lista se actualice; los textos de error mostrados al usuario, en español (los del backend vienen en inglés).
- **Dinero:** `formatMXN(cents)` con `Intl.NumberFormat("es-MX")`, formateador creado una vez a nivel de módulo. **Fechas:** `formatShortDate(iso)` con `timeZone: "America/Mexico_City"`.
- Un componente de producción **nunca** importa de `mocks/`. Los mocks sí pueden importar tipos de `features/`.

### Variables de entorno
| Archivo | Uso |
|---|---|
| `.env.development` | Valores por defecto del equipo (se sube a Git). |
| `.env.development.local` | Valores personales (Git lo ignora). |
| `VITE_USE_MOCKS` | `"true"` activa MSW (llega como **texto**; se compara con `"true"`). |

Vite lee los `.env` **solo al arrancar**: reiniciar `bun run dev` tras cambiarlos. Las variables expuestas al navegador deben empezar por `VITE_` y se **incrustan al compilar** (no son configuración en tiempo de ejecución).

---

## 5. Backend (`trovebazaar-api`)

Repositorio aparte (lo desarrolla otra persona). Java 21, Spring Boot 4, Maven, PostgreSQL (Flyway), Spring Data JPA, Spring Security. Su README lista como repositorio relacionado `rey0x-dev/trovebazaar-pos` (el frontend; hoy se llama `trovebazar-app`).

### Cómo levantarlo
```powershell
git clone <URL-del-repo-del-backend>
cd trovebazaar-api
Copy-Item .env.template .env      # rellenar valores (solo para tu máquina)
docker compose up -d --build      # la primera vez tarda (Maven descarga dependencias)
docker compose logs api --tail 30 # buscar "Started ... in X seconds"
```
- `docker-compose.yml`: servicios `db` (PostgreSQL) y `api` (puerto **8080**). Sin `.env`, Compose se detiene con "env file ... not found".
- Variables del `.env`: `POSTGRES_DB_USER`, `POSTGRES_DB_PASSWORD`, `POSTGRES_DB_NAME`, `DB_PORT`. `application.properties` incluye `spring.config.import=optional:file:.env[.properties]`, así que Spring lee el **mismo** archivo.
- Nunca subir `.env` ni contraseñas.

### Rutas de sucursales (`BranchController`)
`POST /api/branches`, `GET /api/branches` (activas y archivadas), `GET /api/branches/active`, `GET /api/branches/archived`, `PUT /api/branches/{id}`, `PUT /api/branches/{id}/archive`, `PUT /api/branches/{id}/reactivate`.

### Contrato real (leído del código y probado el 24 de octubre de 2026)
| Concepto | Backend |
|---|---|
| Respuesta (`BranchResponse`) | `branchId` (número), `name`, `status`, `location`, `creationDate`, `archivedAt` |
| Estado | `"ACTIVO"` / `"ARCHIVADO"` |
| Ventas y promociones | **No existen** en la sucursal |
| Fechas | `OffsetDateTime` ISO 8601; `creationDate` llega **`null`** en la respuesta del `POST` |
| Nombre | Se normaliza en el servidor (`"toluca"` -> `"Toluca"`); columna de 50 caracteres; único |
| Nombre duplicado | **400** con `{"errorMessage", "errorTimestamp", "errors", "status"}` (no 409, no Problem Details) |
| Ubicación | Columna de 255 caracteres |

### Hallazgos para el equipo del backend (por comunicar o confirmar)
1. **CSRF** sigue activo: `GET` funciona pero `POST`/`PUT` dan **403**, aunque `SecurityConfig` use `anyRequest().permitAll()`. Con `.csrf(csrf -> csrf.disable())` el `POST` respondió 201 (prueba local). **La decisión es del dueño del backend** (hay cookie `httpOnly` prevista para el refresh token). **No subir ese cambio desde una copia local.**
2. El `Location` del `POST` sale duplicado (`/api/branches/api/branches/1`): basta `.path("/{id}")`.
3. `@Size(message = ...)` en `CreateBranchRequest` **no define `max`**, así que no valida longitud.
4. `creationDate` llega `null` en el `POST` (columna `insertable = false`, entidad sin refrescar; `@CreationTimestamp` importado pero sin usar).
5. El duplicado responde 400 (se propone 409) y el README promete Problem Details pero el formato es propio.
6. `springdoc` y `actuator` **no están en el `pom.xml`** (404 en Swagger y `/actuator/health`): el contrato solo se lee del código.
7. Por confirmar: cómo normaliza `TextNormalizer` (mayúsculas y acentos) y qué trae `errors` en una validación fallida.

**VERIFICAR:** esto es del 24 de octubre; el backend pudo cambiar desde entonces (hace más de un mes).

### Diagnóstico rápido de conexión
| Síntoma | Significado |
|---|---|
| Vite: `http proxy error ... ECONNREFUSED` | Backend detenido: `docker compose up -d` en `trovebazaar-api`. |
| 403 en un `GET` | La seguridad bloquea la ruta. |
| 403 solo en `POST`/`PUT` | CSRF. |
| 404 "Whitelabel Error Page" | La ruta no existe (la seguridad ya deja pasar). |
| "Respuesta inesperada de /api/..." en consola | La respuesta no cumple el esquema de Zod; el mensaje dice qué campo. |
| `[MSW] Mocking enabled.` en consola | Estás con mocks; la petición no llega al backend. |
| Un cambio en el backend "no hace nada" | Mirar el final de `docker compose up --build`: si falla la compilación, Docker deja corriendo la imagen anterior. |

---

## 6. Referencia: patrones del trabajo descartado

Útiles para rehacer las piezas conservando el contrato real del backend.

```ts
// features/branches/schemas.ts (contrato del backend)
export const branchSchema = z.object({
  branchId: z.number().int(),
  name: z.string(),
  status: z.enum(["ACTIVO", "ARCHIVADO"]),
  location: z.string(),
  creationDate: z.iso.datetime({ offset: true }).nullable(),
  archivedAt: z.iso.datetime({ offset: true }).nullable(),
})
export const branchListSchema = z.array(branchSchema)
export type Branch = z.infer<typeof branchSchema>

export const createBranchSchema = z.object({
  name: z.string().trim().min(5, "Escribe al menos 5 caracteres")
    .max(50, "El nombre no puede superar los 50 caracteres"),
  location: z.string().trim().min(2, "Escribe al menos 2 caracteres")
    .max(60, "La ubicación no puede superar los 60 caracteres"),
})
export type CreateBranchInput = z.infer<typeof createBranchSchema>
```

```ts
// shared/api/client.ts
import { z } from "zod"

export class ApiError extends Error {
  status: number
  constructor(status: number, message: string) {
    super(message)
    this.name = "ApiError"
    this.status = status
  }
}

type ProblemDetails = { title?: string; detail?: string; errorMessage?: string }

async function readProblem(res: Response): Promise<ProblemDetails | null> {
  try {
    return (await res.json()) as ProblemDetails
  } catch {
    return null
  }
}

export async function request<S extends z.ZodType>(
  path: string,
  schema: S,
  init?: RequestInit,
): Promise<z.infer<S>> {
  const res = await fetch(path, init)
  if (!res.ok) {
    const problem = await readProblem(res)
    const message =
      problem?.errorMessage ?? problem?.detail ?? problem?.title ?? `Error ${res.status}`
    throw new ApiError(res.status, message)
  }
  const parsed = schema.safeParse(await res.json())
  if (!parsed.success) {
    console.error(`Respuesta inesperada de ${path}:\n${z.prettifyError(parsed.error)}`)
    throw new ApiError(502, "La respuesta del servidor no tiene el formato esperado")
  }
  return parsed.data
}
```

```ts
// features/branches/queries.ts (api.ts unido, como pide el PM)
const BRANCHES_KEY = ["branches"] as const

function fetchBranches() {
  return request("/api/branches", branchListSchema)
}

function createBranch(values: CreateBranchInput) {
  return request("/api/branches", branchSchema, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(values),
  })
}

export function useBranches() {
  return useQuery({ queryKey: BRANCHES_KEY, queryFn: fetchBranches })
}

export function useCreateBranch() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: createBranch,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: BRANCHES_KEY })
    },
  })
}
```

Proxy de Vite (desarrollo): `server: { proxy: { "/api": "http://localhost:8080" } }` (sin `changeOrigin`).

Decisión de contrato tomada en el trabajo descartado: **el frontend usa los mismos nombres de campo que el backend**, sin capa de traducción (`branchId`, `status` `ACTIVO`/`ARCHIVADO`, `creationDate`). Ventas y promociones se quitaron de la sucursal. La tarjeta decide qué mostrar según el **estado**, no según el valor.

---

## 7. Cómo ayudar al desarrollador

- Es desarrollador full-stack con experiencia previa en HTML/CSS/JS, React básico, SQL Server y .NET; el frontend con este stack es relativamente nuevo para él.
- Forma de trabajo habitual: **ejemplo pequeño -> ejercicio con requisitos claros -> revisión de su código**. Al revisar: corregir y explicar el porqué **sin reescribir el archivo entero**; señalar primero lo que rompe una invariante del dominio y después el estilo.
- Explicar qué hace cada comando que se le pida ejecutar. Milestones pequeños.
- Antes de cambiar el backend o de proponer cambios de contrato, recordar que ese repositorio **no es suyo**: las decisiones de seguridad (CSRF, CORS, autenticación) las toma el dueño del backend.

---

## 8. Siguientes pasos sugeridos

1. Confirmar con `git log --oneline` el estado real de `development` (¿incluye el PR #5?) y si existe la rama de respaldo.
2. Aclarar con el PM el **objetivo del reinicio**: ¿que todos puedan correr el frontend **sin backend** (mocks en la página) o conectarlo ya al backend real? De eso dependen los demás cambios.
3. Aplicar los cambios que se confirmen: `queries.ts` unido, `client.ts` con la conexión, `VITE_API_URL=/api`, y Axios solo si se confirma (con las precauciones de la sección 2).
4. Recuperar o rehacer, en este orden: tarjetas de sucursales, formulario de alta, archivar y reactivar (con confirmación al archivar), edición y filtros activas/archivadas.
5. **Productos:** antes de modelarlo, confirmar si el backend ya tiene el módulo y aclarar precios globales vs. por sucursal. Función pendiente: `splitIva` (vista previa "Base $129.31 · IVA $20.69").
6. Actualizar el texto de la descripción de Sucursales (todavía habla de dominios).

### Dependencias instaladas que aún no se usan
`react-hook-form` y `@hookform/resolvers` (formularios); pendientes `zustand`, `recharts`, `@zxing/browser`.

### Archivos que no deben subirse
`.env`, `.env.development.local`, `scratch.ts` (pruebas locales) y cualquier cambio de prueba del backend (como CSRF desactivado).
