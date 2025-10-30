# FTTH Monitoring Web Application

## Overview
A comprehensive real-time monitoring and management dashboard for FTTH (Fiber to the Home) network infrastructure. The application provides NOC (Network Operations Center) operators with tools to manage and visualize network devices including POP, OLT, ODC, ODP, and ONT equipment with live status updates via WebSocket.

## Current State
**Status**: ✅ MVP Complete and Functional

The application is fully operational with:
- User authentication (JWT-based)
- Real-time device monitoring with WebSocket updates
- Interactive map visualization using Leaflet
- Complete device management (CRUD operations)
- Alert system with acknowledgment workflow
- Monitoring charts for bandwidth, signal strength, and latency
- PostgreSQL database with full data persistence
- Automated device status simulation (updates every 10 seconds)

## Recent Changes
*Last updated: 2025-10-30*

### Architecture
- **Frontend**: React + Vite + TypeScript
- **Backend**: Express.js + Node.js
- **Database**: PostgreSQL with Drizzle ORM
- **Real-time**: WebSocket (native WebSocket API)
- **State Management**: Zustand + React Query
- **Maps**: Leaflet + react-leaflet
- **Charts**: Recharts
- **UI Components**: shadcn/ui + Tailwind CSS

### Database Schema
- **users**: Authentication with username/password (bcrypt hashed)
- **devices**: Hierarchical FTTH equipment with self-referencing parent-child relationships
- **alerts**: Network alerts linked to devices with acknowledgment tracking

### API Endpoints
**Authentication**:
- `POST /api/auth/login` - User login (returns JWT token)
- `GET /api/auth/me` - Get current user info

**Devices**:
- `GET /api/devices` - List all devices with relationships
- `GET /api/devices/:id` - Get single device with parent/children
- `POST /api/devices` - Create new device
- `PUT /api/devices/:id` - Update device
- `DELETE /api/devices/:id` - Delete device

**Alerts**:
- `GET /api/alerts` - List all alerts with device info
- `PATCH /api/alerts/:id/acknowledge` - Acknowledge alert

**WebSocket**:
- `ws://host/ws` - Real-time device status updates

## User Preferences

### Authentication
- Default admin credentials: `username: admin`, `password: password`
- JWT tokens expire after 7 days
- Passwords hashed with bcrypt (10 rounds)

### Design System
- **Theme**: Professional monitoring dashboard with blue primary color
- **Fonts**: Inter (UI), JetBrains Mono (technical data)
- **Status Colors**:
  - Online: Green (#22c55e)
  - Offline: Red (#ef4444)
  - Warning: Amber (#f59e0b)
  - Maintenance: Blue (#3b82f6)
- **Device Types**:
  - POP (Point of Presence) - Purple
  - OLT (Optical Line Terminal) - Blue
  - ODC (Optical Distribution Cabinet) - Cyan
  - ODP (Optical Distribution Point) - Emerald
  - ONT (Optical Network Terminal) - Indigo

### Data Integrity
- All data persisted in PostgreSQL database
- Real-time updates broadcast via WebSocket
- Device status simulation runs every 10 seconds
- Automatic alert generation for offline devices and weak signals

## Project Architecture

### Directory Structure
```
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── lib/             # Utilities (auth, websocket, query)
│   │   ├── pages/           # Route pages
│   │   └── App.tsx          # Main app with routing
├── server/                   # Express backend
│   ├── auth.ts              # JWT authentication
│   ├── db.ts                # Database connection
│   ├── routes.ts            # API routes + WebSocket
│   ├── storage.ts           # Database operations
│   └── seed.ts              # Database seeding
├── shared/
│   └── schema.ts            # Shared types and Drizzle schema
└── design_guidelines.md     # UI/UX design system
```

### Key Features Implemented
1. **Dashboard**: Statistics cards, device distribution, network status chart, recent updates
2. **Interactive Map**: Leaflet-based visualization with custom markers by device type/status
3. **Device Management**: Table view with filters, search, sorting, and CRUD operations
4. **Device Detail**: Individual device pages with monitoring charts (bandwidth, signal, latency)
5. **Alerts**: Alert list with acknowledgment workflow and severity indicators
6. **Real-time Updates**: WebSocket broadcasts device status changes to all connected clients
7. **Status Simulation**: Automated system that updates device statuses every 10 seconds

### WebSocket Events
- `device:update` - Broadcast when device status/metrics change
- Automatically invalidates React Query cache for seamless UI updates

### Device Hierarchy
```
POP (Point of Presence)
 ├─ ODC (Optical Distribution Cabinet)
 │   ├─ ODP (Optical Distribution Point)
 │   │   └─ ONT (Optical Network Terminal)
 ├─ OLT (Optical Line Terminal)
```

## Development Notes

### Running the Application
- The "Start application" workflow runs `npm run dev`
- Frontend served on port 5000
- Backend API also on port 5000 (Vite proxies API requests)
- WebSocket server on same port at `/ws` path

### Database Management
- Run `npm run db:push` to sync schema changes
- Run `npx tsx server/seed.ts` to create default admin user
- Database automatically provisioned via Replit

### Environment Variables
- `DATABASE_URL` - PostgreSQL connection string (auto-configured)
- `SESSION_SECRET` - JWT signing key (defaults to development key)

### Testing
- Login with admin/password
- Add devices via the "Add Device" button
- Watch real-time status updates on dashboard and map
- View device details and monitoring charts
- Check alerts tab for system notifications

## Future Enhancements (Not in MVP)
- Visual connection lines between parent-child devices on map
- CSV import/export for bulk device management
- Role-based access control (viewer/NOC/admin)
- Manual ping and SNMP testing tools
- Historical status timeline and uptime tracking
- Maintenance window scheduling
- Email/SMS notifications for critical alerts
- Advanced analytics and reporting
