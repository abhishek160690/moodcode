MoodBoarder — Fullstack Auth + Email Demo
========================================
This package contains a minimal full-stack moodboard web app prototype with email verification and password reset flows.

Features:
- signup/login with bcrypt + JWT
- email verification via token link (email requires SMTP_URL env var)
- password reset (request link, reset with token)
- protected uploads & boards

Environment variables to set for full features:
- JWT_SECRET (strong secret)
- SMTP_URL (SMTP connection string, e.g. smtp://user:pass@smtp.mailtrap.io:587)
- EMAIL_FROM (optional sender address)
- APP_BASE_URL (public URL of frontend, used in sent links)

Quick start (no docker)
-----------------------
1. Backend:
   cd backend
   npm install
   export JWT_SECRET='your_strong_secret'
   export SMTP_URL='smtp://user:pass@smtp.server:587'  # optional but required to send real emails
   export APP_BASE_URL='http://your-public-url'
   npm start
   Backend runs on http://localhost:4000

2. Frontend (simple dev server):
   cd frontend
   npm install
   npm start
   Frontend runs on http://localhost:3000 (expects backend at http://localhost:4000/api)

Deploying to Render or Railway
-----------------------------
- Push repo to GitHub and connect to Render/Railway.
- Set env vars (JWT_SECRET, SMTP_URL, APP_BASE_URL, EMAIL_FROM) in the hosting dashboard.
- Use Dockerfile or the node build.

Notes
-----
- For production consider S3 for uploads, email deliverability settings, rate-limiting, input validation, and HTTPS.
