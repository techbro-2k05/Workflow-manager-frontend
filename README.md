# Workflow Manager — Frontend

Frontend for the Workflow Manager application. Built with **React 18**, **TypeScript**, and **Vite**, it consumes the Spring Boot backend APIs for workforce scheduling, shift management, leave requests, authentication, dashboards, and more.

## Tech Stack

- **Language:** TypeScript
- **Framework:** React 18 + React Router DOM
- **Build Tool:** Vite
- **Styling:** Tailwind CSS + shadcn/ui (Radix UI primitives)
- **State / Data Fetching:** TanStack Query (React Query), Axios
- **Charts:** Recharts
- **Forms:** React Hook Form + Zod validation
- **Icons:** Lucide React, React Icons
- **Server:** Express (serves the built UI in production)

## Prerequisites

- Node.js (LTS recommended)
- npm (bundled with Node)
- Backend running at `http://localhost:8080` (see [Backend](https://github.com/techbro-2k05/workforce-manager))

## Getting Started

### 1. Clone the repository

```bash
cd Workflow-manager-frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

The app will be available at `http://localhost:5173` and proxies API requests to `http://localhost:8080` (configured in `package.json` `"proxy"`).

### 4. Build for production

```bash
npm run build
```

### 5. Start production server

```bash
npm start
```

## Application Screenshots (from assets directory)

The following screenshots are stored in the `assets/` directory and represent the application's UI:

| Screen | Preview |
|--------|---------|
| Admin Dashboard | ![Admin Dashboard](./assets/admin_dash.png) |
| Admin - Edit Dashboard | ![Admin Edit Dashboard](./assets/admin_dash_edit.png) |
| Manager Dashboard | ![Manager Dashboard](./assets/manager_dash.png) |
| Manager - Shift Allocation | ![Shift Allocation](./assets/shift_alloc_manager.png) |
| Worker Dashboard | ![Worker Dashboard](./assets/worker_dash.png) |
| Leave Request Dashboard | ![Leave Request Dashboard](./assets/leave_request_dash.png) |
| Add User by Admin | ![Add User](./assets/new_user%20add_by_admin.png) |

> Screenshots sourced from the `assets/` directory.

## Application Roles

The backend uses the following **little roles** (job designations with pay rates) for workforce scheduling:

| Role | Standard Rate | Overtime Rate |
|------|--------------|---------------|
| MANAGER | $50.00 | $75.00 |
| ELECTRICIAN | $22.00 | $33.00 |
| CARPENTER | $25.00 | $37.50 |
| PLUMBER | $24.00 | $36.00 |
| SECURITY_GUARD | $18.00 | $27.00 |
| CLEANER | $15.00 | $22.50 |
| RECEPTIONIST | $20.00 | $30.00 |
| SUPERVISOR | $28.00 | $42.00 |
| TECHNICIAN | $26.00 | $39.00 |

These roles are stored in the `Roles` table (defined in `V2__dummy_roles.sql`) and assigned to members via the `Feasible_Role` junction table. Each role has a standard hourly rate and an overtime rate, which the application uses for shift cost calculations and payroll.

Additionally, members are assigned one of three **member types** from `Member_types`:
- **ADMIN** — full system access
- **MANAGER** — can approve leaves and manage shifts
- **MEMBER** — regular employee with shift and leave capabilities

## Project Structure

```
client/src/
├── pages/          # Route pages (Dashboard, Auth, Profile, Leave, etc.)
├── components/     # Reusable UI components (dashboard, forms, ui/shadcn)
├── services/       # API service layers (axios clients)
├── hooks/          # Custom React hooks
├── lib/            # Utility libraries
├── App.tsx         # App shell with routing
└── main.tsx        # Entry point
```

## Backend

The frontend expects the backend API at `http://localhost:8080`.

The backend repository is linked here: [Workflow Manager Backend](https://github.com/techbro-2k05/workforce-manager)