---
title: Routing
tags: [barberlytics, frontend, overview, overview]
updated: 2026-07-20
type: overview
---
# Routing

> Router structure: layouts, the full route hierarchy by domain, and notes on auth guards.

## Route

`internal` — `src/router/Router.jsx`.

## Description

The router is created with `createBrowserRouter` from `react-router-dom` v6 and mounted in `src/index.js` with `<RouterProvider router={router} />`. Each top-level block defines an `element` that acts as a root layout for its children via `<Outlet/>`. All top-level routes define `errorElement: <Error404/>`.

## Layouts

| Layout | Component | Routes that use it | Purpose |
|--------|------------|-------------------|-----------|
| **Container** (public) | `components/theme/Barberlytics/pages/Container.jsx` | `/authenticate/*`, `/change-number/:id`, `/transaction-bill/:id`, `/buy-subscription`, `/payment-declined`, `/payment-aproved`, `/plans-subscription`, `/download-app`, `/terms/*` | I18n + dark-mode + `<Outlet/>`. No global contexts, no aside, no header. |
| **App** (private) | `components/App.jsx` | `/` (and all its children) | Global providers, `Init` shell with Aside/Header/Footer/Loader/Onboarding. |

## Authentication guards

**There are no declarative guards** (no `loader`, `action`, or `<PrivateRoute/>`-type components). Control is done at runtime inside `Init.jsx`:

```js
let initData = returnInitInfo();
if (initData.userFullname === null && initData.token === null) {
    setRender(false);
    nav("/authenticate");
    return;
}
```

Additionally, `hooks/useFecth.js` intercepts responses with `action === "closeSession"` and `code === "0001"` to log out / block by permissions:

- `closeSession` → clears `localStorage`, shows a `Swal` "Session Expired", navigates to `/authenticate`.
- `code === "0001"` → shows a `Swal` "Not permission" and navigates to `/`.

`Login.jsx` and `VerifyOTP.jsx` redirect to `/` (or `/calendar` for profiles 5/6) if they detect a `token` in `localStorage`.

## Route hierarchy

### Public block `/authenticate/*` (layout `Container`)

- `""` → `Login`
- `verifyotp` → `VerifyOTP`
- `signup` → `SignUp`
- `forgot-number` → `ForgotNumber`
- `contact` → `Contact`
- `blocked` → `BlockedUser`
- `import-customer` → `ImportCustomerI`

### Other public blocks (layout `Container`)

- `/change-number/:id` → `ChangeNumberScreen`
- `/transaction-bill/:id` → `TransactionBillScreen`
- `/buy-subscription` → `BuySubscriptionScreen`
- `/payment-declined` → `PaymentDeclinedScreen`
- `/payment-aproved` → `PaymentAprovedScreen`
- `/plans-subscription` → `PlansSubscriptionsScreen`
- `/download-app` → `DownloadAppScreen`
- `/terms/terms-and-conditions` → `TermsAndConditionsScreen`
- `/terms/privacy-policies` → `PrivacyPoliciesScreen`

### Private block `/*` (layout `App`)

#### Dashboard / Home

- `/` → `DashboardTabs`
- `dashboard/widgets-preview` → `DashboardWidgetsPreview`

#### Profile / User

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
- `team/workinghours` → `""` (route declared but with no component — potential bug!)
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

## Notes and findings

- The `team/workinghours` route is declared with `element: ""` — it renders nothing. It is a bug or a placeholder.
- The `/` block mixes routes with and without a leading slash: `path: "/categories/create"` coexists with `path: "categories/edit/:id"`. React Router v6 accepts both (treating them as relative to the parent), but it is stylistically inconsistent.
- Many private-area screens use the same `TeamFormTabs`/`TeamViewTabs` for different flows (commission/rent/manager/business/receptionist) and discriminate by the `:type` segment or by path match.
- The `/booking` block is a `TestScreen` for a public flow — it appears to be the external booking landing (not on a separate subdomain).

## Links

- `[[Architecture]]` — how the router is mounted.
- `[[User Profiles & Permissions]]` — who can see what (control by menu + permissions, not by routes).
