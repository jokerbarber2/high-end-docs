# Routing

> Estructura del router: layouts, jerarquía completa de rutas por dominio y comentarios sobre guardas de auth.

## Ruta

`interno` — `src/router/Router.jsx`.

## Descripción

El router se crea con `createBrowserRouter` de `react-router-dom` v6 y se monta en `src/index.js` con `<RouterProvider router={router} />`. Cada bloque top-level define un `element` que actúa como layout raíz para sus hijos vía `<Outlet/>`. Todas las rutas top-level definen `errorElement: <Error404/>`.

## Layouts

| Layout | Componente | Rutas que lo usan | Propósito |
|--------|------------|-------------------|-----------|
| **Container** (público) | `components/theme/Barberlytics/pages/Container.jsx` | `/authenticate/*`, `/change-number/:id`, `/transaction-bill/:id`, `/buy-subscription`, `/payment-declined`, `/payment-aproved`, `/plans-subscription`, `/download-app`, `/terms/*` | I18n + dark-mode + `<Outlet/>`. Sin contextos globales, sin aside, sin header. |
| **App** (privado) | `components/App.jsx` | `/` (y todos sus hijos) | Providers globales, `Init` shell con Aside/Header/Footer/Loader/Onboarding. |

## Guardas de autenticación

**No hay guardas declarativas** (no se usa `loader`, `action` ni componentes tipo `<PrivateRoute/>`). El control se hace en runtime dentro de `Init.jsx`:

```js
let initData = returnInitInfo();
if (initData.userFullname === null && initData.token === null) {
    setRender(false);
    nav("/authenticate");
    return;
}
```

Adicionalmente `hooks/useFecth.js` intercepta respuestas con `action === "closeSession"` y `code === "0001"` para hacer logout / bloquear por permisos:

- `closeSession` → limpia `localStorage`, muestra `Swal` "Session Expired", navega a `/authenticate`.
- `code === "0001"` → muestra `Swal` "Not permission" y navega a `/`.

`Login.jsx` y `VerifyOTP.jsx` redirigen a `/` (o `/calendar` para perfiles 5/6) si detectan `token` en `localStorage`.

## Jerarquía de rutas

### Bloque público `/authenticate/*` (layout `Container`)

- `""` → `Login`
- `verifyotp` → `VerifyOTP`
- `signup` → `SignUp`
- `forgot-number` → `ForgotNumber`
- `contact` → `Contact`
- `blocked` → `BlockedUser`
- `import-customer` → `ImportCustomerI`

### Otros bloques públicos (layout `Container`)

- `/change-number/:id` → `ChangeNumberScreen`
- `/transaction-bill/:id` → `TransactionBillScreen`
- `/buy-subscription` → `BuySubscriptionScreen`
- `/payment-declined` → `PaymentDeclinedScreen`
- `/payment-aproved` → `PaymentAprovedScreen`
- `/plans-subscription` → `PlansSubscriptionsScreen`
- `/download-app` → `DownloadAppScreen`
- `/terms/terms-and-conditions` → `TermsAndConditionsScreen`
- `/terms/privacy-policies` → `PrivacyPoliciesScreen`

### Bloque privado `/*` (layout `App`)

#### Dashboard / Home

- `/` → `DashboardTabs`
- `dashboard/widgets-preview` → `DashboardWidgetsPreview`

#### Perfil / Usuario

- `profile` → `MyProfile`
- `configuration/profile/:id` → `UserProfileForm`

#### Companies & Locations

- `companies` → `Companies`
- `companies/view/:id` → `CompaniesView`
- `companies/create` → `CompaniesForm`
- `companies/edit/:id` → `CompaniesForm`
- `companies/locations` → `NewLocations`
- `companies/locations/create` → `NewLocationsForm`
- `companies/locations/view/:id` → `NewLocationsView`
- `companies/locations/edit/:id` → `NewLocationsForm`
- `configuration/locations/products` → `ProductLocation2`
- `configuration/locations/products/view/:id` → `ProductLocation2View`
- `configuration/locations/products/create` → `ProductLocation2Form`
- `configuration/locations/products/edit/:id` → `ProductLocation2Form`

#### Team

