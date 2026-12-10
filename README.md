# MediConnect — Doctor Consultation & Appointment Web

A responsive React + Vite frontend prototype for the MediConnect healthcare platform.

## Included in this first frontend build
- Landing page with healthcare-focused visual identity
- Doctor directory with search and specialty filters
- Doctor profile details
- Appointment booking modal (date, time, complaint, optional document selection)
- Patient appointment dashboard
- Support chat UI with local demo replies
- Responsive layout for desktop and mobile

## Run locally
```bash
cd client
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Important
This is a frontend prototype. Login, appointment persistence, file uploads, notifications, doctor/admin roles, and real-time doctor chat are UI demonstrations and are not yet connected to a backend. The project document describes a React/Express/MongoDB architecture with JWT authentication and role-based access; those integrations should be added in the next phase. The listed doctors, ratings, availability, and appointment records are sample/demo data, not real medical-provider listings.
