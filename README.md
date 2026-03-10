<div align="center">

# 🏛️ AI-Powered Civic Grievance Redressal System

### *Smart Governance Through Artificial Intelligence*

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ecf8e?style=for-the-badge&logo=supabase)](https://supabase.com/)
[![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react)](https://react.dev/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

An intelligent, full-stack grievance management platform that leverages AI to automate complaint triage, prioritization, and resolution tracking — built for Indian civic governance.

[🚀 Live Demo](#demo-credentials) · [📖 Features](#-features) · [🛠️ Installation](#-getting-started) · [📸 Screenshots](#-screenshots)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [Demo Credentials](#demo-credentials)
- [Project Structure](#-project-structure)
- [API Routes](#-api-routes)
- [Multilingual Support](#-multilingual-support)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

India's public grievance systems are often slow, opaque, and inaccessible to rural citizens. This project reimagines civic complaint handling with a modern, AI-driven approach:

- **Citizens** file complaints via text, voice, or GPS-tagged photos — the AI auto-categorizes and prioritizes them.
- **Authority Officers** manage and resolve complaints through a dedicated admin dashboard.
- **Chief Administrators** oversee the entire system with analytics, category breakdowns, and officer monitoring.

The system is designed to be inclusive — supporting **4 Indian languages**, **voice-to-text input**, and **AI photo analysis** so that even non-tech-savvy citizens can file grievances effortlessly.

---

## ✨ Features

### 🤖 AI-Powered Capabilities
| Feature | Description |
|---------|-------------|
| **AI Auto-Triage** | Automatically categorizes complaints into departments (Infrastructure, Environment, Safety, Public Health) and assigns priority levels (Critical/High/Medium/Low) |
| **AI Photo Analysis** | Upload a photo and AI detects the issue (pothole, water leak, garbage, etc.) and auto-fills the complaint form |
| **AI Legal Advocate** | When a complaint is rejected, the system cites real Indian Acts & Sections (Environment Protection Act, Motor Vehicles Act, etc.) to build a legal appeal |
| **AI Chatbot Assistant** | Floating chatbot that answers questions about filing complaints, tracking status, and platform usage |

### 📱 Citizen-Facing Features
| Feature | Description |
|---------|-------------|
| **Voice-to-Text Filing** | Speak your complaint using Web Speech API — no typing required |
| **GPS Camera with Location Stamp** | Capture photos with embedded GPS coordinates and timestamp as evidence |
| **Real-Time Complaint Tracking** | Track complaint status with a visual timeline and progress indicators |
| **Push Notifications** | Browser notifications for complaint status updates via Service Worker |
| **Live Complaint Map** | Interactive Leaflet.js map showing all active complaints across the city |
| **Drag & Drop Media Upload** | Attach up to 5 photos/videos (JPG, PNG, GIF, MP4, MOV) |

### 🏢 Admin & Chief Dashboards
| Feature | Description |
|---------|-------------|
| **Admin Command Center** | View, manage, and resolve AI-triaged complaints with status updates |
| **Chief Analytics Dashboard** | System-wide stats, category breakdowns (pie charts via Recharts), and officer monitoring |
| **Rejection → Legal Escalation** | Rejected complaints trigger the AI Legal Advocate for automatic appeal generation |
| **PDF Report Export** | Chief can export system-wide grievance reports |

### 🌐 Multilingual & Accessibility
| Feature | Description |
|---------|-------------|
| **4-Language Support** | Full UI translations in English 🇬🇧, Hindi 🇮🇳, Tamil, and Telugu |
| **Dark/Light Theme** | System-aware theme toggle with smooth transitions |
| **Role-Based Access Control** | Separate views and permissions for Citizens, Officers, and Chief Admin |
| **Responsive Design** | Mobile-first, works on all screen sizes |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router) |
| **Language** | [TypeScript 5](https://www.typescriptlang.org/) |
| **UI** | [React 19](https://react.dev/) |
| **Backend/DB** | [Supabase](https://supabase.com/) (PostgreSQL + Real-time) |
| **Maps** | [Leaflet.js](https://leafletjs.com/) + OpenStreetMap |
| **Charts** | [Recharts](https://recharts.org/) |
| **Email** | [Resend](https://resend.com/) |
| **Voice** | Web Speech API (SpeechRecognition) |
| **Notifications** | Service Worker + Push API |
| **Auth** | Role-based (Citizen / Authority / Chief) with mock credentials for demo |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 16)                  │
├──────────────┬──────────────┬──────────────┬─────────────┤
│   Citizen    │    Admin     │    Chief     │   Shared    │
│   Portal     │  Dashboard   │  Dashboard   │ Components  │
│              │              │              │             │
│ • File Form  │ • Complaint  │ • Analytics  │ • Navbar    │
│ • GPS Camera │   Table      │ • Pie Charts │ • Chatbot   │
│ • Voice Input│ • Status Mgmt│ • Officer    │ • Auth Guard│
│ • AI Photo   │ • Resolve    │   Monitoring │ • Map       │
│ • Tracking   │   Actions    │ • PDF Export │ • i18n      │
└──────┬───────┴──────┬───────┴──────┬───────┴──────┬──────┘
       │              │              │              │
       ▼              ▼              ▼              ▼
┌──────────────────────────────────────────────────────────┐
│                   API Routes (Next.js)                    │
│          /api/complaint    /api/notify                    │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│                  SUPABASE (PostgreSQL)                    │
│            Complaints • Users • Notifications            │
└──────────────────────────────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ and **npm** (or yarn/pnpm)
- A **Supabase** project (free tier works) — *optional for demo mode*

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ai-grievance-system.git
cd ai-grievance-system

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your Supabase credentials (optional — app runs in demo mode without them)

# 4. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Environment Variables

Create a `.env.local` file in the root directory:

```env
# Supabase (optional — app runs in demo/mock mode without these)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Resend Email API (optional — for email notifications)
RESEND_API_KEY=your_resend_api_key
```

> **Note:** The app gracefully falls back to demo/mock mode if Supabase credentials are not configured. All features still work with simulated data.

---

## Demo Credentials

The app includes mock authentication for demonstration:

| Role | Email | Password | Access |
|------|-------|----------|--------|
| 🧑 **Citizen** | `user@demo.com` | `user123` | File & track complaints |
| 👮 **Authority Officer** | `authority@demo.com` | `auth123` | Manage & resolve complaints |
| 👑 **Chief Admin** | `chief@demo.com` | `chief123` | System-wide analytics & oversight |

---

## 📁 Project Structure

```
ai-grievance-system/
├── public/
│   └── sw.js                    # Service Worker for push notifications
├── src/
│   ├── app/
│   │   ├── page.tsx             # 🏠 Home — Complaint filing form
│   │   ├── layout.tsx           # Root layout with providers
│   │   ├── globals.css          # Global styles & design tokens
│   │   ├── admin/
│   │   │   └── page.tsx         # 👮 Admin dashboard
│   │   ├── chief/
│   │   │   └── page.tsx         # 👑 Chief analytics dashboard
│   │   ├── track/
│   │   │   └── page.tsx         # 🔍 Complaint tracking page
│   │   ├── login/
│   │   │   └── page.tsx         # 🔐 Role-based login page
│   │   └── api/
│   │       ├── complaint/
│   │       │   └── route.ts     # POST — Submit complaint (AI triage)
│   │       └── notify/
│   │           └── route.ts     # POST — Send email notification
│   ├── components/
│   │   ├── AIAdvocateCard.tsx   # ⚖️ AI Legal Advocate (Indian laws)
│   │   ├── BeforeAfterSlider.tsx # 📊 Visual comparison slider
│   │   ├── ChatbotAssistant.tsx # 🤖 Floating AI chatbot
│   │   ├── ComplaintMap.tsx     # 🗺️ Leaflet.js complaint map
│   │   ├── Navbar.tsx          # 🧭 Navigation with language/theme toggles
│   │   ├── ProtectedRoute.tsx  # 🔒 Role-based route guard
│   │   └── PushNotifications.tsx # 🔔 Push notification component
│   ├── context/
│   │   ├── AuthContext.tsx     # 🔐 Authentication state & mock credentials
│   │   ├── LanguageContext.tsx  # 🌐 4-language i18n system
│   │   └── ThemeContext.tsx    # 🎨 Dark/Light theme management
│   └── lib/
│       └── supabase.ts         # 🗄️ Supabase client (with fallback stub)
├── .env.local                   # Environment variables (gitignored)
├── .gitignore
├── next.config.ts
├── package.json
└── tsconfig.json
```

---

## 🔌 API Routes

### `POST /api/complaint`
Submit a new grievance. The API performs AI-based triage to automatically assign:
- **Category**: Infrastructure, Environment, Safety, Public Health
- **Priority**: Critical, High, Medium, Low
- Returns a unique `GRV-XXXXX` tracking ID

### `POST /api/notify`
Send email notifications via Resend when complaint status changes.

---

## 🌐 Multilingual Support

The entire UI is translated into 4 languages with a real-time language switcher:

| Language | Code | Coverage |
|----------|------|----------|
| 🇬🇧 English | `en` | Full |
| 🇮🇳 Hindi | `hi` | Full |
| 🇮🇳 Tamil | `ta` | Full |
| 🇮🇳 Telugu | `te` | Full |

Translations cover all UI elements including navigation, forms, buttons, dashboard labels, status badges, and chatbot responses.

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Ideas for Contribution
- [ ] Add more Indian languages (Kannada, Malayalam, Bengali, etc.)
- [ ] Integrate real AI/ML models for photo analysis (TensorFlow.js, Google Vision API)
- [ ] Add SMS notifications via Twilio
- [ ] Implement real-time WebSocket updates for complaint status
- [ ] Add data export in CSV/Excel format
- [ ] Integrate with government APIs (CPGRAMS, state portals)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ for better governance in India**

⭐ Star this repo if you found it useful!

</div>
