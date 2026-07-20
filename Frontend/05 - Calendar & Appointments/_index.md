---
title: Calendar & Appointments
tags: [barberlytics, frontend, calendar-appointments, index]
updated: 2026-07-20
type: index
---
# Calendar & Appointments

Management of the barbershop calendar, creation and display of appointments, search, checkout, and the public booking flow.

## Index

- [[Calendar]] — main screen `/calendar` with day / agenda / month views, individual and team calendars.
- [[Search Appointment]] — quick search screen for current appointments.
- [[Checkout Appointment]] — payment flow for a completed appointment.
- [[Customer Appointment Detail]] — appointment detail view from the customer profile.
- [[Booking (public)]] — public booking stub (`/booking`).

## Main endpoints

| Verb | Route | Usage |
|-------|------|-----|
| GET | `/calendar` | Calendar data for a barber / team. |
| GET | `/calendar/month`, `/calendar/month/team` | Data aggregated by month. |
| GET | `/calendar/month/:userId` | Monthly data for one barber. |
| GET | `/calendar/:bookingId` | Detail of an appointment (via CalendarViewAppointment). |
| GET | `/agenda` | Paginated list of appointments. |
| GET | `/booking/current-appointments` | All current appointments for the search. |
| PUT | `/booking/:id` | Update (drag-and-drop, status change). |
| GET | `/customers/:appointmentId/appointments/detail` | Detail from the customer. |
| GET | `/bills/:id` | Bill detail (checkout). |

## Roles with access

- Barbers/self-employed (5, 6): view of only their own calendar (barber).
- Owner/Admin/Manager/Receptionist (1-4): team view by default.
