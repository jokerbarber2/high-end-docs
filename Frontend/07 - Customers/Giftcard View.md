---
title: Giftcard View
tags: [barberlytics, frontend, customers, feature]
updated: 2026-07-20
type: feature
---
# Giftcard View

## Route

`/giftcards/view/:id`

## Functional

### Description
Read-only detail of a giftcard. It shows two sections: purchase information (leader, code, value, phone, payment method, dates) and recipient information (name, email, value used, remaining balance, redemption date). It includes a send action (RightModal) to resend the giftcard to the recipient.

### Flows
1. On mount, `GET giftcards/:id`.
2. Data is filled into readOnly `TextField`s.
3. "Actions" button → dropdown → "Sent" opens a `RightModal` with a form (phone, email, first name, last name, message). The Send button is pending API wiring (marked as TODO RELEASE_2).

**Alternative flows / edge cases**
- The "Payment method" and "Expire" fields are hardcoded with "API PENDING" / "Pending in the DB".
- The back button returns to the previous screen.

### Roles with access
- There is no explicit filter; access depends on the user who reaches the route.

### Sub-features / actions
- View detail.
- Open the send modal (functionality pending).

---

## Technical

### Components
- `src/components/pages/Giftcards/GiftcardsView.jsx` — screen.
- `atoms/RightModal/RightModal` — side send modal.
- `atoms/Buttons/ButtonPrimary`, `ButtonOutline`.
- `Migrar/componentes/Inputs/InputPhone/InputPhone`, `InputEmail`.
- `@mui/material` `TextField`.

### State & contexts
- `useState`: `permissions`, `data`, `visible`, `formData`.
- `useContext(AppContext)`.
- `useFetch`, `HandlerApp` (`cardNumberMask`, `formatCurrency`, `getDate`).
- `react-hook-form` for the modal form (which never gets submitted).

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET | `giftcards/:id` | On mount | Detail. |
| POST | `?` | Send (TODO) | Pending definition according to the API. |

### External dependencies
- `@mui/material` `TextField`.

### Implementation notes
- There are placeholder fields ("Payment method", "Expire") with the text "API PENDING" — the backend does not expose them yet.
- The `giftcardFormBody` modal form is static, not connected.
- Cross-links: [[Customer Giftcards]].
