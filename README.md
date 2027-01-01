# MERN Full-Stack Project

> React client with an Express authentication backend

A full-stack learning project demonstrating how a React application connects to a Node.js API, persists user data in MongoDB and handles registration, login and protected routes.

## Features

- React frontend built with Create React App.
- Express API with registration and login endpoints.
- MongoDB/Mongoose user data model.
- JWT-based protected route.

## Structure

| Component | Purpose |
|---|---|
| `frontend/` | React application |
| `backend/server.js` | API entry point |
| `backend/models/` | Database models |
| `backend/public/` | Backend-hosted assets |

## API overview

| Method | Path |
|---|---|
| GET | `/` |
| POST | `/register` |
| POST | `/login` |
| GET | `/protected` |

## Run locally

```bash
git clone https://github.com/Kiretychowdary/mern-fullstack-project.git
cd mern-fullstack-project
```

**Backend** (from repository root):
```bash
cd backend
npm install
npm start
```
The backend references `MONGODB_URI` and `JWT_SECRET`. Configure both privately before startup.

**Frontend** (from a separate terminal at the repository root):
```bash
cd frontend
npm install
npm start
```
Both development servers may default to port 3000; select a different frontend port and configure the API URL as needed.

## Status

Educational prototype. Authentication behavior and deployment configuration should be validated before production use.

