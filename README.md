# 🌸 She Can Foundation — Full Stack Web App

A full-stack contact form web application built for **She Can Foundation**, an organization empowering women in technology. Built with Node.js, Express, and SQLite — all files in a single flat folder.

---

## 📸 Pages

| Page | Route | Description |
|------|-------|-------------|
| Contact Form | `/` | Public form for visitors |
| Success Page | `/success` | Shown after form submit |
| Admin Panel | `/admin` | Dashboard to manage submissions |

---

## 📁 File Structure

```
shecan-flat/
├── server.js         → Express server (entry point)
├── database.js       → SQLite database setup & seeding
├── submissions.js    → Public form API route
├── adminroute.js     → Admin CRUD + auth API route
├── index.html        → Contact form page
├── admin.html        → Admin dashboard page
├── success.html      → Success page with confetti
├── style.css         → All shared styles
├── form.js           → Form validation & submission JS
├── adminpanel.js     → Admin dashboard JS
├── package.json      → Project dependencies
└── README.md         → This file
```

---

## 🚀 Getting Started

### 1. Install Node.js
Download from [nodejs.org](https://nodejs.org) — choose the **LTS** version.

### 2. Unzip the project
```bash
unzip shecan-flat.zip
cd shecan-flat
```

### 3. Install dependencies
```bash
npm install
```

### 4. Start the server
```bash
npm start
```

You will see:
```
🌸  She Can Foundation  →  http://localhost:3000
📋  Admin panel        →  http://localhost:3000/admin
🔑  Login: admin / admin123
```

### 5. Open in browser
- Contact Form → http://localhost:3000
- Admin Panel  → http://localhost:3000/admin

---

## 🔐 Admin Login

| Field    | Value      |
|----------|------------|
| Username | `admin`    |
| Password | `admin123` |

---

## 🔌 API Endpoints

### Public API
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/submissions` | Submit the contact form |
| `GET`  | `/api/submissions/count` | Get total submission count |

### Admin API *(requires `x-auth-token` header)*
| Method   | Endpoint | Description |
|----------|----------|-------------|
| `POST`   | `/api/admin/login` | Login and get token |
| `POST`   | `/api/admin/logout` | Logout |
| `GET`    | `/api/admin/stats` | Dashboard statistics |
| `GET`    | `/api/admin/submissions` | List all submissions (paginated) |
| `GET`    | `/api/admin/submissions/:id` | Get single submission |
| `PATCH`  | `/api/admin/submissions/:id` | Update status |
| `DELETE` | `/api/admin/submissions/:id` | Delete submission |

---

## ✨ Features

### 📬 Contact Form
- Name, Email, and Message fields
- Real-time client-side validation
- Character counter (max 2000)
- Inline error messages
- Submits to REST API

### 🎉 Success Page
- Animated confetti on success
- Personalized thank-you message
- Back to form button

### 🔐 Admin Panel
- Secure login with session token
- Dashboard stats (Total, New, Read, Replied)
- 7-day submissions trend bar chart
- Filter by status (New / Read / Replied)
- Paginated submissions table
- Detail modal with full message view
- Update status (new → read → replied)
- One-click reply via email client
- Delete submissions
- Auto-marks submission as "read" on open

### ⚙️ Backend
- REST API with Express.js
- Server-side input validation
- SQLite database (file-based, zero config)
- IP address logging
- CORS enabled
- Session-based admin authentication

---

## 🛠 Tech Stack

| Layer      | Technology              |
|------------|-------------------------|
| Runtime    | Node.js                 |
| Framework  | Express.js              |
| Database   | SQLite via sql.js       |
| Frontend   | HTML5, CSS3, JavaScript |
| Icons      | Tabler Icons (CDN)      |
| Fonts      | Google Fonts (DM Sans)  |

---

## 🔧 Development Mode

Auto-restart server on file changes:
```bash
npm run dev
```

---

## 🌐 Change Port

Default port is `3000`. To use a different port:
```bash
# Mac / Linux
PORT=4000 npm start

# Windows
set PORT=4000 && npm start
```

Then open → http://localhost:4000

---

## 🚢 Production Checklist

Before deploying to a live server, upgrade these:

- [ ] Replace demo password hashing with **bcrypt**
- [ ] Use **JWT** or **express-session + Redis** for auth
- [ ] Add **helmet** for HTTP security headers
- [ ] Add **express-rate-limit** to prevent spam submissions
- [ ] Add email notifications via **Nodemailer** or **SendGrid**
- [ ] Switch to **PostgreSQL** or **MySQL** for scale
- [ ] Add **HTTPS** via Let's Encrypt
- [ ] Deploy on **Railway**, **Render**, or **VPS with pm2**

---

## 📦 Deploy to Railway (Free Hosting)

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

---

## 🐛 Common Issues

**Port already in use?**
```bash
PORT=4000 npm start
```

**`npm install` fails?**
Make sure Node.js v16 or above is installed:
```bash
node -v
```

**Admin login not working?**
Default credentials are `admin` / `admin123` — make sure you type them exactly.

**Database not saving?**
Check that the folder has write permissions. The database file `shecan.db` is auto-created on first run.

---

## 👩‍💻 Built For

**She Can Foundation** — Empowering women in tech through mentorship, internships, and community.

> *"We know many students are still exploring development and may not have advanced technical knowledge yet. Our intention is to provide students a fair chance to participate and showcase their interest in tech."*

---

## 📄 License

MIT License — free to use, modify, and distribute.
