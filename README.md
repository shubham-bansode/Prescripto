# Prescripto MERN - Local Setup

This repo contains three apps:
- `backend`: Node/Express API
- `frontend`: React (Vite) user app
- `admin`: React (Vite) admin app

## Prerequisites
- Node.js 18+
- MongoDB running locally (or Atlas URI)
- Accounts/keys for Cloudinary, Stripe, Razorpay if you want payments/uploads

## Backend setup
1. Copy `backend/.env.example` to `backend/.env` and fill values.
2. Install deps:
```powershell
Push-Location "backend"
npm install
Pop-Location
```
3. Run API:
```powershell
Push-Location "backend"; npm run start; Pop-Location
```
API will listen on `http://localhost:4000` by default.

## Frontend setup
```powershell
Push-Location "frontend"
npm install
npm run dev
Pop-Location
```
The dev server prints a local URL (usually `http://localhost:5173`).

## Admin setup
```powershell
Push-Location "admin"
npm install
npm run dev
Pop-Location
```

## Notes
- If MongoDB password contains `@`, follow the note in `backend/config/mongodb.js`.
- For Stripe/Razorpay in local, set `CURRENCY=INR` and provide valid keys.
- For Cloudinary image uploads, provide cloud name, key, and secret.# Prescripto-MERN
