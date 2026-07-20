---
title: Transaction Bill
tags: [barberlytics, frontend, subscription-billing, feature]
updated: 2026-07-20
type: feature
---
# Transaction Bill

## Route

`/transaction-bill/:id`

## Functional

### Description
Public screen (usually accessed via a link shared with the customer) that shows the complete detail of a POS invoice: customer information, billed items with time and discounts, tip, charges, subtotal, taxes, and total. It allows downloading the invoice as a PDF.

### Flows
1. The user opens `/transaction-bill/:id` (typically from a link sent to the customer by email/SMS).
2. On mount, `GET /transaction/:id` loads the data (`data[0]`).
3. The receipt is rendered with:
   - Header: customer name, phone, email.
   - Invoice heading: `bill_payment_reference`, date.
   - List of `details` (concept, time, amount, discount).
   - Tip rows (`bill_tip_total`), card charge (`bill_fee_total`), subtotal (`bill_subtotal`).
   - Iteration over `bill_taxes_object` (name and amount of each tax).
   - Total (`bill_total_paid`) and payment method (`bill_payment_method`).
4. "Download" button → `GET /transaction/download/:id` with `responseType: 'blob'`; a blob URL is generated and the download is triggered as `Invoice_${id}.pdf`.

**Alternative flows / edge cases**
- ES/EN language switch.
- Floating help button → relative nav to `contact` (probably broken — `/transaction-bill/:id/contact` does not exist; see notes).
- If the GET request fails, the screen is left with empty data and no error message.

### Roles with access
- Public (with a valid `:id`) — yes
- End customers of the barbershop — yes
- There is no session check.

### Sub-features / actions
- View the full invoice.
- Download the invoice PDF.
- Language switch.

### Endpoints consumed
| Verb | Route | When | Notes |
|-------|------|--------|-------|
| GET   | `{urlBackend}/transaction/:id` | On mount | Returns `data[0]` with the complete invoice structure (customer, `details`, taxes, totals, dates). |
| GET   | `{urlBackend}/transaction/download/:id` | "Download" button | `responseType: 'blob'`. Downloaded as `Invoice_${id}.pdf`. |

---

## Technical

### Components
- `src/components/pages/TransactionBill/TransactionBillScreen.jsx` — complete screen.
- `ButtonPrimary`.

### State & contexts
- `useState`: `loader`, `language`, `data`.
- `useParams` for `:id`.
- `useTranslation`.

### External dependencies
- `axios`, `react-i18next`, MUI.

### Implementation notes
- **Bug**: the floating help button calls `nav('contact')` — since this route is not nested under `/authenticate`, it would resolve to `/transaction-bill/contact`, which does not exist. **[verify]** the intended behavior.
- The download uses `document.createElement('a')` without `link.remove()` — the node is left orphaned in the DOM.
- No error handling visible to the user when the load or download fails (only `console.error`).
- Cross-links: related to [[POS Checkout]] (in folder 06 - POS & Payroll).
