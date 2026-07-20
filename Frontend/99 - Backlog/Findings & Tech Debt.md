# Findings & Tech Debt

Consolidado de todo lo detectado durante la documentación inicial (2026-07-18). Los items están agrupados por severidad. Cuando un item ya tiene su ficha en otro doc, se enlaza con `[[…]]`.

---

## 1. Bugs de runtime latentes (fix ASAP)

### Auth / Onboarding
- **[[Signup]] / [[Contact]] / [[Forgot Number]]** — en la rama `success === false` del `.then` referencian `error.response.data.message`, pero `error` no existe en ese scope. `ReferenceError` esperando ocurrir.
- **[[Login]] / [[Change Number]]** — acceden a `error.response.data.message` en `.catch` sin verificar que `error.response` exista. Un network error crashea la pantalla.
- **[[OTP Verification]]** — `locations[0].location_id` sin guard cuando `locations` viene vacío; mismo problema con `error.response.data.message`. Dos botones de ayuda flotantes renderizados (duplicado).
- **[[Import Customer Onboarding]]** — `doItLater` no setea `setLoader(true)` antes del POST; el spinner nunca aparece.

### Dashboard / Reports
- **[[Marketing Tab]]** — `conversionByChannel` se lee **inconsistentemente**: `Home.jsx:690` lo trata como array raíz (para `kpiBestChannel`), pero `Home.jsx:607` y `Home.jsx:1290` lo leen como `.channels`. Uno de los dos rompe. **Bloqueante para Marketing tab.**
- **[[Business Tab]] / [[Customers Tab]]** — mapping por índice hardcoded (`data.appointments[0..3]`, `distributionPayment[0..4]`, `appointmentRequestTime[0..2]`). Cualquier cambio de orden en backend rompe el mapping.

### Customers / Team
- **[[Customer Notifications]]** — inputs Hours y Minutes de "barber reminder" comparten la misma clave `usernotification_barber_reminder`; se sobreescriben mutuamente.
- **[[Checkout Appointment]]** — `id` llega por `location.state`; si el usuario refresca, se pierde y el componente rompe.

### Legal
- **[[Privacy Policies]]** — filtra por `policy_type !== "Terms and Conditions"` cuando debería ser `=== "Privacy Policies"`. Muestra basura si aparecen más tipos.

---

## 2. Rutas rotas / navegación inválida

- **`team/workinghours`** — declarada en `Router.jsx` con `element: ""` (no renderiza nada). Ver [[Working Hours]].
- **[[Transactions]]** — botón "create" navega a `/transactions/create`, ruta que **no existe** en el Router.
- **[[Subcategories]]** — `SubcategoriesForm.jsx` redirige a `/inventory/subcategories` (lista) tras submit; esa ruta tampoco existe.
- **[[Settings Root]]** — `SettingsScreen.jsx` tiene `NavLink to="//settingssettings/billing-details"` (doble slash y doble prefijo). Item "Commission" duplicado en vista de Owner. Enlace a `/client-satisfaction` sin ruta declarada.
- **[[Transaction Bill]]** — botón de ayuda hace `nav('contact')` con ruta relativa que no existe bajo `/transaction-bill/:id`.
- **[[Payment Approved]]** — la propia ruta tiene el typo `payment-aproved`.
- **[[Customer Appointment Detail]]** — param con typo `appoinmentId` (falta `t`).

---

## 3. Typos vigentes

| Ubicación | Typo | Nota |
|-----------|------|------|
| `src/hooks/useFecth.js` | `useFecth` | Falta `h`. Importado así en todo el repo. |
| `src/router/Router.jsx` | `payment-aproved` | Ruta. |
| Router + AppointmentDetailScreen | `appoinmentId` | Param. |
| `Settings/ManagePaymentMothodScreen.jsx` | `Mothod` | Nombre de archivo. |
| `DownloadAppScreen.jsx` | `barbelytics.com` | Link inferior (falta `r`). |
| Endpoint backend | `team/barbers/delele-users` | DELETE de team. |
| Endpoint backend | `unsuscribe-users/:userId` | DELETE account. |
| Response backend | `percentage_appointmnet` | Falta `e`. |
| `MainHeader.jsx` | `fireabseUtil` | Variable. |

