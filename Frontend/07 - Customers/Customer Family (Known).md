# Customer Family (Known)

## Ruta

`/customers/:idParent/create/known`

## Funcional

### Descripción
Formulario para asociar un familiar/conocido (known) a un cliente existente (parent). Permite reutilizar un cliente ya existente en el negocio o crear uno nuevo desde cero, definiendo la relación entre ambos (padre, madre, hijo, esposa, etc.).

### Flujos
1. Se toma `idParent` de la URL y se guarda en `customer_parent`.
2. On mount se llama `GET customers/knowns/params` para cargar tipos de relación.
3. Usuario ingresa teléfono → al perder foco o completar 12 dígitos se ejecuta `handleSearchUser` que llama `GET get_customers_by_company/:phone`:
   - Si existe cliente: rellena nombre, apellido, email, guarda `customer_id` y deshabilita esos inputs.
   - Si no existe: habilita los inputs para crear un nuevo cliente asociado.
4. Usuario elige relación y confirma.
5. Submit dispara `POST customers/knowns` y redirige a `/customers`.

**Flujos alternativos / edge cases**
- Si el teléfono es demasiado corto (<12), no se busca.
- Imagen opcional (`BoldUploadImage`).
- Cancelar dispara modal via `HeaderEditScreen`.

### Roles con acceso
- Requiere `app.permissions["customers/knowns"].includes("create")` — se filtra en [[Customer View (Tabs)]] antes de mostrar la acción.

### Sub-funcionalidades / acciones
- Búsqueda de cliente por teléfono para reutilizar existente.
- Selección de tipo de relación.
- Upload de imagen.

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Customers/CustomerFamilyForm.jsx` — pantalla.
- `Inputs/InputPhone` con prop `onAction={handleSearchUser}`.
- `Inputs/InputSelect`, `InputTextValidate`, `InputEmail`, `BoldUploadImage`.
- `HeaderEditScreen`.

### Estado y contextos
- `react-hook-form` (`mode: 'onChange'`) — validación reactiva.
- `useState`: `permissions`, `selectedValue`, `relationship`, `isDisabled`, `form`.
- `useContext(AppContext)` — `app.permissions[endpoint]`.
- `useFetch`, `HandlerApp`.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `customers/knowns/params` | On mount | Lista de tipos de relación. |
| GET | `get_customers_by_company/:phone` | onAction del teléfono | Busca cliente existente por teléfono. |
| POST | `customers/knowns` | Submit | Crea vinculación / cliente familiar. |

### Dependencias externas
- `@mui/material` (`Divider`).
- `react-hook-form`.

### Notas de implementación
- El formulario mantiene `customer_id: null` cuando es cliente nuevo; se rellena solo si se encontró match por teléfono.
- Los inputs de nombre/apellido/email se deshabilitan cuando se detecta cliente existente para evitar editar sus datos.
- Enlaces cruzados: [[Customer View (Tabs)]], [[Customers List]].
