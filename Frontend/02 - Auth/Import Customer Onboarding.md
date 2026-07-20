# Import Customer Onboarding

## Ruta

`/authenticate/import-customer`

## Funcional

### Descripción
Pantalla de onboarding para barberos (perfiles 5/6) que se muestra tras el login cuando el backend indica `showUploadClients === true`. Invita al barbero a importar su base de clientes existente al sistema o posponer la tarea para más tarde.

### Flujos
1. Tras verificar el OTP con éxito (ver [[OTP Verification]]) y con `profile ∈ {5,6}` y `showUpload === "true"`, se redirige aquí.
2. El usuario ve el título de bienvenida, un ícono ilustrativo (`importCustomers.svg`) y dos textos motivacionales.
3. Opción A: presiona "Import Clients" → `window.location.href = "/customers/import"` (recarga completa al importador dentro de la app autenticada).
4. Opción B: presiona "Do it later" → `POST /charge-customer/user-update` con `Authorization` header. En éxito, navega a `/calendar`.

**Flujos alternativos / edge cases**
- Si no hay `token` en `localStorage`, el `Authorization` se envía como string vacío — el backend rechazará.
- Botón flotante de ayuda → `/authenticate/contact` (ruta relativa `contact`).
- Si el `POST` falla, se muestra `Alert` con el mensaje traducido.

### Roles con acceso
- **Owner** (profile 1) — no (nunca se llega por el flujo del OTP)
- **Admin** (profile 2) — no
- **Manager** (profile 3) — no
- **Receptionist** (profile 4) — depende de `showUpload` (poco común)
- **Barber** (profile 5) — sí
- **Barber (self-employed)** (profile 6) — sí

### Sub-funcionalidades / acciones
- Importar clientes (redirige al importer interno).
- Marcar "do it later" (llama al backend para no volver a mostrar el onboarding).
- Cambio de idioma ES/EN.

### Endpoints consumidos
| Verbo | Ruta | Cuándo | Notas |
|-------|------|--------|-------|
| POST  | `{urlBackend}/charge-customer/user-update` | Al hacer "Do it later" | Body vacío `{}`. Header `Authorization: <token>`. En éxito navega a `/calendar`. |

---

## Técnico

### Componentes
- `src/components/pages/Customers/ImportCustomerI.jsx` — pantalla completa.
- `ButtonPrimary`, `ButtonLink` (atoms).
- Asset SVG `src/assets/img/icons/actions/importCustomers.svg` importado como componente.

### Estado y contextos
- `useState`: `loader`, `language`, `error`.
- `useTranslation` para i18n.
- No consume contextos propios.

### Dependencias externas
- `axios`, `react-i18next`, MUI.

### Notas de implementación
- **Bug UX**: `importClient` hace `window.location.href` en vez de `nav()`, provocando reload completo — probablemente intencional para forzar re-init del `App` autenticado.
- **Bug**: en `doItLater`, si `success === true` la función no setea `setLoader(true)` antes del request (arranca en `false` y pasa a `false` al final) — el spinner nunca se muestra durante la petición.
- Enlaces cruzados: [[OTP Verification]], [[Customers Import]] (pendiente, en carpeta 07 - Customers).