- `team/barbers` → `TeamListTabs`
- `team/barbers/lineup` → `WalkinAndOnlineTabs`
- `team/booking/lineup` → `BookingLineUpTabs`
- `team/workinghours` → `""` (¡ruta declarada pero sin componente — bug potencial!)
- `team/activate` → `ActivateTabs`
- `team/usersbarber/view/:id` → `BarbersView`
- `team/usersbarber/permissions/:id` → `BarbersPermissionsForms`
- `team/usersbarber/services/:id` → `TeamServicesScreen`
- `team/barber-level` → `BarberLevels`
- `team/barber-level/view/:id` → `BarberLevelsView`
- `team/barber-level/create` → `BarberLevelsForm`
- `team/barber-level/edit/:id` → `BarberLevelsForm`
- `team/barbers/create/commission|rent` → `TeamFormTabs`
- `team/barbers/edit/commission|rent/:id` → `TeamFormTabs`
- `team/managers/create/business|manager|receptionist` → `TeamFormTabs`
- `team/managers/edit/business|manager|receptionist/:id` → `TeamFormTabs`
- `team/barbers/view/:type/:id` → `TeamViewTabs`
- `team/managers/view/:id` → `TeamViewTabs`
- `team/users` → `Users`
- `team/users/view/:id` → `UsersView`
- `team/users/create` → `UsersForms`
- `team/users/edit/:id` → `UsersForms`
- `notificaciones/barbers/:id` → `NotificacionesBarbers`
- `notificaciones/barbers/create` → `NotificacionesBarbers`
- `notificaciones/barbers/view/:id` → `NotificacionesBarberView`

#### Services

- `services` → `ServicesTabs`
- `services/view/:id` → `ServicesViewTabs`
- `services/create` → `ServicesFormsTabs`
- `services/edit/:id` → `ServicesFormsTabs`
- `services/combo/view/:id` → `ServicesComboViewTabs`
- `services/combo/create` → `ServicesComboFormsTabs`
- `services/combo/edit/:id` → `ServicesComboFormsTabs`
- `services/lineup` → `ServicesBookingLineUpTabs`
- `services/lineup/combo` → `ServicesComboLineUp`
- `services/categories` → `ServicesCategories`
- `services/categories/create` → `ServicesCategoriesForms`
- `services/categories/edit/:id` → `ServicesCategoriesForms`
- `services/categories/booking/lineup` → `BookingLineUpCategoriesScreen`
- `services/location/activate-service` → `ServicesActivateForm`
- `services/resources` → `Resources`
- `services/resources/view/:id` → `ResourcesView`
- `services/resources/create` → `ResourcesForm`
- `services/resources/edit/:id` → `ResourcesForm`

#### Products / Inventory

- `products` → `ProductsTabs`
- `products/create` → `ProductsFormTabs`
- `products/edit/:id` → `ProductsFormTabs`
- `products/view/:id` → `ProductsViewTabs`
- `products/add` → `ProductAddlocationsTabs`
- `categories/create` → `CategoriesForms`
- `categories/edit/:id` → `CategoriesForms`
- `categories/view/:id` → `CategoriesView`
- `addProductsCategories/:id` → `AddProductsCategories`
- `removeProductsCategories/:id` → `RemoveProductsCategories`
- `inventory/subcategories/create` → `SubcategoriesForms`
- `inventory/subcategories/edit/:id` → `SubcategoriesForms`
- `inventory/brands`, `.../view/:id`, `.../create`, `.../edit/:id` → `Brands*`
- `inventory/suppliers`, `.../view/:id`, `.../create`, `.../edit/:id` → `Suppliers*`
- `inventory/storages`, `.../view/:id`, `.../create`, `.../edit/:id` → `Storages*`

#### Customers

