---
title: Customer View (Tabs)
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Customer View (Tabs)

## Route

`/customers/:id`

## Functional

### Description
Customer detail screen with tabbed navigation. It centralizes 360° information: an overview with metrics and notes, profile, appointment history, payment methods, and products. It includes contextual actions on the customer (edit, block, delete, create appointment, report attitude, add family member).

### Flows
1. On entry, the available actions are computed based on `app.permissions["customers"]`, `customers/knowns`, `customers/notes`, `calendar`.
2. Tabs are rendered: Overview, Profile, Appointments, Payment, Products. Each tab is an independent component that loads its own data.
3. Header actions (dropdown): Edit, Create note, Report attitude, Add family, Create appointment, Delete, Block/Unlock.
4. Modals:
   - `RightModal2` for creating a note (`BodyNoteModal`), blocking/unblocking (`BodyUnlockClientModal`), and creating an appointment (`ModalCreateAppointment`).
   - `CentralModal` for reporting attitude (`BodyReportAttitudModal`) and deleting (`BodyInactiveClientModal`).
5. The `reload` state is toggled to force a reload of child tabs when block/active changes or a note is created.

**Alternative flows / edge cases**
- Creating an appointment requires `app.locationId`; if none is selected, it shows the `selectLocation` alert.
- Preload in the appointment modal: customer data + the barber selected from `CalendarContext` (only if `app.profile === 5 || 6`).
- The back button returns to `/customers`.

### Roles with access
Depends on per-endpoint permissions:
- Edit: `customers.update`.
- Create note: `customers/notes.create`.
- Report attitude: `customers.update`.
- Add family member: `customers/knowns.create`.
- Create appointment: `calendar.create`.
- Delete: `customers.delete`.
- Block/unblock: `customers.active` or `customers.inactive`.

### Sub-features / actions (tabs)
- **Overview** (`CustomerOverviewView`) — summary with `CardInfo`, notes, allergies, medication, giftcards.
- **Profile** (`CustomerViewProfile`) — personal data.
- **Appointments** (`CustomerAppointmentsViewScreen`) — appointment history (navigates to `AppointmentDetailScreen` at `/customer/appointments/:id/view/:appoinmentId`).
- **Payment** (`CustomerViewPaymentMethods`) — payment methods.
- **Products** (`CustomerViewProductsScreen`) — products consumed.

---

## Technical

### Components
- `src/components/Migrar/screens/Customers/CustomerView/CustomersViewTabs.jsx` — tab and modal orchestrator.
- `CustomerOverviewView.jsx`, `CustomerViewProfile.jsx`, `CustomerAppointmentsViewScreen.jsx`, `CustomerViewPaymentMethods.jsx`, `CustomerViewProductsScreen.jsx` — per-tab screens.
- `AppointmentDetailScreen.jsx` — appointment detail accessible from the Appointments tab.
- Modal bodies: `Notes/BodyNoteModal`, `Attitude/BodyReportActtitudModal`, `Block/BodyUnlockClientModal`, `ActiveAndDelete/BodyInactiveClientModal`.
- `atoms/Tabs/TabsNavigationsList` — tab navigation.
- `Migrar/HeaderScreen/HeaderViewScreen` — header with actions dropdown and back.
- `Calendar/CreateAppointment/ModalCreateAppointment` — appointment creation modal.

### State & contexts
- `useState`: `block`, `active`, `reload`, `options`, `modalOption`, `modalRightShow`, `modalCentralShow`, `openModalCreateAppointment`, `appointmentMode`, `appointmentData`, `closeInternCreateAppointment`, `cancelAction`, `modalProps`.
- `useContext`: `AppContext` (permissions, profile), `CalendarContext` (barberSelected).
- `useLocation` to read `state.screen` (initial tab) and `state.customerData` (appointment preload).
- `useParams` — `id`.

### Endpoints consumed
The orchestrator component does NOT make direct calls; each child tab consumes its own endpoints, typically on `customers/:id/...`. The orchestration only coordinates permissions, modals, and navigation. Each modal body fires its own call (create note, report attitude, block, delete).

### External dependencies
- `react-router-dom` (`useNavigate`, `useParams`, `useLocation`).
- Internal atom modals.

### Implementation notes
- Author documented in JSDoc: Victor Duran, 2025-01-21.
- `handleSubmit(id)` calls `formElement.requestSubmit()` to trigger the submit of forms inside modals (by form id).
- `handleSetBlock` propagates block state changes across tabs.
- Cross-links: [[Customers List]], [[Customer Notes]], [[Customer Family (Known)]], [[Customer Giftcards]], [[Customer Notifications]].