Todos los del backend requieren coordinación (no corregir unilateralmente).

---

## 4. Código muerto / legacy

- `ServicesComboFormsTabs_eliminar.jsx` — archivo legacy con sufijo "eliminar".
- `Home.jsx:433-509` — bloque comentado (~75 líneas) de versiones previas reemplazadas por `useMemo`.
- `Transactions.jsx` — case `delete` vacío en el switch de acciones.
- `pages/Barbers (users)/` + `pages/TeamMembers/` — coexisten con la versión migrada en `Migrar/screens/Team/`. Candidatos a deprecar.
- `TaxesGroup.jsx` vs `TaxesScreen.jsx` — funcionalidad duplicada (legacy vs nueva). Ver [[Sales Taxes]] y [[Taxes Group]].
- `AppointmentSummaryCard` — existen dos versiones: `atoms/Cards/Categories/` (usada) y `BookingFlow/components/` (sin consumidores).
- `organisms/Footer.jsx` — existe pero **no se usa consistentemente**. Cada página pública (Login, VerifyOTP, ForgotNumber, SignUp, Contact, Terms, Privacy, Error404) duplica el markup inline. Ver [[Footer]].
- `/booking` (público) — sólo un `TestScreen` con modal placeholder. Toda `BookingFlow/screens/` tiene 1 archivo test. Módulo sin implementar.
- **[[Search Appointment]]** — modales `BodyViewBlockTimeModal` / `BodyCreateBlockTimeModal` renderizados sin handler que los abra.
- **[[Widgets Preview]]** — ruta oculta no linkeada.
- `Brands.jsx` / `Suppliers.jsx` usan `parent="Services"` (copy-paste heredado). Ver [[Brands]] / [[Suppliers]].

---

## 5. Debug leftovers en producción

- `console.log("AQUI ENTRO", calendar)` en `Month.jsx:44`.
- `console.log(error)` en `Transactions.jsx:41`.
- `console.log(data, "dataaa")` en `TaxesScreen.jsx`.

---

## 6. Deuda técnica — refactors candidatos

| Archivo                   | Líneas   | Problema                                                                                            |
| ------------------------- | -------- | --------------------------------------------------------------------------------------------------- |
| `Home.jsx`                | 1576     | 5 tabs + subcomponentes embebidos (SmartSuggestions) + fetch + transformaciones en un solo archivo. |
| `TeamFormTabs.jsx`        | 1500+    | switch/case gigante duplicando screens por combinación profile × locationId × dualProfile.          |
| `CheckoutAppointment.jsx` | 1220     | ~30 useState.                                                                                       |
| `CalendarTeam.jsx`        | 1214     | Comparte >70% con `CalendarBarber.jsx` (1075).                                                      |
| `OnlineBookingScreen.jsx` | ~1200    | Duplicación masiva entre rama `profile ≤ 3` y `profile ≥ 4`.                                        |
| `Payroll*Screen.jsx` (×3) | ~500 c/u | Casi idénticos. Extraer `usePayroll(type)`.                                                         |

Otros:
- `isBarberProfile` duplicado inline en `DashboardTabs.jsx`, `Home.jsx`, `FilterDashboard.jsx` como `app.profile === 5 || app.profile === 6`. Candidato a helper compartido.
- Payroll download usa `fetch` nativo con headers manuales de `localStorage` en vez del interceptor de `useFecth` (3 lugares con auth duplicada).
- `NotificacionesCustomer` / `NotificacionesBarbers` usan `window.location.href` para "refrescar" tras submit (pierde SPA state).

---

## 7. Configuración / environments / seguridad

