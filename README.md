# NORTH&HALE — Admin Dashboard

The reservations dashboard for the barber prototype, split out from
[Ethar-Studio/Barber-prototype-3](https://github.com/Ethar-Studio/Barber-prototype-3).

Open `admin.html` in a browser (or serve statically). No build step —
vanilla HTML/CSS/JS plus a Tailwind CDN.

## Features

- KPIs: total revenue, today's bookings, upcoming, average ticket
- Orders table (desktop) / card list (mobile) with search and status filters
- **Confirm** action per reservation — the green check marks an order as
  Confirmed (مؤكَّد), persisted to `localStorage`
- EN/AR with full RTL support; Arabic is the default
- 16 mock reservations are seeded into `localStorage` (`bp3.orders.v3`) on
  first load; Re-seed and Clear live in the `⋯` menu

## Files

| File                | Purpose                                    |
| ------------------- | ------------------------------------------ |
| `admin.html`        | The dashboard (markup, styles, and logic)  |
| `assets/data.js`    | Barbers, services, helpers (`BP3` global)  |
| `assets/i18n.js`    | EN/AR strings + language switching         |
| `assets/styles.css` | Shared design tokens and base components   |

## Note

The sidebar's "Back to site" and "New booking" links point to the public
site pages (`index.html`, `book.html`), which live in the
Barber-prototype-3 repo, not here.
