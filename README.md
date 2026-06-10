# bodafix
A Point of sale system for a client who has a garage and a bodaboda spareparts shop
# DigitalPOS Business Suite

A modern full-stack Point of Sale and business management platform built with React, Vite, Tailwind, Node.js, Express, Sequelize and MySQL.

## Project Structure

- `frontend/` - React application with Tailwind CSS, routing, and state management.
- `backend/` - Express API with JWT auth, Sequelize models, and MySQL integration.

## Setup

### Backend

```bash
cd backend
npm install
cp .env.example .env
# update .env with your MySQL credentials
npm run migrate
npm run dev
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

## Key Features

- JWT authentication with refresh tokens
- Role-based access control
- Product and inventory management
- POS sales recording
- Debtor/credit tracking
- Expense logging and categories
- Report-ready data models
- API documentation through Swagger

## Notes

- Admin is the only role that can create user accounts.
- Sample seed data is available via `npm run migrate` in the backend.
- Add more modules under `frontend/src/pages` and `backend/src/controllers` as the system grows.
