# 🏟️ FanFlow AI
### AI-Powered Smart Stadium Assistant & Tournament Operations Platform

> **Built for Hack2Skill PromptWars Challenge 4 – Smart Stadiums & Tournament Operations**

FanFlow AI is an intelligent smart stadium platform that enhances both **fan experience** and **stadium operations** using **Google Gemini AI**.

It combines a conversational **Fan Assistant** with an AI-powered **Operations Command Center** to improve navigation, accessibility, crowd management, sustainability, and incident response.

---

## ✨ Features

### 🤖 Fan Assistant
- AI-powered stadium assistant
- Voice input & speech output
- Real-time streaming responses
- Multi-language support
- Stadium navigation guidance
- Accessibility assistance
- Transportation & parking information
- Food & facilities recommendations

### 🎯 Operations Command
- AI crowd analysis
- Incident response assistant
- Sustainability insights
- Live operational dashboard
- Event monitoring
- Stadium health overview
- Demo mode for presentations

---

# 📸 Screenshots

## Home Dashboard

> Replace with screenshot

```
assets/screenshots/hero.png
```

---

## Fan Assistant

> Replace with screenshot

```
assets/screenshots/fan-assistant.png
```

---

## Operations Dashboard

> Replace with screenshot

```
assets/screenshots/ops-dashboard.png
```

---

## Crowd Analysis

> Replace with screenshot

```
assets/screenshots/crowd-analysis.png
```

---

## Incident Response

> Replace with screenshot

```
assets/screenshots/incident-response.png
```

---

## Guided Tour

> Replace with screenshot

```
assets/screenshots/guided-tour.png
```

---

## Responsive Mobile View

> Replace with screenshot

```
assets/screenshots/mobile.png
```

---

# 🧠 How Gemini AI is Used

FanFlow AI uses **Google Gemini** in multiple intelligent workflows.

### Fan Assistant
- Stadium guidance
- Navigation assistance
- Accessibility support
- Visitor queries
- Facility recommendations

### Operations AI
- Crowd situation analysis
- Incident recommendations
- Sustainability summaries
- Operational insights

The application also includes:

- Response streaming
- Prompt injection protection
- Retry mechanism
- Rate limit handling
- Client-side cooldown
- Graceful fallback handling

---

# 🏗️ Architecture

```
User
   │
   ▼
FanFlow AI
   │
   ├──────────────┐
   │              │
   ▼              ▼
Fan Assistant   Ops Command
   │              │
   └──────┬───────┘
          ▼
   Gemini Client
          │
          ▼
Google Gemini API
```

---

# 🛠️ Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Google Gemini API
- Web Speech API
- Responsive Design
- ARIA Accessibility

---

# 🚀 Getting Started

Clone the repository

```bash
git clone <repository-url>
```

Open `app.js`

Add your Gemini API Key

```javascript
const GEMINI_API_KEY = "YOUR_API_KEY";
```

Launch

```
index.html
```

or use

```
Live Server
```

---

# 🎮 Demo Mode

FanFlow AI includes a built-in Demo Mode for presentations.

Enable

```javascript
localStorage.setItem("fanflow-demo","true");
```

Disable

```javascript
localStorage.removeItem("fanflow-demo");
```

---

# ♿ Accessibility

- Keyboard navigation
- Screen reader support
- ARIA labels
- Focus management
- Guided onboarding
- Reduced motion support
- Voice interaction

---

# 🔒 Reliability

- Prompt injection protection
- AbortController request cancellation
- Client-side cooldown
- Automatic retry on rate limits
- Friendly error handling
- Runtime verification utilities

---

# 📂 Project Structure

```
FanFlow-AI/
│
├── index.html
├── styles.css
├── app.js
│
├── assets/
│   ├── icons/
│   ├── images/
│   └── screenshots/
│
└── README.md
```

---

# 🎯 PromptWars Evaluation Mapping

| Evaluation Criteria | FanFlow AI |
|--------------------|------------|
| Code Quality | Modular architecture, reusable controllers |
| Security | Prompt injection protection, retries, cooldowns |
| Efficiency | Streaming responses, optimized DOM updates |
| Testing | Runtime verification utilities |
| Accessibility | Voice, keyboard navigation, ARIA support |
| Problem Alignment | Smart stadium assistant + AI operations dashboard |

---

# 🚀 Future Improvements

- Live IoT sensor integration
- Real-time ticket validation
- Predictive crowd management
- Emergency evacuation assistance
- Public transport integration
- Weather-aware recommendations

---

# 👨‍💻 Team

**Chethan Regala**

Hack2Skill PromptWars 2026

---

# 🙏 Acknowledgements

- Hack2Skill
- PromptWars
- Google Gemini API
- Web Speech API

---

## ⭐ If you like this project, consider giving it a star!