- **`env-dev.js` apunta a producción** (`https://backend.barberlytics.com`, colección `bookings_prod`). Naming histórico engañoso — ver [[Environments]].
- **`env-local.js` está versionado** en git. Los commits recientes lo modifican (`d7530b09 update dns for ssl connection`). Debería estar en `.gitignore`.
- **`firebaseConfig` duplicado** en 3 archivos con inconsistencia menor en `storageBucket` (`.firebasestorage.app` vs `.appspot.com`). Todos los entornos usan el mismo proyecto Firebase `barberlytics-dev`; la separación entre dev/staging/prod se hace únicamente por prefijo de colección Firestore.
- **`vapidKey` de FCM hardcoded** en `FirebaseUtil.jsx`.
- **No hay rutas protegidas declarativas**. La seguridad se sostiene en (a) el backend que no incluye entradas de menú si no hay permiso, y (b) el interceptor de `useFecth` que reacciona a `code === "0001"` y `action === "closeSession"`.
- **Firebase Auth no se usa para el login**: solo `signInAnonymously` para poder leer Firestore. OTP corre por backend propio (`/login` + `/verifylogin`). Ver [[SMS & OTP]].

---

## 8. Hardcoded / i18n incompleto

- `handlerApp.formatCurrency` **siempre en USD**, ignora `app.currency`.
- `handlerApp.showAlertLocation` — mensaje hardcoded en español (sin `t()`).
- **[[Plans]]** hardcodea nombres de plan (`"Anual"`, `"Grow"`). Si el backend los renombra, UI queda vacía.
- **[[Buy Subscription]]** — `priceAdditionalStore = 100` hardcodeado. Variables `totalBill`, `messageError`, `signup` declaradas sin uso. Sección de stores adicionales comentada como `TODO: Release 2`.
- **[[Customer Notes]]** / **[[Customer Reputation]]** — texto hardcoded "En esta sección podrás tener todo el control de tus productos." (copiado de otro módulo).
- **[[Barber View]]** — áreas de interés hardcoded (Haircut, Beard, Color).
- **[[Giftcard View]]** — campos "PENDIENTE API" y "Pendiente en la BD" hardcoded.
- **[[Categories Booking Lineup]]** — `TODO: AQUI VA UN NAVBAR`.
- **[[Download App]]** — URLs de tiendas son placeholders (`idXXXXXXXXX`, `com.tuapp`).
- **[[Payment Declined]]** — el body del POST tiene 11 campos pero `handleResetParams` limpia 13 (asimétrico con Approved).

---

## 9. Pendientes de backend

Documentación viva de lo que el frontend necesita pero no tiene endpoint aún:

- **Google Maps / Places** — **no implementado**. No hay dependencias en `package.json`, no se carga el script en `index.html`. Solo se guardan URLs y direcciones como texto libre; países/estados/ciudades vienen del backend (`general/get-states`, `general/get-cities`).
- **Retención por barbero** (dashboard).
- **Lista de clientes "nuevos que no volvieron"** (owner action loop).
- **Capacity real por sucursal** (heatmap AI).
- **LTV por cliente**.
- **Alertas de riesgo por cliente concreto** (drill-down desde AI tab).

---

## 10. Inconsistencia de perfiles (importante)

El template inicial tenía un mapeo de perfiles equivocado. La verdad, según `DropdownProfile.jsx#returnProfileLabel`, es:

| profile | Rol |
|--------:|-----|
| 1 | Superuser |
| 2 | Company |
| 3 | Business / Owner |
| 4 | Manager (local admin) |
| 5 | Barber Commission |
| 6 | Barber Rent |
| 7 | Front Desk (receptionist) |

El template ya está corregido. **Los docs creados en la primera pasada de agentes pueden tener el mapeo antiguo** (Owner=1, Admin=2, …). Al abrir un doc, verificar contra esta tabla y corregir en el momento.

Ver [[User Profiles & Permissions]].
