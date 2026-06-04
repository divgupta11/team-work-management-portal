# Team Work Management Portal

A full-stack web application for managing team workspaces and tracking activities through `Pending`, `Active`, and `Completed` states.

## Features

- JWT-based register and login flow
- Protected dashboard for authenticated users
- Create, view, update, and delete workspaces
- Add, edit, delete, and update activity statuses inside each workspace
- Validation for auth, workspace titles, and activity status values
- Loading and error states on the frontend
- Environment-based configuration with no hardcoded secrets

## Tech Stack

- Backend: Node.js, Express.js, MongoDB, Mongoose, JWT
- Frontend: React.js, Vite, React Router
- Styling: Plain CSS with reusable UI patterns

## Folder Structure

```text
team-work-management-portal/
  backend/
    src/
      config/        MongoDB connection
      controllers/   Request handlers
      middleware/    Auth and error middleware
      models/        Mongoose schemas
      routes/        API routes
      utils/         Token helpers
      server.js      Express app entry
  frontend/
    src/
      api/           API client
      components/    Shared React components
      context/       Auth state
      pages/         Login, register, dashboard, workspace screens
      App.jsx        Router setup
```

## Setup

1. Install dependencies:

```bash
npm install
```

2. Confirm MongoDB is running locally. The backend is configured to use:

```env
mongodb://localhost:27017/team_work_management_portal
```

3. Run the app:

```bash
npm run dev
```

The frontend runs on `http://localhost:5173` and the backend runs on `http://localhost:4000`.

## Backend Environment

The backend configuration is stored in `backend/.env`.

## Frontend Environment

The frontend API URL is stored in `frontend/.env`.

## API Summary

### Auth

- `POST /api/auth/register` - create a user account
- `POST /api/auth/login` - authenticate and receive a JWT
- `GET /api/auth/me` - fetch current authenticated user

### Workspaces

- `GET /api/workspaces` - list current user's workspaces
- `POST /api/workspaces` - create a workspace
- `GET /api/workspaces/:workspaceId` - get one workspace
- `PUT /api/workspaces/:workspaceId` - update workspace title
- `DELETE /api/workspaces/:workspaceId` - delete workspace

### Activities

- `POST /api/workspaces/:workspaceId/activities` - add an activity
- `PUT /api/workspaces/:workspaceId/activities/:activityId` - update activity title, description, or status
- `DELETE /api/workspaces/:workspaceId/activities/:activityId` - delete activity

## Activity Status Values

- `Pending`
- `Active`
- `Completed`
