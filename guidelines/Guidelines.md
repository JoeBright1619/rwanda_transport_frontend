# Smart Public Transport Tracking and Fleet Management System – IDE Agent Guidelines

Always improve existing components instead of generating new ones unless necessary.

---

## 1. General Coding Guidelines
- Use React functional components with TypeScript.
- Keep components small and reusable; avoid >200 lines per file.
- Refactor repeated code into helper functions in `src/app/lib`.
- Avoid inline styles; use Tailwind or CSS in `src/styles`.
- Use clear, descriptive variable names tied to transport operations.
- Prefer importing existing UI components over creating new ones.
- Only create new components if functionality cannot be reused.

---

## 2. Project Architecture Guidelines
- `components/pages`: Full pages representing system modules.
- `components/ui`: Reusable UI elements (cards, buttons, tables, badges, panels).
- `components/layout`: Layout elements (navigation bars, sidebars, headers).
- `components/figma`: Auto-generated Figma components; use sparingly.
- `lib`: Utilities, mock data, simulation logic.
- `styles`: Global CSS, Tailwind setup, theme styles.

---

## 3. Transport System Design Guidelines
- Interface represents a smart public transport monitoring platform.
- Emphasize professional fleet management dashboards:
  - Real-time monitoring
  - Vehicle tracking
  - Route management
  - Operational analytics
- Avoid consumer-style designs (e.g., e-commerce layouts).
- Maintain consistent typography, spacing, and alignment.

---

## 4. Dashboard Layout Guidelines
- Dashboards must include:
  - Top navigation bar with system title and user profile.
  - Sidebar navigation for modules.
  - Main content area with statistics cards, charts, tables.
- Highlight important operational metrics:
  - Active vehicles
  - Delayed routes
  - Fleet utilization
  - Passenger demand
- Allow minor theme color tweaks for readability, but keep professional look.

---

## 5. Page Design Guidelines
- Each system module page should include:
  1. Page header with title and optional description.
  2. Filter or control panel for module-specific actions.
  3. Data visualization components (charts, graphs, KPI cards).
  4. Tables or lists for detailed information.
- Avoid long scrolling; group related content in sections.

---

## 6. Data Visualization Guidelines
- Use charts for:
  - Vehicle activity
  - Route performance
  - Passenger demand trends
  - Fleet maintenance metrics
- Use tables for:
  - Vehicle lists
  - Driver information
  - Route schedules
  - Maintenance records
- Populate with existing simulated/mock data from `lib/use-vehicle-simulation.ts` and `lib/mock-data.ts`.
- Avoid overcrowding pages with too many charts.

---

## 7. Simulation & Mock Data Guidelines
- Do **not create new simulation modules**; use existing ones in `lib`.
- All data components should use existing mock data for:
  - Vehicle locations
  - Arrival times
  - Route progress
  - Fleet activity
- Use mock data to populate dashboards and tables to make the interface look live.

---

## 8. UI Component Guidelines
- Buttons, cards, tables, badges, and panels should reflect transport operations.
- Buttons example:
  - Primary: Add Vehicle, Dispatch Driver, Update Route, View Tracking.
  - Secondary: Optional actions supporting main tasks.
- Maintain consistent spacing, colors, and typography from `theme.css`.
- Avoid generating decorative UI; keep professional.

---

## 9. Tables and Lists
- Tables for operational data must:
  - Support sorting and filtering.
  - Use mock/simulated data.
  - Follow professional fleet management style.
- Examples: VehicleTable, DriverList, RouteTable, MaintenanceLog.

---

## 10. Naming Conventions
- Use transport-specific descriptive names:
  - VehicleCard
  - RouteTable
  - DriverList
  - FleetStatusCard
  - ArrivalTimePanel
- Avoid generic names like Component1, CardWidget.

---

## 11. Responsiveness Guidelines
- Design should work on:
  - Desktop screens
  - Laptops
  - Tablets
- Use flex or grid layouts; avoid fixed widths.
- Ensure dashboards remain readable at different screen sizes.

---

## 12. Security & Access Control
- Protected pages should use `ProtectedRoute`.
- Administrative features should require authentication.
- Avoid exposing sensitive actions in pages accessible to passengers.

---

## 13. Theme & Styling Guidelines
- Use `theme.css` as primary style reference.
- Subtle color tweaks allowed for clarity on cards, charts, and alerts.
- Avoid introducing completely new palettes; maintain professional dashboard look.
- Use consistent typography, spacing, and iconography across all modules.

---

## 14. Real-World Workflow Alignment
- Pages and dashboards should reflect **real fleet operator workflows**.
- Prioritize **operational visibility and monitoring** over decorative UI.
- Data panels should make sense in the context of public transport operations.

---

## 15. AI Modification Rules
- Only modify existing components unless functionality requires a new one.
- When generating or changing UI, maintain consistency with the system theme and professional style.
- Ensure all mock data used aligns with existing simulations.
<!--

System Guidelines

Use this file to provide the AI with rules and guidelines you want it to follow.
This template outlines a few examples of things you can add. You can add your own sections and format it to suit your needs

TIP: More context isn't always better. It can confuse the LLM. Try and add the most important rules you need

# General guidelines

Any general rules you want the AI to follow.
For example:

* Only use absolute positioning when necessary. Opt for responsive and well structured layouts that use flexbox and grid by default
* Refactor code as you go to keep code clean
* Keep file sizes small and put helper functions and components in their own files.

--------------

# Design system guidelines
Rules for how the AI should make generations look like your company's design system

Additionally, if you select a design system to use in the prompt box, you can reference
your design system's components, tokens, variables and components.
For example:

* Use a base font-size of 14px
* Date formats should always be in the format “Jun 10”
* The bottom toolbar should only ever have a maximum of 4 items
* Never use the floating action button with the bottom toolbar
* Chips should always come in sets of 3 or more
* Don't use a dropdown if there are 2 or fewer options

You can also create sub sections and add more specific details
For example:


## Button
The Button component is a fundamental interactive element in our design system, designed to trigger actions or navigate
users through the application. It provides visual feedback and clear affordances to enhance user experience.

### Usage
Buttons should be used for important actions that users need to take, such as form submissions, confirming choices,
or initiating processes. They communicate interactivity and should have clear, action-oriented labels.

### Variants
* Primary Button
  * Purpose : Used for the main action in a section or page
  * Visual Style : Bold, filled with the primary brand color
  * Usage : One primary button per section to guide users toward the most important action
* Secondary Button
  * Purpose : Used for alternative or supporting actions
  * Visual Style : Outlined with the primary color, transparent background
  * Usage : Can appear alongside a primary button for less important actions
* Tertiary Button
  * Purpose : Used for the least important actions
  * Visual Style : Text-only with no border, using primary color
  * Usage : For actions that should be available but not emphasized
-->
