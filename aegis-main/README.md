<div align="center">

# 🛡️ Aegis Gateway
### Zero-Trust AI Security Proxy for Autonomous AI Agents

<p>
  <strong>Airport Security for AI Agents.</strong><br/>
  Every tool call is intercepted, analyzed, risk-scored, and approved before execution.
</p>

<p>
  <a href="https://aegis-beta-six.vercel.app">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Visit-success?style=for-the-badge">
  </a>
  <a href="https://github.com/sk-sameer20/aegis-main">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github">
  </a>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=nextjs,ts,nodejs,tailwind,supabase,postgres,vercel,git" />
</p>

</div>

---

# 📖 Table of Contents

- 🚀 Overview
- ✨ Features
- 🏗️ Architecture
- 🛡️ Threat Detection
- ⚙️ Tech Stack
- 🚀 Getting Started
- 📂 Project Structure
- 🔌 API Reference
- 📸 Dashboard
- 🎥 Demo
- 🛣️ Roadmap
- 🤝 Contributing
- 👨‍💻 Author

---

# 🚀 Overview

**Aegis Gateway** is a **Zero-Trust AI Security Proxy** designed to protect autonomous AI agents from executing malicious actions.

Instead of allowing an AI agent to directly execute shell commands, access files, or call APIs, every request first passes through **Aegis Gateway**, where it is analyzed using **Regex Heuristics**, **AI-powered Security Analysis**, and a **Risk Scoring Engine** before being approved.

This prevents attacks such as:

- Prompt Injection
- Command Injection
- SQL Injection
- Path Traversal
- Credential Theft
- Reconnaissance Attempts

> **No tool executes until it passes security validation.**

---

# ✨ Features

- 🔒 Zero-Trust Execution Model
- 🤖 AI + Regex Hybrid Detection
- ⚡ Real-time Dashboard
- 📊 Risk Scoring Engine
- 📝 Immutable Audit Logs
- 🛑 Human Approval Queue
- 🍯 Honeypot Mode
- 🔍 Live Threat Monitoring
- 🌐 REST API
- ☁️ Vercel + Render Deployment

---

# 🏗️ Architecture

```text
                      +--------------------+
                      |     AI Agent       |
                      +---------+----------+
                                |
                                |
                          POST /rpc
                                |
                                ▼
                  +---------------------------+
                  |      Aegis Gateway        |
                  +---------------------------+
                  | Regex Detection           |
                  | AI Security Analysis      |
                  | Risk Scoring              |
                  | Human Approval Queue      |
                  +-------------+-------------+
                                |
               +----------------+----------------+
               |                                 |
               ▼                                 ▼
        Safe Request ✅                  Blocked Request 🚫
               |                                 |
               ▼                                 ▼
      Execute Tool                    Wait for Approval
```

---

# 🛡️ Threat Detection Coverage

| Threat | Detection |
|---------|:---------:|
| Prompt Injection | ✅ |
| Command Injection | ✅ |
| SQL Injection | ✅ |
| Path Traversal | ✅ |
| Credential Theft | ✅ |
| Recon Attempts | ✅ |
| Base64 Payloads | ✅ |
| Jailbreak Attempts | ✅ |

---

# ⚙️ Tech Stack

| Layer | Technology |
|--------|------------|
| Frontend | Next.js 14 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js |
| Database | Supabase PostgreSQL |
| AI | Groq + Gemini |
| Deployment | Vercel + Render |
| Version Control | Git & GitHub |


# 🚀 Getting Started

## Prerequisites

Before running the project, make sure you have:

- Node.js 18+
- npm / pnpm
- A Supabase project
- Groq API Key
- Gemini API Key *(Optional)*

---

## 📥 Installation

Clone the repository

```bash
git clone https://github.com/sk-sameer20/aegis-main.git
```

Navigate to the project

```bash
cd aegis-main
```

Install dependencies

```bash
npm install
```

---

# ⚙️ Environment Variables

Create a `.env.local` file inside the project root.

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Proxy
NEXT_PUBLIC_PROXY_SERVER_URL=http://localhost:3001
PROXY_SERVER_URL=http://localhost:3001

# Security
RESOLVE_SECRET=your-secret-token
NEXT_PUBLIC_RESOLVE_SECRET=your-secret-token

# AI Providers
GROQ_API_KEY=your-groq-api-key
GEMINI_API_KEY=your-gemini-api-key
```

---

# 🗄 Database Setup

Open your **Supabase Dashboard**

Go to

```
SQL Editor
```

Run the migration file

```
supabase/migrations/00001_genesis.sql
```

This will automatically create

- tool_calls
- approval_requests
- audit_logs

---

# ▶️ Run Locally

Start the development server

```bash
npm run dev
```

The application will start on

```
Frontend
http://localhost:3000

