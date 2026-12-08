# EventHub

**A full-stack college event management project built with React, Express, and PostgreSQL.**

[Portfolio case study](https://rhythm-sethiya-portfolio.vercel.app/#project-eventsync) · [Developer profile](https://github.com/coderRhythm)

![Original EventHub application screenshot](https://github.com/user-attachments/assets/4b34f689-c21d-4917-b660-b08065f705b3)

## Features

- Separate React routes for students, faculty, event managers, and administrators.
- Event creation, browsing, registration, faculty assignment, and status updates.
- Login, Google OAuth, OTP-related flows, and role-based frontend routing.
- AI chatbot exploration through Google Generative AI integration.

This is a development portfolio project. Original application screenshots are preserved below.

## Stack

| Layer | Implementation |
| --- | --- |
| Frontend | React 18, Vite, React Router, Tailwind CSS, Axios |
| Backend | Node.js, Express, Passport, Socket.IO, Nodemailer |
| Persistence | PostgreSQL with Sequelize models and migrations |
| AI exploration | Google Generative AI SDK |

## Repository structure

- **frontend/src/components/** — Role-based pages, forms, dashboards, and chatbot.
- **frontend/src/App.jsx** — Frontend routes.
- **backend1/server.js** — Express routes and server startup.
- **backend1/models/** — Sequelize data models.
- **backend1/migrations/** — Schema migration history.
- **backend1/config/** — Local Sequelize connection configuration.

## Local development

Use a maintained Node.js LTS release, npm, and a dedicated local PostgreSQL database.

1. Clone this repository and enter its root directory.
2. Install dependencies with <code>npm ci --prefix backend1</code> and <code>npm ci --prefix frontend</code>.
3. Configure the local database used by <code>backend1/models/index.js</code> and the Sequelize configuration. Backend startup calls <code>sequelize.sync()</code>, so use only your intended local database.
4. Configure development credentials through dotenv. Integrations reference **GMAIL_MAIL**, **GMAIL_PASS**, **GOOGLE_CLIENTID**, **GOOGLE_CLIENTSECRET**, **GMAIL_ADMIN**, **GMAIL_ADMINPASS**, and **CONFIG** (the Google Generative AI key). Keep credentials out of version control.
5. From **backend1/**, start the API with <code>node server.js</code>.
6. In another terminal, enter **frontend/** and run <code>npm run dev</code>.

The default backend port is **5000**. Align frontend API URLs, CORS origins, OAuth callbacks, and port configuration; the source contains localhost integration URLs.

## Build and development notes

From **frontend/**, run <code>npm run build</code> or <code>npm run lint</code>.

The repository has component import casing differences, including **Signup** versus the tracked **signup.jsx**. Align import casing before building on a case-sensitive filesystem. The backend currently has no npm start or automated test script.

## Original screenshots

<details>
<summary>Chatbot and administration views</summary>

![Original chatbot screenshot](https://github.com/user-attachments/assets/4148cfd0-8f82-44bd-b36d-3c94b151d7ff)

![Original dashboard screenshot](https://github.com/user-attachments/assets/f8cd5365-9f21-4f5d-83c4-a4545df39b44)

</details>

## Author

[Rhythm Sethiya](https://github.com/coderRhythm) · [LinkedIn](https://www.linkedin.com/in/rhythm-sethiya-b2b559237/) · [Portfolio](https://rhythm-sethiya-portfolio.vercel.app/)
