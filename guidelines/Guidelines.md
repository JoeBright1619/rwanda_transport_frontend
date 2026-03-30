# Smart Public Transport Tracking & Fleet Management – Frontend Agent Guidelines

> **Scope:** This file governs all AI-assisted work inside `prototype/frontend/`.
> For domain rules shared with the backend, see `prototype/shared/guidelines/Guidelines.md`.

Always improve existing components instead of generating new ones unless strictly necessary.

---

## 1. General Coding Guidelines
- Use React functional components with TypeScript strictly (`strict: true`).
- Keep files under 200 lines; extract sub-components or helpers when approaching the limit.
- Refactor repeated logic into helper functions placed in `src/app/lib/`.
- Never use inline styles; use Tailwind utility classes or CSS in `src/styles/`.
- Use clear, transport-domain-specific variable names (e.g., `activeVehicleCount`, `delayedRoutes`).
- Prefer importing existing UI components (`src/app/components/ui/`) over creating new ones.
- Only create new components when a feature genuinely cannot reuse existing elements.
- All new files must have a `.tsx` extension for components and `.ts` for utilities/types.

---

## 2. Project Architecture
```
src/
├── main.tsx                  # App entry point
├── app/
│   ├── App.tsx               # Root component with RouterProvider
│   ├── routes.tsx            # All application routes (react-router v7)
│   ├── components/
│   │   ├── pages/            # Full-page modules (one per system feature)
│   │   ├── ui/               # Reusable UI primitives (shadcn/radix-based)
│   │   ├── layout/           # MainLayout, Sidebar, TopNav
│   │   ├── figma/            # Auto-generated Figma exports – use sparingly
│   │   └── ProtectedRoute.tsx
│   └── lib/
│       ├── types.ts          # Shared TypeScript interfaces
│       ├── mock-data.ts      # Simulated transport data (Kigali, Rwanda)
│       ├── use-vehicle-simulation.ts  # Real-time vehicle movement hook
│       └── auth-context.tsx  # Auth state & role management
└── styles/
    └── theme.css             # Global CSS variables and theme tokens
```

---

## 3. System Modules (Pages)
Each route corresponds to a system module. Do not rename or remove existing routes:

| Path | Component | Purpose |
|---|---|---|
| `/` | `Dashboard` | Operational overview & KPIs |
| `/tracking` | `VehicleTracking` | Live map with vehicle positions |
| `/fleet` | `FleetManagement` | Fleet inventory & status |
| `/routes` | `RouteManagement` | Route configuration & stops |
| `/arrivals` | `ArrivalTimes` | ETA predictions per stop |
| `/passenger` | `PassengerApp` | Passenger-facing view |
| `/dispatch` | `Dispatch` | Trip assignment & dispatching |
| `/drivers` | `Drivers` | Driver profiles & assignments |
| `/maintenance` | `Maintenance` | Maintenance scheduling & logs |
| `/analytics` | `Analytics` | Performance charts & reports |
| `/alerts` | `Alerts` | System alerts & notifications |
| `/admin` | `Administration` | User & system configuration |
| `/security` | `Security` | Access control settings |

---

## 4. Transport System Design Guidelines
- This is a **professional fleet management platform**, not a consumer app.
- Emphasize operational visibility:
  - Real-time vehicle tracking on map (Leaflet / React-Leaflet)
  - Route performance and delay indicators
  - Fleet utilization and maintenance status
  - Passenger demand and analytics
- Avoid e-commerce or social-media design patterns.
- Maintain consistent typography, spacing, and color from `theme.css`.

---

## 5. Dashboard & Page Layout Rules
- Every dashboard must have:
  1. Top navigation bar (system title + user profile + notifications).
  2. Sidebar navigation linking module pages.
  3. Main content area with KPI stat cards, charts, and data tables.
- Key metrics to always surface: active vehicles, delayed routes, fleet utilization, passenger demand.
- Each module page must include:
  1. Page header (title + optional description/breadcrumb).
  2. Filter/control panel for module-specific actions.
  3. Data visualization (charts, KPI cards).
  4. Detailed data table or list.
- Avoid excessive scroll; group related content into clearly defined sections.

---

