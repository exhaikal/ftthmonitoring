# FTTH Monitoring Dashboard - Design Guidelines

## Design Approach

**Selected Approach**: Design System-Based (Material Design + Modern Monitoring Dashboard Patterns)

**Justification**: This is a utility-focused, data-intensive network operations application where clarity, efficiency, and real-time data visualization are paramount. Drawing from Material Design principles combined with modern monitoring dashboard patterns (Grafana, Datadog, Linear's data views) to create a professional, scannable interface for NOC operators.

**Key Design Principles**:
- Data-first hierarchy: Critical information always visible
- Status-driven design: Clear visual feedback for network health
- Efficient scanning: Grid-based layouts for quick data processing
- Operational clarity: Minimize cognitive load during incident response

---

## Core Design Elements

### A. Typography

**Primary Font Family**: Inter (Google Fonts)
- Excellent readability for data-dense interfaces
- Wide range of weights for hierarchical clarity

**Secondary Font Family**: JetBrains Mono (for technical data)
- Used exclusively for IP addresses, device IDs, technical specs

**Typography Scale**:
- Page Titles: text-2xl (24px), font-semibold
- Section Headers: text-lg (18px), font-semibold
- Card Titles: text-base (16px), font-medium
- Body Text: text-sm (14px), font-normal
- Data Labels: text-xs (12px), font-medium, uppercase tracking-wide
- Technical Data (IPs, IDs): text-sm, font-mono

---

### B. Layout System

**Spacing Units**: Tailwind units of 2, 4, 6, 8, and 12
- Micro spacing (gaps, padding): p-2, gap-2
- Standard spacing (cards, sections): p-4, p-6, gap-4
- Section spacing: p-8, py-12
- Page margins: px-6, px-8

**Grid Structure**:
- Dashboard: 12-column grid (grid-cols-12)
- Stat cards: 4-column layout (grid-cols-1 md:grid-cols-2 lg:grid-cols-4)
- Device tables: Full-width with horizontal scroll on mobile
- Device detail: 2-column layout (8-4 split for content-sidebar)

**Container Widths**:
- Main content: max-w-7xl with px-6
- Tables: Full-width within container
- Modals/Forms: max-w-2xl

---

### C. Component Library

#### Navigation
**Top Navbar** (sticky position):
- Full-width with subtle bottom border
- Left: Logo + App name "FTTH Monitor"
- Center: Primary navigation links (Dashboard, Map, Devices, Alerts, Settings)
- Right: Alert badge counter (red dot with number), user profile dropdown
- Height: h-16
- Background: Solid with slight elevation shadow

#### Status Indicators
**Status Badges** (critical for monitoring):
- Online: Green pill badge with green dot indicator
- Offline: Red pill badge with red dot indicator
- Warning: Amber pill badge with amber dot indicator
- Maintenance: Blue pill badge with blue dot indicator
- Size: px-3 py-1, text-xs font-medium, rounded-full
- Dot indicator: w-2 h-2 rounded-full positioned left of text

**Signal Strength Indicator**:
- Horizontal bar visualization with 5 segments
- Green: > -20 dBm (excellent)
- Amber: -20 to -25 dBm (good)
- Red: < -25 dBm (poor)

#### Cards
**Stat Cards** (Dashboard summary):
- Border radius: rounded-lg
- Padding: p-6
- Border: border with subtle shadow
- Layout: Icon (top-left) + Label (below) + Large number (prominent) + Trend indicator (bottom)
- Icon size: w-10 h-10 in colored circular background

**Device Cards** (List view alternative):
- Compact design: p-4
- Header: Device name + type badge
- Body: Parent relationship, IP, status
- Footer: Quick actions (View, Edit, Delete icons)

#### Data Tables
**Device Table**:
- Full-width, horizontally scrollable on mobile
- Sticky header with subtle background
- Row hover state with background change
- Alternate row shading for scanability
- Column headers: Sortable with arrow indicators
- Columns: Checkbox, Name, Type badge, Parent, IP (mono font), Status badge, Signal bars, Actions
- Row height: h-12 for comfortable scanning
- Action buttons: Icon-only (Edit, Delete, Map pin)

**Table Controls** (above table):
- Left: Search input with icon (w-64)
- Center: Filter dropdowns (Type, Status, Parent)
- Right: Add device button (primary) + Export button (secondary)

#### Forms
**Add/Edit Device Form**:
- Two-column layout on desktop (grid-cols-2 gap-6)
- Single column on mobile
- Field groups with clear labels (text-sm font-medium mb-2)
- Input fields: Full-width, h-10, border rounded-md, focus ring
- Dropdowns: Custom select with icon indicators
- Map picker: Embedded Leaflet map (h-64) with click-to-place marker
- Coordinate display: Read-only inputs showing selected lat/lon in mono font
- Button group: Right-aligned with Cancel (secondary) + Save (primary)

#### Map Interface
**Interactive Map** (Leaflet):
- Full viewport height minus navbar (h-[calc(100vh-4rem)])
- Marker types: Custom SVG icons for each device type (POP, OLT, ODC, ODP, ONT)
- Marker clustering: Enabled with count badges
- Popup on click: Compact card (w-64) with device name, status badge, signal, CTA to detail page
- Map controls: Top-right positioning with custom styled buttons
- Connection lines: Dashed lines connecting parent-child devices (toggleable layer)

**Map Legend** (floating panel):
- Bottom-left position
- Semi-transparent background with backdrop blur
- Icon + label for each device type
- Toggle switches for layers (Devices, Connections, Clusters)

#### Alert Panel
**Alert Dashboard**:
- Alert cards in vertical list
- Each card: Left accent border (red/amber based on severity)
- Card content: Device name + Issue description + Timestamp
- Right side: Acknowledge button
- Badge count in navbar updates in real-time

**Alert Card Structure**:
- p-4 with border-l-4 for severity indication
- Heading: Device name (font-medium) + status badge
- Body: Issue details (text-sm)
- Footer: Timestamp (text-xs) + Acknowledge button (if not acknowledged)

#### Charts & Visualizations
**Device Detail Charts** (using Recharts):
- Chart container: Full-width, h-64
- Three chart types: Line chart for bandwidth, Area chart for signal, Bar chart for latency
- Time range selector: Pills for 1h, 24h, 7d (above charts)
- Chart styling: Clean grid lines, subtle area fills, distinct line colors
- Tooltip: Custom styled with device values in mono font

**Dashboard Overview Chart**:
- Stacked area chart showing total online/offline devices over 24h
- Full-width, h-80
- Legend positioned bottom-right

#### Buttons
**Primary Actions**:
- px-4 py-2, rounded-md
- Icon + text combination
- Add Device: Plus icon + "Add Device"

**Secondary Actions**:
- Same size, outline variant
- Export, Filter buttons

**Icon Buttons** (table actions):
- w-8 h-8, rounded-md
- Icon only with hover tooltip

#### Device Detail Page
**Layout Structure**:
- Header section: Device name (text-3xl font-bold) + Type badge + Status badge
- Info grid (grid-cols-3 gap-6): Parent device, IP address, Vendor/Model, Last seen, Signal RX/TX, Bandwidth
- Charts section: Three charts stacked vertically with spacing
- Related devices section: Cards showing children devices in grid
- Actions bar: Edit button, Delete button, View on map button

#### WebSocket Status Indicator
**Connection Status** (bottom-right corner):
- Small floating badge
- Green dot + "Connected" when live
- Red dot + "Disconnected" when offline
- Subtle pulse animation on connected state

---

### D. Interactions & Animations

**Use Sparingly**:
- Status badge transitions: Smooth color change on update (transition-colors duration-300)
- Card hover: Subtle elevation change (hover:shadow-md transition-shadow)
- Real-time updates: Brief highlight flash on row when data updates (bg-amber-50 for 1s)
- Map marker pulse: Gentle pulse on newly offline devices

**No Animation**:
- Table sorting
- Form interactions
- Button clicks beyond standard states

---

## Page-Specific Layouts

### /dashboard
Grid layout (grid-cols-12):
- Row 1: 4 stat cards (col-span-3 each)
- Row 2: Global monitoring chart (col-span-8) + Recent alerts sidebar (col-span-4)
- Row 3: Device type breakdown cards (col-span-6 each)

### /map
Single full-height map with floating panels:
- Legend (bottom-left)
- Quick add device button (top-left below map controls)
- Device popup on marker click

### /devices
Standard data table layout:
- Table controls bar
- Full-width data table
- Pagination at bottom

### /devices/:id
Two-column layout (grid-cols-3):
- Main content (col-span-2): Header, Info grid, Charts
- Sidebar (col-span-1): Quick stats, Related devices, Connection path tree

### /alerts
Single column layout:
- Summary stats at top (Active alerts count, Acknowledged today)
- Filter tabs: All, Active, Acknowledged
- Alert cards list

---

## Icons
**Library**: Heroicons (via CDN)
- Consistent 20px or 24px sizing
- Outline style for most interface elements
- Solid style for filled status indicators and badges

---

## Accessibility
- All status information conveyed with both badge text and dot indicators
- Form labels properly associated with inputs
- Keyboard navigation for all interactive elements
- Focus visible states on all controls
- ARIA labels for icon-only buttons
- Table headers use proper scope attributes
- Real-time updates announced to screen readers