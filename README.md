# Nexus CRM

A working CRM built with React (Vite) and Tailwind CSS. Front-end only — all data
lives in the browser's localStorage, so there is no server, no database and no
signup.

## What's inside

- **Dashboard** — open pipeline, weighted forecast, won this month, win rate,
  6-month revenue trend, pipeline by stage, top open deals, follow-ups, recent
  activity, leads to work.
- **Leads** — search, status/source/owner filters, score, notes, CSV import and
  export, and one-click convert to company + contact + deal.
- **Contacts** — company links, tags, owner, related deals in the edit dialog,
  CSV import/export.
- **Companies** — industry, city, size, linked contacts and open pipeline value,
  CSV import/export.
- **Pipeline** — kanban board across six stages with drag and drop on desktop
  and a "Move to" selector on touch screens. Every move is logged.
- **Tasks** — grouped by Overdue / Today / Tomorrow / This week / Later, linked
  to a deal, lead or company, priority and owner.
- **Reports** — won revenue by month, stage funnel, win rate by owner, deals by
  source, biggest wins, average deal size and sales cycle, CSV export.
- **Settings** — switch the active user to see each role, workspace settings,
  role permission matrix, full JSON backup and restore, demo data reset.

## Run it

Fastest: open `dist/index.html` in a browser. It is a single self-contained file
(JS and CSS inlined), so it works from disk with no server.

With the dev server:

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # writes dist/index.html (single file)
```

## Roles

| Role | Create | Edit | Settings | Reset data |
|---|---|---|---|---|
| Admin | Yes | All records | Yes | Yes |
| Manager | Yes | All records | No | No |
| Sales rep | Yes | Own records only | No | No |
| Viewer | No | Read only | No | No |

Switch the active user in **Settings → Active user** to try each role.

## Data

- Everything is stored under the localStorage key `nexus-crm-state-v1`.
- Seed data is generated relative to today's date, so the demo always looks
  current.
- **Settings → Data and storage** exports the whole state as JSON and restores
  it. **Reset demo data** puts the original seed back.
- Clearing site data (or opening the file in a private window) starts fresh from
  the seed.

## Project layout

```
src/
  App.jsx              app shell: sidebar, topbar, global search, routing
  store.jsx            reducer + localStorage persistence + permissions
  build.js             build stamp shown in the footer and Settings
  data/seed.js         demo data (dates relative to today)
  lib/
    constants.js       stages, lead statuses, sources, roles, colour tones
    format.js          INR formatting, dates, due labels, month helpers
    csv.js             CSV build/parse/download, JSON download
    permissions.js     role based access rules
    router.js          hash routing
  components/
    ui.jsx             buttons-as-classes, Modal, Badge, Table, Toasts, etc.
    charts.jsx         BarChart, TrendChart, HBars, Funnel (no chart library)
    icons.jsx          inline SVG icon set
  pages/               Dashboard, Leads, Contacts, Companies, Pipeline,
                       Tasks, Reports, Settings
```

No routing library, no chart library, no component library — React plus
Tailwind only.

## Notes

- Numbers are in Indian rupees and use lakh/crore notation (₹12.4L, ₹1.45Cr).
- The build stamp (footer + Settings) tells you which build you are looking at.
