# Customer Form

## Ruta

`/customers/create` — creación.
`/customers/edit/:id` — edición (mismo componente).

## Funcional

### Descripción
Formulario único (dual create/edit) para dar de alta o modificar un cliente. Captura información personal, contacto, dirección y preferencia de pago solo online.

### Flujos
1. On mount se llama `GET /customers/params` para cargar el catálogo de países.
2. Si hay `id` (edición), tras cargar params se llama `GET customers/:id` y se rellena el formulario.
3. Usuario carga imagen opcional, ingresa nombre, apellido, teléfono, email, país → estado → ciudad, dirección, zipcode, cumpleaños y toggle "Payment only online".
4. Al hacer submit:
   - Sin id: `POST customers` con los datos.
   - Con id: `PUT customers/:id` (si el teléfono contiene `*`, indica enmascaramiento y no se envía).
5. Al éxito, navega a `/customers`.

**Flujos alternativos / edge cases**
- Selección de país recarga estados; selección de estado recarga ciudades vía `HandlerCountriesStatesCities`.
- Cancelar dispara `HeaderEditScreen` con modal de confirmación (traducción distinta para create/edit).
- Validaciones: firstName y lastName requeridos (1–40 chars), teléfono y email requeridos, zipcode 5–8 chars, dirección máx 120.

### Roles con acceso
- **Owner / Admin / Manager / Receptionist** — sí (usuarios administrativos).
- **Barber** — según `app.permissions["customers"]` incluya `create`/`update`.

### Sub-funcionalidades / acciones
- Upload de imagen (`BoldUploadImage`).
- Selects encadenados país → estado → ciudad.
- Toggle "Payment only online".

---

## Técnico

### Componentes
- `src/components/Migrar/screens/Customers/CustomersForm.jsx` — pantalla.
- `src/components/Migrar/HeaderScreen/HeaderEditScreen.jsx` — cabecera con cancelación.
- `src/components/Migrar/BoldUploadImage/BoldUploadImage.jsx` — imagen del cliente.
- `Inputs/InputTextValidate`, `InputPhone`, `InputEmail`, `InputSelect`, `InputCalendar`, `InputSwitch`.

### Estado y contextos
- `react-hook-form` `useForm()` — validación y submit.
- `useState`: `formData`, `country`, `state`, `city`, `countries`, `states`, `cities`.
- `useContext(AppContext)` — `app.timezone`.
- `useFetch`, `HandlerApp`, `HandlerCountriesStatesCities` (getStates, getCities).

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET | `/customers/params` | On mount | Trae países. |
| GET | `customers/:id` | On mount si hay id | Datos del cliente. |
| POST | `customers` | Submit create | Cuerpo = formData. |
| PUT | `customers/:id` | Submit update | Elimina `customer_phone` si contiene `*` (enmascarado). |

### Dependencias externas
- `@mui/material` (`Divider`).
- `react-hook-form` para control y validaciones.
- `react-i18next`.

### Notas de implementación
- `customer_origin_create: "INTERNAL"` se envía por defecto.
- Al editar, `filterData` copia solo los campos que existen en `formData` inicial.
- Enlaces cruzados: [[Customers List]], [[Customer View (Tabs)]].
