# 🔥 SenseAI — Emergency Communication Resilience Platform

**Live Application:** https://sense-ai-ignite64.vercel.app/

**Demo video, report, certificate and proof (Google Drive):** https://drive.google.com/drive/folders/19P_4HqjgCNu0a-Bgjnai162V6Xr9sGLr?usp=sharing

**Result:** Finalist – IGNITE64 Global AI Hackathon 2026 (Telecom AI track), presented live on 21 June 2026.

Built for **IGNITE64 Global AI Hackathon 2026** — Telecom AI Track
Solo Builder: Krisha Udayaprakash Poojari

---

## The Problem

On 3 June 2026, a fire at a hotel in Malviya Nagar, New Delhi, killed at least 21 people, many of them foreign nationals. Large emergencies typically congest mobile networks, Wi-Fi fails with power loss, and most emergency apps assume the network works. SenseAI is built to solve exactly that failure: ensuring critical safety information reaches people even when telecom infrastructure fails during a crisis.

## Core Features

- **AI-Powered Building Risk Map** — Real Mumbai buildings scored on fire risk, with live Gemini AI-generated risk briefs (rule-based fallback included for reliability)
- **Offline-First Evacuation Navigator** — Real floor plan (SIES GST, Mumbai), Dijkstra's algorithm routing, fully functional with zero internet connectivity
- **Multi-Agency Real-Time Dispatch** — Live coordination between fire brigade, hospitals, and embassies via Firebase real-time sync

## Tech Stack

React (Vite) · Tailwind CSS · Firebase Firestore · Google Gemini API · React-Leaflet · Service Worker (PWA) · Vercel

## Getting Started

```bash
npm install
npm run dev
```

Create a `.env` file based on `.env.example` with your own Firebase and Gemini API keys.

## AI Tools Disclosure

- **Google Gemini API** — core product feature, live AI-generated risk assessments
- **Claude (Anthropic)** — development and planning assistant during the build

## License

Built for educational and hackathon purposes.
