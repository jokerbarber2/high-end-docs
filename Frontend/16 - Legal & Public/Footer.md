---
title: Footer
tags: [barberlytics, frontend, legal-public, feature]
updated: 2026-07-20
type: feature
---
# Footer

## Route

`internal` — shared component. It is rendered embedded in each public screen that needs it (it is not centralized in the layout).

## Functional

### Description
Branding label "Developed by Webtronick LLC © \<year\>" that appears in the footer of all public screens (Login, VerifyOTP, ForgotNumber, SignUp, Contact, Terms, Privacy, 404). It includes a floating `?` button that navigates to the contact screen.

### Visual structure
```
Developed by Webtronick LLC © 2025          [ Company link  |  Help ? ]
```

- **Left**: text with a link to `https://webtronick.com`.
- **Right**: "Company" link to Webtronick and/or a floating `?` button to `/authenticate/contact`.

### Flows
1. Any public screen renders the footer directly (not via a layout).
2. Click on "Webtronick LLC" → opens `https://webtronick.com` in a new tab.
3. Click on `?` → navigates to `/authenticate/contact`.

**Alternative flows / edge cases**
- The `src/components/organisms/Footer.jsx` component exists but is **not always imported**: public screens duplicate the `<div className="footer-branch">...</div>` block inline. Clear technical debt.

### Roles with access
- **All** (public).

---

## Technical

### Component
- `src/components/organisms/Footer.jsx` — the "canonical" but little-used version. Content:
  ```jsx
  <div className="footer-branch">
      <div className="d-flex justify-content-between">
          <span className="light text-gray company">
              Developed by <a className="company-branch-link" ...>Webtronick LLC</a> &copy; {new Date().getFullYear()}
          </span>
          <ul className="important-links">
              <li><a href="https://webtronick.com/" ...>Company</a></li>
          </ul>
      </div>
  </div>
  ```

### Inline uses (duplicated block)
Each of these files manually repeats the markup (with slight variations — some add the floating `?` button):
- `src/components/pages/Error404.jsx`
- `src/components/pages/ForgotNumber.jsx`
- `src/components/pages/TermsAndConditionsScreen.jsx`
- `src/components/pages/PrivacyPoliciesScreen.jsx`
- `src/components/pages/SignUp.jsx`
- `src/components/pages/Login.jsx`
- `src/components/pages/VerifyOTP.jsx`
- `src/components/pages/Contact.jsx`

### State & contexts
- None (static component).

### Endpoints consumed
- None.

### External dependencies
- Font Awesome (icon `fa-regular fa-circle-question` for the `?`).

### Implementation notes
- **Technical debt**: consolidate all the inline uses into the `<Footer />` component.
- The "branch label" (Webtronick LLC) is a licensing/agreement requirement with the base template provider.
- Cross-links: [[Terms and Conditions]], [[Privacy Policies]], [[404]].
