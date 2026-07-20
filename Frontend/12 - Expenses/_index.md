---
title: Expenses
tags: [barberlytics, frontend, expenses, index]
updated: 2026-07-20
type: index
---
# Expenses

Index of the expenses module. Barberlytics distinguishes between fixed expenses (recurring: rent, utilities, etc.) and variable ones (one-off purchases). They are listed and managed per location.

## Screens

- [[Expenses List]] — Main listing `/expenses` with Fixed and Variable tabs.
- [[Expenses Fixed]] — Create/edit/view a fixed expense (`/expenses/fixed/*`).
- [[Expenses Variable]] — Create/edit/view a variable expense (`/expenses/variable/*`).

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Fixed expenses | `expenses/fixed` |
| Fixed expenses params | `expenses/fixed/params` (`expensefixed_frequencies`) |
| Variable expenses | `expenses/variable` |

## Permissions

Keys in `app.permissions`:
- `expenses` — unified CRUD (view/create/update/delete). Note: the sub-types use the same `expenses` key in the current code (comments show that separate `expenses/fixed` and `expenses/variables` keys were previously considered).

## Notes

- Each tab loads independently when the profile or location changes.
- The forms use `react-hook-form` with standard validation and share `UploadGallery` to attach receipts.
