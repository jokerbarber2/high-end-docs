# 14 - Settings

Documentación de todas las pantallas de configuración de Barberlytics Web. Todas cuelgan del `SettingsScreen` (menú `/settings`) excepto algunas rutas globales (`/business-closed`, `/devices`, `/sales-pricing`, etc.) que se navegan por deep-link desde otros contextos.

## Contenido

### Raíz
- [[Settings Root]] — `/settings`. Menú maestro.

### Account setup
- [[Business Details]] — `/business-details/:id`.
- [[Billing Details]] — `/settings/billing-details`.
- [[Manage Payment Method]] — `/settings/manage-payment`.
- [[Online Booking]] — `/online-booking`.
- [[Business Closed Periods]] — `/business-closed`.
- [[Payment Devices]] — `/devices`.
- [[Delete Account]] — modal dentro de `/settings`.

### Team
- [[Team Permission]] — `/team-permission`.
- [[Settings Payroll]] — `/settings/payroll`.

### Sales
- [[Sales Taxes]] — `/sales-taxes`.
- [[Taxes Group]] — `/configuration/taxesgroup` + subrutas.
- [[Credit Card]] — `/credit-card`.
- [[Sales Pricing]] — `/sales-pricing`.
- [[Payment Integration]] — `/payment-integration`.
- [[Service Charges]] — `/settings/services-charges` + subrutas.

### Configuración legal / global
- [[Policies]] — `/configuration/policies`.
- [[Subscriptions (config)]] — `/configuration/subscriptions` + subrutas (catálogo de planes; no confundir con [[Buy Subscription]]).

### Notificaciones y cliente
- Notifications Center — ver [[Notifications Center]] en `13 - Marketing`.

## Notas transversales

- Todas las pantallas usan `HeaderViewScreen`, `HandlerApp` y `useFetch`.
- Muchas dependen de `app.locationId` — si no hay sucursal seleccionada, se muestra un aviso o se deshabilita el guardado.
- Los permisos por rol se leen de `app.permissions[endpoint]` que se hidrata en el login desde el backend (`/login` / `/verifylogin`).
- El botón `Delete Account` vive dentro del `SettingsScreen` (modal), no como pantalla independiente.
