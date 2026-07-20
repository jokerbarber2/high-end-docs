---
title: Sales Taxes
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Sales Taxes

## Route

`/sales-taxes`

## Functional

### Description
Management of operational tax groups applicable to products and services. A `taxgroup` groups one or more `tax` with its percentage. The groups are listed in cards with edit/delete.

### Flows
1. The user goes to `/sales-taxes`.
2. `GET settings/taxesgroup` returns the list with nested `taxes[]`.
3. Cards are shown with the name and all the rates ("Rates: VAT 19%, ...").
4. Click "Add new" → `RightModal` with `BodyTaxesModal` (form to create/edit a group with multiple rates).
5. `handleSubmit` in the modal is triggered via `setIsSubmit(randomNumber)` from the footer's "Save" button.
6. Click "Edit" on a card → same modal with `selectedTaxGroup`.
7. Delete → `CentralModal` confirmation → `DELETE settings/taxesgroup/:id`.

**Alternative flows / edge cases**
- No groups: `EmptyState` with the `taxes` image.
- `console.log(data, "dataaa")` log present in production (debt).

### Roles with access
- **Owner / Admin / Manager** — per `SettingsScreen`.
- **Barbers** — no.

### Sub-features / actions
- Add / Edit / Delete a tax group.

---

## Technical

### Components
- `src/components/Migrar/screens/Settings/TaxesScreen.jsx`.
- `src/components/atoms/RightModal/BodyTaxesModal.jsx`.
- `RightModal`, `CentralModal`, `CardEditAndDelete`, `EmptyState`.

### State & contexts
- Local state: `data`, `id` (to delete), `isSubmit`, `isModalVisible`, `isModalCancel`, `selectedTaxGroup`, `showResult`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `settings/taxesgroup` | On mount | Returns groups with `taxes[]`. |
| DELETE| `settings/taxesgroup/:id` | On confirming delete | — |

### External dependencies
- `react-i18next`.

### Implementation notes
- **Duplicates functionality** with `/configuration/taxesgroup` (`TaxesGroup.jsx`), which is the old version with a `DataTable`. See [[Taxes Group]].
- Cross-links: [[Settings Root]], [[Taxes Group]], [[Sales Pricing]].
