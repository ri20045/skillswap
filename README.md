# Skill Swap - Peer Skill Exchange Platform

A full-stack web app where learners swap skills with each other instead of paying for courses. Users register, list the skills they have and the skills they want, get matched with partners, chat, share files, and meet over a video call.

---

## Problem

Learners often have no simple way to find someone to exchange skills with, so they end up paying for courses. Skill Swap matches people whose skills complement each other so both can learn for free.

## Features

**For users**
- Register, log in, and reset a forgotten password through an emailed, expiring link
- Add "skills I have" and "skills I want" to a profile
- Smart matching: see users who have a skill you want, and spot mutual ("perfect") matches where both sides can teach each other
- Send a learning request; one continuous chat thread per pair of users
- Request flow with statuses: pending, accepted, rejected, cancelled, completed
- Attach files to messages (PDF, images, documents, up to 10 MB, type-checked)
- Save a Google Meet link to a session, and in-app video calling with a lightweight WebRTC signaling API
- Rate a partner after a session with a score, feedback, and a badge

**For admins**
- Dashboard stats: total users, pending requests, active users, blocked users
- Deactivate / activate users and reset their passwords
- View all sessions, force-cancel a session, delete attachments
- Grant or revoke badges, delete ratings
- Create timed announcements shown to all users in a banner

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js (REST APIs) |
| Database | MongoDB with Mongoose |
| Passwords | bcryptjs hashing |
| File uploads | Multer |
| Email | Nodemailer (Brevo SMTP) with SendGrid fallback |
| Video calls | WebRTC (HTTP-based signaling in Express) and Google Meet links |
| Deployment | [FILL IN: platform] |

## Architecture

```
React frontend  <--REST/JSON-->  Express API  <-->  MongoDB
                                     |
                                     +--> /uploads (file storage)
                                     +--> email provider (Brevo / SendGrid)
                                     +--> in-memory WebRTC signaling store
```

## Data models

- **User:** name, email (unique), hashed password, skillsIHave[], skillsIWant[], reset token and expiry, blocked flag
- **Session:** sender and receiver, skill, status, messages[] (text, optional attachment, sender, timestamp), meetLink, ratings[] (score, feedback, badge)
- **Announcement:** message, start and end time, active flag

## API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /api/register`, `POST /api/login`, `POST /api/password/forgot`, `POST /api/password/reset`, `PATCH /api/users/:email` |
| Skills | `GET/POST /api/skills/:email` |
| Matching | `GET /api/match/:email` |
| Sessions / chat | `GET /api/sessions/:email`, `POST /api/sessions`, `PATCH /api/sessions/:id`, `DELETE /api/sessions/:id`, `POST /api/sessions/:id/meet/create` |
| Uploads | `POST /api/uploads`, files served from `/uploads` |
| Ratings | `GET /api/ratings` |
| Video signaling | `GET /api/call/:id/messages`, `POST /api/call/:id/:kind` (offer, answer, candidate, end) |
| Announcements | `GET /api/announcements/active` |
| Admin | `/api/admin/users`, `/stats`, `/sessions`, `/announcements`, user activate/deactivate/reset-password, session cancel, attachment delete, badge grant/revoke, rating delete |

## How matching works

Skills are lowercased and trimmed. For the current user, every other user is checked:
- **Potential teacher:** they have at least one skill the current user wants.
- **Perfect match:** they also want at least one skill the current user has.

## Getting started

### Prerequisites

- Node.js and npm
- MongoDB (local or MongoDB Atlas)

### Install

```bash
git clone https://github.com/ri20045/skillswap.git
cd skillswap

# backend   [VERIFY folder names]
cd server
npm install

# frontend
cd ../client
npm install
```

### Environment variables (server `.env`)

```
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/skillswap
FRONTEND_URL=http://localhost:3000
FROM_EMAIL=no-reply@yourdomain.com

# Email is only sent when this is "true"; otherwise links are logged to the console
EMAIL_ENABLED=false
BREVO_SMTP_USER=
BREVO_SMTP_PASS=
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
SENDGRID_API_KEY=
```

Never commit real secrets.

### Run

```bash
# terminal 1
cd server && node server.js     # [VERIFY: or npm start]

# terminal 2
cd client && npm start
```

## Known limitations and future improvements

- Replace the client-held user object with token-based auth (JWT) and add middleware so every route, especially admin routes, checks who is calling
- Enforce the blocked-user flag at login, and never return password hashes or reset tokens in API responses
- Store uploads in cloud storage instead of local disk, and persist/clean up WebRTC signaling data (currently in memory)
- Split `server.js` into routes, models, and controllers
- Add input validation, rate limiting, and automated tests
- Real-time chat with WebSockets instead of polling

## Author

Riya Rawat - [GitHub](https://github.com/ri20045)
