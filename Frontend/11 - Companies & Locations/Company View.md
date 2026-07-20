# Company View

## Ruta

`/companies/view/:id`

## Funcional

### Descripción
Detalle de una empresa: nombre legal, nombre corto, identificación fiscal, website, teléfono, país.

### Flujos
1. `GET companies/:id` al montar.
2. `HeaderViewScreen` con acción única "Update company" → `/companies/edit/:id`.
3. Renderiza dos columnas con `ViewField`.

**Flujos alternativos / edge cases**
- Traducción del nombre del país según `i18n.language` (`country_name` o `country_name_spanish`).

### Roles con acceso
- `view` en `app.permissions["companies"]`.

### Sub-funcionalidades / acciones
- Editar empresa.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Companies/CompaniesView.jsx` — pantalla.
- `src/components/Migrar/HeaderScreen/HeaderViewScreen.jsx`.
- `src/components/Migrar/componentes/ViewField.jsx`.

### Estado y contextos
- `useState`: `data`.
- Hooks: `useFetch`, `HandlerApp`.
- `useParams` (`id`).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `companies/:id` | On mount | — |

### Dependencias externas
- `react-i18next`.

### Notas de implementación
- Sólo lectura; no incluye delete (se maneja desde la tabla).
- Enlaces cruzados: [[Companies]], [[Company Form]].
