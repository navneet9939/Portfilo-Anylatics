# Navneet's Portfolio — Full Stack Developer

A professional, elegant, industry-ready portfolio built with React + Node.js featuring a Black & Green hacker aesthetic.

## Tech Stack

**Frontend:** React 18, Vite, Framer Motion, Tailwind CSS, React Icons, Typewriter Effect
**Backend:** Node.js, Express, Nodemailer, express-validator, express-rate-limit

## Project Structure

```
Navneet portfolio 2/
├── client/           # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Hero.jsx        ← Matrix rain + Typewriter
│   │   │   ├── About.jsx       ← Terminal-style bio card
│   │   │   ├── Skills.jsx      ← Filterable skills + progress bars
│   │   │   ├── Projects.jsx    ← Filterable project cards
│   │   │   ├── Contact.jsx     ← Contact form with validation
│   │   │   ├── Footer.jsx
│   │   │   ├── CustomCursor.jsx
│   │   │   └── Loader.jsx      ← Matrix rain loader
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   └── package.json
├── server/           # Node.js backend
│   ├── routes/
│   │   └── contact.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
└── package.json      # Root (concurrent dev)
```

## Getting Started

### 1. Install dependencies

```bash
# Install all at once
npm run install:all

# Or manually:
cd client && npm install
cd ../server && npm install
```

### 2. Configure environment

```bash
cp server/.env.example server/.env
# Edit server/.env with your SMTP credentials
```

### 3. Run development servers

```bash
# Both client + server concurrently
npm run dev

# Or separately:
npm run dev:client   # http://localhost:3000
npm run dev:server   # http://localhost:5000
```

### 4. Build for production

```bash
npm run build
```

## Contact Form Setup

To enable the contact form emails:
1. Use Gmail with [App Password](https://support.google.com/accounts/answer/185833)
2. Fill in `SMTP_USER`, `SMTP_PASS`, `OWNER_EMAIL` in `server/.env`

## Features

- Matrix rain animated background on Hero
- Custom green cursor with trail
- Animated page loader with matrix effect
- Glassmorphism card design
- Typewriter animation for roles
- Filterable skills with animated progress bars
- Filterable project showcase
- Contact form with validation + email sending
- Scroll-triggered animations (Framer Motion)
- Fully responsive (mobile-first)
- Custom scrollbar