- `customers` → `Customers`
- `customers/create` → `CustomersForm`
- `customers/:id` → `CustomersViewTabs`
- `customers/edit/:id` → `CustomersForm`
- `customers/import` → `CustomersImportInside`
- `customers/:idParent/create/known` → `CustomerFamilyForm`
- `customers/view/:id/giftcards` → `CustomersGiftCards`
- `giftcards/view/:id` → `GiftCardsView`
- `customer/appointments/:id/view/:appoinmentId` → `AppointmentDetailScreen`
- `customer/notes`, `.../view/:id`, `.../create`, `.../edit/:id` → `Notes*`
- `customer/reputation`, `.../view/:id`, `.../create`, `.../edit/:id` → `CustomerReputation*`
- `notificaciones/customer/create` → `NotificacionesCustomer`
- `notificaciones/customer/:id` → `NotificacionesCustomer`
- `notificaciones/customer/view/:id` → `NotificacionesCustomerView`

#### Calendar

- `calendar` → `CalendarScreen`
- `search-appointment` → `SearchAppointment`

#### POS

- `checkout-appointment` → `CheckoutAppointment`

#### Payroll

- `payroll` → `PayrollTabs`

#### Transactions

- `transactions` → `Transactions`
- `transactions/view/:id` → `TransactionsView`

#### Expenses

- `expenses/` → `ExpensesTabs`
- `expenses/fixed/view/:id` → `ExpensesFixedView`
- `expenses/variable/view/:id` → `ExpensesVariableView`
- `expenses/fixed/create` → `ExpensesFixedForm`
- `expenses/fixed/edit/:id` → `ExpensesFixedForm`
- `expenses/variable/create` → `ExpensesVariableForm`
- `expenses/variable/edit/:id` → `ExpensesVariableForm`

#### Settings

- `settings` → `SettingsScreen`
- `sales-tips` → `TipsScreen`
- `settings/services-charges` → `ServicesChargesScreen`
- `settings/services-charges/create` → `ServicesChargesFrom`
- `settings/services-charges/:id` → `ServicesChargesFrom`
- `settings/billing-details` → `BillingDetailsAndInvoicesScreen`
- `settings/manage-payment` → `ManagePaymentMothodScreen`
- `settings/payroll` → `SettingsPayrollFormScreen`
- `team-commission` → `CommissionsScreen`
- `business-closed` → `BusinessClosedPeriodsScreen`
- `devices` → `PaymentDevicesScreen`
- `sales-pricing` → `SettingsPricingScreen`
- `online-booking` → `OnlineBooking`
- `notifications-center` → `NotificationsCenterTabs`
- `sales-taxes` → `TaxesScreen`
- `credit-card` → `SettingsCreditCardScreen`
- `payment-integration` → `PaymentIntegration`
- `business-details/:id` → `BusinessDetails`
- `team-permission` → `PermissionsFormTabs`

#### Taxes group

- `configuration/taxesgroup` → `TaxesGroup`
- `configuration/taxesgroup/view/:id` → `TaxesGroupView`
- `configuration/taxesgroup/create` → `TaxesGroupForm`
- `configuration/taxesgroup/edit/:id` → `TaxesGroupForm`

#### Policies

- `configuration/policies` → `Policies`

#### Subscriptions

- `configuration/subscriptions` → `Subscriptions`
- `configuration/subscriptions/view/:id` → `SubscriptionsView`
- `configuration/subscriptions/create` → `SubscriptionsForms`
- `configuration/subscriptions/edit/:id` → `SubscriptionsForms`

#### Booking (external / test)

- `booking` → `TestScreen` (`components/Migrar/BookingFlow/screens/TestScreen`).

## Notas y hallazgos

- La ruta `team/workinghours` está declarada con `element: ""` — no renderiza nada. Es un bug o un placeholder.
- Hay rutas mezcladas con y sin slash inicial en el bloque `/`: `path: "/categories/create"` conviven con `path: "categories/edit/:id"`. React Router v6 acepta ambas (las trata como relativas al parent), pero es inconsistente estilísticamente.
- Muchas pantallas del área privada usan el mismo `TeamFormTabs`/`TeamViewTabs` para distintos flujos (comisión/renta/manager/business/receptionist) y discriminan por el segmento `:type` o por match de path.
- El bloque `/booking` es un `TestScreen` de flujo público — parece la landing del booking externo (no en subdominio separado).

## Enlaces

- `[[Architecture]]` — cómo se monta el router.
- `[[User Profiles & Permissions]]` — quién puede ver qué (control por menú + permisos, no por rutas).
