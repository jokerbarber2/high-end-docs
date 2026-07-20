---
title: 08 - Team
tags: [barberlytics, frontend, team, index]
updated: 2026-07-20
type: index
---
# 08 - Team

Index for Barberlytics' Team module. It covers barber management (commission and rent), managers/receptionists, levels, schedules, lineups (walk-in/online and booking), activation by location, and team notifications.

## Screens

- [[Barbers List]] — `/team/barbers` with internal tabs Barbers, Levels, Working Hours, and (if permitted) Managers.
- [[Barber Commission Form]] — Create/edit a commission barber (`/team/barbers/create/commission`, `/team/barbers/edit/commission/:id`).
- [[Barber Rent Form]] — Create/edit a rent barber (`/team/barbers/create/rent`, `/team/barbers/edit/rent/:id`).
- [[Barber View]] — Barber detail with tabs (`/team/barbers/view/:type/:id`).
- [[Managers & Receptionists]] — CRUD and view of administrative profiles: business/owner (`3`), local admin (`4`), receptionist (`7`).
- [[Users]] — `/team/users` alternate listing of team members (all profiles).
- [[Barber Users (permissions & services)]] — Barber view/permissions/services from `/team/usersbarber/*`.
- [[Barber Levels]] — CRUD of barber levels (`/team/barber-level`).
- [[Working Hours]] — Weekly schedule view for the team (embedded as a tab in Barbers List, no active direct route).
- [[Barbers Lineup]] — Barber order for walk-in and online (`/team/barbers/lineup`).
- [[Booking Lineup]] — Assignment order for online appointments (`/team/booking/lineup`) with Barber and Level tabs.
- [[Team Activate]] — Activate/deactivate members by location (`/team/activate`) with Barbers and Managers tabs.
- [[Barber Notifications]] — Barber notification preferences (`/notificaciones/barbers/...`).

## User profiles (`app.profile`)

| ID | Profile | Description |
|----|--------|-------------|
| 1 | Super Admin (Barberlytics) | Full system access. |
| 2 | Reserved | — |
| 3 | Owner / Business | Business owner (multi-location). |
| 4 | Local Admin / Manager | Manages a single location. |
| 5 | Barber Commission | Commission barber. |
| 6 | Barber Rent | Rent barber (self-employed). |
| 7 | Receptionist / Front Desk | Receptionist. |
| 8 | (Generic barber) | — |

## Main endpoints

| Resource | Base endpoint |
|---------|---------------|
| Team CRUD | `app/team` (POST/PUT), `team/barbers`, `team/managers` |
| Barber user | `team/usersbarber` |
| Levels | `team/barber-level` |
| Users | `team/users` |
| Schedule | `team/schedule` |
| Lineup walkin/online | `team/barbers/lineup/walkin-online` |
| Lineup booking | `team/booking/lineup` |
| Barber notifications | `team/usersnotifications` |
| Activate | `team/barbers/*/active`, `*/inactive` |
| Delete | `team/barbers/delele-users`, `team/managers/delete-users` |

## Permissions

Keys used in `app.permissions`:
- `team/barbers` — barber CRUD.
- `team/managers` — CRUD for managers/receptionists.
- `team/levels` — level CRUD.
- `team/users` — alternate user listing.
- `team/barbers/lineup` — walk-in/online lineup.
- `team/barbers/lineup/walkin-online` — booking lineup.
