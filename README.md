# MTN / Netco — Security Intelligence Dashboard (Editable Demo)

An **empty, editable demo** of a unified Security Operations Centre (SOC) console for MTN / Netco
infrastructure protection. Nothing is pre-filled — **you** add, edit and delete your own records in
every module, compile your own reports, and the dashboard saves everything in your browser.

> Built as a single-page, zero-dependency static app (plain HTML/CSS/JS — no framework, no build
> step, no backend). Desktop-optimised.

## Live demo

- **Sign-in:** `index.html` (any Operator ID / password / 6-digit code)
- **Console:** `dashboard.html`

## How to use it

1. Open any module from the left menu — each starts **empty** with a clear prompt.
2. Click **➕ Add …** to create a record. A form opens; fill it in and **Save**.
3. Click any row to **edit** it, or use **Delete** to remove it.
4. On **Investigations** or **Reports**, click **Compile report** → give it a title and type, add as
   many **sections** as you need (Summary, Findings, Recommendations…), and save. Saved reports can
   be reopened, **edited**, or **printed**.
5. On **Dispatch & Assignment**, add tasks and **drag the cards** between columns to update status.
6. Everything you enter is **saved in your browser**. The **Overview** page has an editable briefing
   note and a **Reset demo data** button to start fresh.

## Modules (all editable)

Executive Overview · Response Tracking · Dispatch & Assignment · Infrastructure & Alarms ·
Fuel Intelligence · Power & Environment · Site Monitoring · Workforce · Contractor Intel ·
Investigations (cases + reports) · Risk & Prediction · GIS Mapping · Reports & Analytics

## Features

- **Add / edit / delete** records in every module via simple forms.
- **Interactive report builder** — title, type, date and unlimited sections; preview, edit, print.
- **Drag-and-drop dispatch board** to move tasks through the workflow.
- **Light & dark themes** (top-bar toggle, remembered) and a **collapsible sidebar**.
- **Role switcher** — seven roles gate which modules are visible.
- **Saved in the browser** (localStorage) — your demo keeps what you build between sessions.

## Run locally

It's static — open `index.html`, or serve the folder:

```bash
python -m http.server 8080   # then visit http://localhost:8080
```

## Note

This is a demo scaffold for shaping the layout and workflows. Live system integrations
(Response24/BPC, Smartlock/iCrypto, CCTV/VMS, fuel sensors, SAPS) and a shared backend would be the
next step beyond this browser-only prototype.
