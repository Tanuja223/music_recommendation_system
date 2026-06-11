# mini-project-main

This repository is a multi-app music streaming workspace. It contains the main backend, an admin dashboard, and the Naavix web and mobile clients.

## Project Structure

- `backend/` - Express + MongoDB API for songs, albums, playlists, recommendations, and audio proxying
- `admin/` - Vite + React admin dashboard
- `naavix-app/naavix-app-main/` - Naavix web app built with Vite, React, TypeScript, and Tailwind/shadcn-style components
- `naavix-app/naavix-mobile/` - Expo mobile app
- `ml-services/` - Python-based ML service work area

## Prerequisites

- Node.js 18+ and npm
- MongoDB connection string for the backend
- Optional: Expo Go or an Android/iOS simulator for the mobile app

## Quick Start

### 1. Start the backend

The backend reads its environment variables from `backend/.env`.

```powershell
Set-Location "c:\mini-project-main\backend"
npm install
npm start
```

Default backend URL:

- `http://localhost:3000`

### 2. Start the admin dashboard

```powershell
Set-Location "c:\mini-project-main\admin"
npm install
npm run dev -- --host 0.0.0.0
```

Default admin URL:

- `http://localhost:5173`

### 3. Start the Naavix web app

```powershell
Set-Location "c:\mini-project-main\naavix-app\naavix-app-main"
npm install
npm run dev
```

Default Naavix web URL:

- `http://localhost:8080`

### 4. Start the Naavix mobile app

```powershell
Set-Location "c:\mini-project-main\naavix-app\naavix-mobile"
npm install
npm start
```

You can then choose:

- `a` to open Android
- `i` to open iOS
- `w` to open in the browser

## Backend Notes

- The backend server is started from `backend/server.js`
- It uses Express, Mongoose, CORS, and file upload/static routes
- The backend currently expects a valid MongoDB URL in `backend/.env`

## Naavix Web Notes

- The web app uses a Vite alias of `@` for `src`
- If you see import errors like `@/lib/utils`, make sure `src/lib/utils.ts` exists
- The app builds with `npm run build`

## Common Troubleshooting

- If a port is already in use, stop the existing process or change the port in that app’s config
- If the backend cannot connect to MongoDB, verify the connection string in `backend/.env`
- If frontend imports fail, run `npm install` inside that app folder and re-run the dev server

## Useful Docs

- `SETUP_AND_TESTING.md`
- `QUICK_REFERENCE.md`
- `PROJECT_SUMMARY.md`
- `QUICK_SETUP_CHECKLIST.md`

## Suggested Workflow

1. Start the backend
2. Start the frontend you want to work on
3. Open the matching local URL in your browser
4. Use the docs above for feature-specific setup and testing