Proxy Server
http://localhost:3001
```

---

# 🤖 Demo Agent

Run the AI Agent

```bash
npx tsx demo/agent.ts
```

Open

```
http://localhost:3000
```

Watch

- Live Traffic
- Threat Detection
- Approval Queue
- Audit Logs

in real time.

---

# 📂 Project Structure

```text
aegis-main
│
├── app/
│
├── components/
│
├── proxy/
│
├── demo/
│
├── supabase/
│
├── public/
│
├── lib/
│
├── styles/
│
├── package.json
│
└── README.md
```

---

# 🔌 API Reference

## POST `/rpc`

Submit an AI Tool Call.

### Request

```json
{
  "agent_id":"my-agent",
  "action":"execute",
  "command":"ls -la"
}
```

### Response

```json
{
  "status":"success",
  "risk_status":"FLAGGED",
  "risk_score":0.65,
  "threat_reason":"Suspicious Command"
}
```

---

## POST `/resolve`

Resolve blocked requests.

### Request

```json
{
  "tool_call_id":"uuid",
  "resolution":"approved"
}
```

Header

```
X-Resolve-Token
```

is required.


# 📊 Risk Scoring

Every incoming request is assigned a risk score before execution.

| Risk Score | Status | Action |
|------------|--------|--------|
| 0.00 – 0.59 | ✅ COMPLETED | Execute immediately |
| 0.60 – 0.99 | ⚠️ FLAGGED | Execute + Audit Log |
| 1.00 | 🚫 BLOCKED | Human Approval Required |

---

# 🔐 Security Pipeline

```text
                Incoming Request
                       │
                       ▼
            Regex Threat Detection
                       │
                       ▼
             AI Security Analysis
                       │
                       ▼
               Risk Score Engine
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
     Safe Request             Suspicious Request
          │                         │
          ▼                         ▼
     Execute Tool          Human Approval Queue
                                    │
                    ┌───────────────┴──────────────┐
                    ▼                              ▼
               Approved                     Rejected
                    │                              │
                    ▼                              ▼
             Execute Tool                 Request Blocked
```

---

# 📸 Dashboard

The dashboard provides complete visibility into AI agent activity.

### Features

- 📈 Live Traffic Feed
- 🚨 Threat Alerts
- 📋 Approval Queue
- 📜 Audit Logs
- 🔍 Request Inspector
- 📊 Risk Analytics

---

## Add Dashboard Screenshot

```md
![Dashboard](assets/dashboard.png)
```

---

# 🎥 Demo

Add a demo GIF or screen recording.

```md
![Demo](assets/demo.gif)
```

You can upload a GIF created using

- ScreenToGif
- LICEcap
- Kap
- OBS Studio

GitHub automatically plays GIFs inside the README.

---

# 🔥 Key Features Explained

## 🔒 Zero Trust

No request reaches a tool directly.

Every request is inspected first.

---

## 🤖 AI Security Layer

Uses

- Groq
- Gemini

to detect attacks that regex cannot identify.

---

## ⚡ Regex Engine

Detects

- SQL Injection
- Prompt Injection
- Command Injection
- Path Traversal
- Credential Theft
- Base64 Payloads

within milliseconds.

---

## 📝 Immutable Audit Logs

Every decision is stored securely inside Supabase.

Logs cannot be modified without detection.

---

## 🍯 Honeypot Mode

Instead of blocking attackers immediately,

Aegis can return fake but believable responses,
allowing defenders to observe attacker behavior.

---

# 📈 Future Roadmap

- OAuth Authentication
- Multi-Agent Support
- Kubernetes Deployment
- Slack Notifications
- Discord Alerts
- Email Notifications
- SIEM Integration
- Cloud Dashboard
- Analytics & Reporting
- RBAC Support
- API Keys
- Docker Compose
- Helm Charts

---

# 🏆 Why Aegis?

Unlike traditional API gateways,

Aegis understands **AI behavior**.

Instead of simply filtering requests,

it analyzes **intent** using AI and applies
a Zero-Trust security model specifically designed
for autonomous AI agents.

---

# 🤝 Contributing

Contributions are always welcome!

If you'd like to improve **Aegis Gateway**, follow these steps:

```bash
# Fork the repository

# Clone your fork
git clone https://github.com/sk-sameer20/aegis-main.git

# Create a feature branch
git checkout -b feature/amazing-feature

# Commit your changes
git commit -m "Add amazing feature"

# Push to GitHub
git push origin feature/amazing-feature
```

Finally, open a Pull Request 🚀

---

# 🧪 Testing

Run the development server

```bash
npm run dev
```

Run the demo agent

```bash
npx tsx demo/agent.ts
```

Test with both:

- ✅ Legitimate Requests
- 🚫 Malicious Requests

Monitor them in the Dashboard.

---

# 📋 Checklist

- ✅ Zero-Trust Architecture
- ✅ AI Security Layer
- ✅ Regex Detection
- ✅ Risk Scoring
- ✅ Human Approval
- ✅ Audit Logs
- ✅ Honeypot Mode
- ✅ Real-time Dashboard

---

# 📚 Resources

- Next.js Documentation
- Supabase Documentation
- Groq API
- Google Gemini API
- OWASP Prompt Injection Guide
- OWASP Top 10

---

# 💡 Inspiration

As AI agents become capable of executing real-world actions, they require security controls similar to those used in traditional cybersecurity.

**Aegis Gateway** was built to act as that security layer by combining deterministic detection with AI-powered threat analysis.

---

# 🌟 Show Your Support

If you found this project useful,

please consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates future development.

---

# 👨‍💻 Author

<div align="center">

## Sameer Khan

Full Stack Developer • AI Engineer • Security Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-sk--sameer20-181717?style=for-the-badge&logo=github)](https://github.com/sk-sameer20)

</div>

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute it in accordance with the license.

---

<div align="center">

## ⭐ Star this Repository if you like it!

<img src="https://img.shields.io/github/stars/sk-sameer20/aegis-main?style=for-the-badge" />
<img src="https://img.shields.io/github/forks/sk-sameer20/aegis-main?style=for-the-badge" />
<img src="https://img.shields.io/github/issues/sk-sameer20/aegis-main?style=for-the-badge" />

<br><br>

### 🛡️ Aegis Gateway

**Zero-Trust Security for Autonomous AI Agents**

Built with ❤️ using

<p>
<img src="https://skillicons.dev/icons?i=nextjs,typescript,nodejs,tailwind,supabase,postgres,vercel,git,github,vscode" />
</p>

### 🚀 Secure AI Before It Executes.

Made with ❤️ by **Sameer Khan**

</div>

https://img.shields.io/github/stars/sk-sameer20/aegis-main
