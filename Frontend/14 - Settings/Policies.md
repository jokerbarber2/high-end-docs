---
title: Policies
tags: [barberlytics, frontend, settings, feature]
updated: 2026-07-20
type: feature
---
# Policies

## Route

`/configuration/policies`

## Functional

### Description
Global editor for the platform's public policies: Terms and Conditions and Privacy Policies, in Spanish and English. These texts are shown on the public screens `/terms/terms-and-conditions` and `/terms/privacy-policies` and in the login policy acceptance flow.

### Flows
1. A user with permission goes to `/configuration/policies`.
2. `GET configuration/policies?action=getCurrenciesPolicies` returns two records:
   - `policy_type === "Terms and Conditions"` — with `policy_content` (EN) and `policy_content_spanish` (ES).
   - `policy_type === "Privacy Policies"` — same.
3. Four CKEditor4 editors are rendered (one per type + language combination).
4. A "Submit" button below each block:
   - "Terms and Conditions" → `POST configuration/policies` with `policy_type: "Terms and Conditions"`.
   - "Privacy Policies" → same endpoint with `policy_type: "Privacy Policies"`.

**Alternative flows / edge cases**
- The editors only render when `CKEditorLoad === true` to avoid loading without initial content.
- The copy on the view "In this section you can have full control of your Policies..." is in mixed Spanish.

### Roles with access
- Depends on `app.permissions["configuration/policies"]`. Typically only super-admin/owner.

### Sub-features / actions
- Edit T&C EN.
- Edit T&C ES.
- Edit Privacy EN.
- Edit Privacy ES.
- Save each block independently.

---

## Technical

### Components
- `src/components/pages/Policies/Policies.jsx`.
- `ckeditor4-react` — `CKEditor` component.

### State & contexts
- `AppContext` — `app.permissions`, `app.menus`.
- Local state: `editorContent`, `editorContentSpanish`, `editorContentPrivacy`, `editorContentPrivacySpanish`, `CKEditorLoad`.

### Endpoints consumed
| Verb | Path | When | Notes |
|-------|------|--------|-------|
| GET   | `configuration/policies?action=getCurrenciesPolicies` | On mount | Returns both types. |
| POST  | `configuration/policies` | On submit per block | Sends `policy_type`, `policy_content`, `policy_content_spanish`, `policy_active: 1`. |

### External dependencies
- `ckeditor4-react` — WYSIWYG editor.
- `react-i18next`.

### Implementation notes
- The `handleEditorChange` methods receive `(event, editor)` from CKEditor4.
- Cross-links: [[Terms and Conditions]], [[Privacy Policies]], [[Settings Root]].
