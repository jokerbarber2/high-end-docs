# Import Customers

## Ruta

`/customers/import`

## Funcional

### Descripción
Wizard de 3 pasos para importar clientes masivamente a partir de un archivo Excel. Requiere ubicación (`locationId`) seleccionada.

### Flujos
1. **Paso 1 — Download template**: usuario descarga la plantilla `.xlsx` desde `${urlBackend}/templates/customer.xlsx`. Opcionalmente ve instrucciones (pendiente).
2. **Paso 2 — Upload template**: usuario sube el archivo con `UploadFile` (acepta `.xlsx, .xls`). Muestra `UploadFileCard` con nombre y tamaño; puede eliminarlo. Puede pasar a estado "cargue fallido" (`stateScreen === 2`) con botón para descargar errores (pendiente).
3. **Paso 3 — Creating users**: hace `POST customers/massive/upload-customers` con `FormData` y luego llama `POST charge-customer/user-update` para actualizar la bandera `showUpload` en localStorage.

**Flujos alternativos / edge cases**
- Sin `locationId`: muestra error `calendarCreateAppointment.validateLocation` y no envía.
- Botón "Exit" en paso 3 vuelve a `/customers`.
- Cancelar en cualquier paso dispara modal via `HeaderEditScreen`.

### Roles con acceso
- Requiere `app.permissions["customers"].includes("import")` — se filtra desde [[Customers List]] antes de mostrar la acción.

### Sub-funcionalidades / acciones
- Descargar plantilla xlsx.
- Descargar instructivo (TODO).
- Subir/eliminar archivo.
- Descargar reporte de errores (TODO).

---

## Técnico

### Componentes
- `src/components/pages/Customers/MassiveCharge/CustomersImportInside.jsx` — pantalla.
- `src/components/pages/Customers/MassiveCharge/CustomersImportInside.css` — estilos.
- `utils/UploadFile/UploadFile` — dropzone.
- `atoms/Cards/CardUploadFile/UploadFileCard` — vista del archivo cargado.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`, `ButtonLink`.
- `Migrar/HeaderScreen/HeaderEditScreen` — cabecera + cancelación.
- `@mui/material` `Stepper`, `Step`, `StepButton`, `StepLabel`, `Divider`.

### Estado y contextos
- `useState`: `file`, `completed`, `activeStep`, `stateScreen`, `uploadFile`.
- Sin context propio; usa `localStorage` para leer `token`, `company`, `locationId`, `profile`.
- `HandlerApp` para mostrar errores.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| GET (browser) | `${urlBackend}/templates/customer.xlsx` | Botón download template | Descarga vía anchor. |
| POST | `${urlBackend}/customers/massive/upload-customers` | Botón "Create clients" | `FormData` multipart con `file`. Headers: `Authorization`, `Company`, `Location`, `Profile`. |
| POST | `${urlBackend}/charge-customer/user-update` | Después de upload | Con axios; setea `localStorage.showUpload = false`. |

### Dependencias externas
- `axios` (para el update de charge-customer).
- `fetch` nativo (para el upload multipart).
- `@mui/material` Stepper.

### Notas de implementación
- Los pasos "Downloa d instructive" y "Download errors" están marcados como TODO en el código.
- El componente `CustomStepIcon` está definido inline y colorea según estado (completed/active/pending).
- El path completo para asociarse al Router es `customers/import` (usa el mismo componente `CustomersImportInside`).
- Enlaces cruzados: [[Customers List]].
