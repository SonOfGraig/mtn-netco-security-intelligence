# MTN / Netco — Security Intelligence Dashboard

A unified **Security Operations Centre (SOC) command console** prototype for protecting MTN / Netco
infrastructure: physical security, network & power monitoring, armed-response coordination,
contractor oversight, investigations, and predictive intelligence — in one console.

> **Prototype · simulated data.** All figures, sites, incidents, people and cases are synthetic.
> No live system integrations are connected. Built as a single-page, zero-dependency static app
> (hand-rendered SVG charts and map — no external libraries, no build step).

## Live demo

- **Sign-in:** `index.html`
- **Console:** `dashboard.html`

> Demo login accepts any Operator ID / password and any 6-digit code.

## Modules

**Operations** — Executive Overview · Response Tracking · **Dispatch & Assignment** ·
Infrastructure & Alarms · Fuel Intelligence · Power & Environment
**Oversight** — Site Monitoring · **Workforce / Personnel** · Contractor Intel · Investigations
**Intelligence** — Risk & Prediction · GIS Mapping · Reports & Analytics

### Interactive features (built on top of the base prototype)
- **Light & dark themes** — toggle from the top bar; choice is remembered. Desktop-optimised layout.
- **Sign out & Close tab** — pinned at the bottom of the sidebar.
- **Guided tours** — every page has a **Page guide** button (top-right) that runs a plain-language,
  spotlight walkthrough explaining each section. The tour launches automatically the first time you
  visit a page, so non-technical users can understand the system without training.
- **Dispatch & Assignment board** — drag incidents / work-orders onto on-site employees, and across
  a Kanban (`Unassigned → Assigned → En Route → On Scene → Resolved`). Native HTML5 drag-and-drop.
- **Workforce / Personnel roster** — technicians, armed responders, site guards and investigators
  with check-in status, skills, current load and assigned work.
- **Evidence & case management** — per-case evidence repository, CCTV evidence linking, suspect
  profile and court tracking.
- **Customizable Overview** — drag to reorder the KPI tiles; layout is remembered.
- **Persistence** — assignments, evidence, tour progress and layout are saved to the browser
  (`localStorage`), so the demo survives a refresh. Clearing site data resets the seeded demo state.

## Framework coverage

Every module in the *Security Intelligence Dashboard Framework* maps to a page:

| Framework section | Page |
| --- | --- |
| Executive Dashboard Overview | Executive Overview |
| A. External Security Monitoring (Response24 / BPC / SAPS) | Response Tracking |
| B.1 Fuel Monitoring Intelligence | Fuel Intelligence |
| B.2 Infrastructure Protection · B.3 Tech Violation · B.4 Alarm & Surveillance | Infrastructure & Alarms |
| C. Site Operations & Maintenance Oversight | Site Monitoring |
| D. Contractor Intelligence & Compliance | Contractor Intel |
| E. Investigation & Intelligence Case Management | Investigations (+ evidence repository) |
| F. Power & Environmental Monitoring | Power & Environment |
| G. Risk Mitigation & Predictive Intelligence | Risk & Prediction |
| H. GIS & Mapping Intelligence | GIS Mapping |
| I. Reporting & Analytics Centre | Reports & Analytics |
| Work assignment to on-site personnel | **Dispatch & Assignment** · **Workforce** (new) |

The proposed layout (top bar · left menu · main screen · right panel) and all seven user roles from
section 4 of the framework are implemented.

## Roles

Role-based navigation gates which modules each operator sees: Security Intelligence Manager (full),
Regional Security Manager, Investigator, Response Controller, Site Coordinator, Executive, Contractor.
Switch roles from the avatar selector in the top-right.

## Run locally

It's static — open `index.html` in any modern browser, or serve the folder:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Tech

Plain HTML / CSS / JavaScript. No framework, no dependencies, no backend — deployable as static
files (e.g. GitHub Pages).