## 6. Data Visualization Guidelines
- **Charts** (via Recharts): vehicle activity, route performance, passenger trends, maintenance metrics.
- **Maps** (via React-Leaflet): vehicle locations, route paths, stop markers — Kigali, Rwanda coordinates.
- **Tables**: vehicle lists, driver records, route schedules, maintenance logs.
- All visualizations must use data from `lib/mock-data.ts` or `lib/use-vehicle-simulation.ts`. Do not invent new data sources.
- Do not crowd a page with more than 3 charts. Prefer summary cards + one main chart.

---

## 7. Simulation & Mock Data Guidelines
- **Do not create new simulation modules.** Use `lib/use-vehicle-simulation.ts` exclusively.
- All dashboards and tables must populate from `lib/mock-data.ts` exports:
  - `mockVehicles`, `mockRoutes`, `mockStops`, `mockDrivers`, `mockTrips`, `mockMaintenanceRecords`, `mockAlerts`, `mockAnalytics`, `mockUsers`
- Kigali coordinates are the geographic reference for all map features.

---

## 8. UI Component Guidelines
- Buttons, cards, badges, and panels must reflect transport operations:
  - **Primary actions**: Add Vehicle, Dispatch Driver, Update Route, Acknowledge Alert.
  - **Secondary actions**: Export, Filter, View Details.
- Spacing, colors, and typography must align with `theme.css` tokens.
- Do not add purely decorative UI elements.
- Use `sonner` for toast notifications; `lucide-react` for all icons.

---

## 9. Naming Conventions
- Components: PascalCase, transport-domain-specific names.
  - ✅ `VehicleCard`, `RouteTable`, `DriverList`, `FleetStatusCard`, `ArrivalTimePanel`
  - ❌ `Component1`, `CardWidget`, `MyTable`
- Hooks: `use` prefix + descriptive name (`useVehicleSimulation`, `useAuth`).
- Types/interfaces: PascalCase matching domain entities (`Vehicle`, `Driver`, `Route`, `Trip`, `Alert`).
- Files: same name as the primary export (`VehicleTracking.tsx`, `mock-data.ts`).

---

## 10. Tailwind v4 Usage Rules
- This project uses **Tailwind CSS v4** (via `@tailwindcss/vite`). Syntax differences apply:
  - Use CSS-first config in `styles/theme.css` with `@theme {}` blocks.
  - Do not generate a `tailwind.config.js`; configuration lives in CSS.
  - Arbitrary values are supported: `bg-[#1a2b3c]`, `w-[320px]`.
- Never mix Tailwind v3 and v4 patterns in the same file.
- Use `tailwind-merge` (`twMerge`) and `clsx` for conditional class composition.

---

## 11. Responsiveness Guidelines
- Target: **desktop-first** (fleet management consoles run on workstations/large displays).
- Also support: laptops (1280px+) and tablets (768px+). Mobile is out of scope.
- Use Tailwind flex/grid layouts; avoid fixed pixel widths.
- Dashboards must remain readable and functional at 1280×800 viewport.

---

## 12. Authentication & Access Control
- All protected routes must be wrapped in `<ProtectedRoute>`.
- Roles: `admin`, `operator`, `dispatcher`, `passenger` (defined in `lib/types.ts`).
- Administrative features (admin, security pages) must be restricted to `admin` role.
- The `passenger` role must never see fleet management actions (dispatch, maintenance, etc.).
- Use `auth-context.tsx` for reading auth state; never store tokens in `localStorage` directly.

---

## 13. Theme & Styling Guidelines
- `theme.css` is the single source of truth for colors, font sizes, spacing, and shadows.
- Minor color tweaks for chart series, severity badges, and status indicators are allowed.
- Do not introduce new font families or color palettes.
- Use consistent iconography through `lucide-react` only.

---

## 14. Real-World Workflow Alignment
- Pages and dashboards must reflect **real fleet operator workflows**.
- Prioritize **operational visibility and monitoring** over decorative UI.
- Every data panel must make logical sense in the context of public transport operations in Kigali, Rwanda.

---

## 15. AI Modification Rules
- Only modify existing components unless new functionality genuinely requires a new one.
- When generating or changing UI, maintain consistency with the system theme and professional style.
- All mock data used must align with the existing `lib/mock-data.ts` structures and Kigali geography.
- When in doubt about an entity structure, refer to `lib/types.ts` — it is the source of truth for domain types.
- Cross-cutting concerns (naming, API contracts, domain logic) are governed by `prototype/shared/guidelines/Guidelines.md`.
