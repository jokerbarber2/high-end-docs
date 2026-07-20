---
title: POS & Payroll
tags: [barberlytics, frontend, pos-payroll, index]
updated: 2026-07-20
type: index
---
# POS & Payroll

Management of points of sale, transactions, payroll, and team commissions.

## Index

- [[Sales Tips]] — configuration of tip percentages/amounts.
- [[Payroll]] — payroll report and download by type (Commission, Rent, Salary).
- [[Transactions]] — listing and detail of the business's raw transactions.
- [[Team Commission]] — configuration of commission deduction rules.

## Routes

| Route | Component |
|------|-----------|
| `/sales-tips` | `TipsScreen` |
| `/payroll` | `PayrollTabs` |
| `/transactions` | `Transactions` |
| `/transactions/view/:id` | `TransactionsView` |
| `/team-commission` | `CommissionsScreen` |

## Main endpoints

| Verb | Route | Use |
|-------|------|-----|
| GET / POST / PUT | `settings/tips` | Tips config (get, create, default). |
| GET | `payroll?type=COMMISSION|RENT|SALARY&locationId=&startDate=&endDate=` | Payroll data. |
| GET | `payroll/export?mode=csv|excel|pdf&locationId=&startDate=&endDate=` | Download. |
| GET | `transactions` | Listing. |
| GET / PUT | `transactions/:id` | Detail, update status. |
| GET / POST | `commissions` | Commission rules config. |
