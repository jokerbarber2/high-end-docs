# [Nombre de la funcionalidad]

> Copia este archivo, renómbralo y reemplaza los `TODO` con contenido real. No dejes secciones vacías: si no aplica escribe `—`.

## Ruta

`/ruta/aqui` — (o `interno`, si no es navegable directamente)

## Funcional

### Descripción
Qué hace esta pantalla / feature en 2-4 líneas. ¿Qué problema resuelve para la barbería?

### Flujos
1. Paso 1 del happy path (qué ve el usuario, qué hace).
2. Paso 2.
3. …

**Flujos alternativos / edge cases**
- Caso X: qué pasa.
- Caso Y: qué pasa.

### Roles con acceso
> Perfiles reales (según `DropdownProfile.jsx#returnProfileLabel`, ver [[User Profiles & Permissions]]):
- **Superuser** (profile 1) — sí / no
- **Company** (profile 2) — sí / no
- **Business / Owner** (profile 3) — sí / no
- **Manager** (profile 4) — sí / no
- **Barber Commission** (profile 5) — sí / no
- **Barber Rent** (profile 6) — sí / no
- **Front Desk** (profile 7) — sí / no

### Sub-funcionalidades / acciones
- Acción 1 (botón / gesto → efecto).
- Acción 2.

---

## Técnico

### Componentes
- `src/components/…/File.jsx` — responsabilidad.
- `src/components/…/Sub.jsx` — responsabilidad.

### Estado y contextos
- Estado local relevante (`useState`, `useReducer`).
- Contextos consumidos: `AppContext`, `LoaderContext`, `CalendarContext` — para qué.
- Hooks propios (`useFetch`, `useOnboarding`, `useCalendarUpdate`, etc.).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET   | `/api/xxx` | On mount | … |
| POST  | `/api/xxx` | Al guardar | … |

### Dependencias externas
- Librerías (Recharts, MUI, moment-timezone, SweetAlert2, toastify, Firebase, etc.).
- Servicios externos (Firebase Auth, pasarelas de pago, etc.).

### Notas de implementación
- Edge cases conocidos.
- Deuda técnica / TODOs.
- Enlaces cruzados: [[otra-feature]].
