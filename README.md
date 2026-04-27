# 🤖 HR Interview Scheduling AI Agent

![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=for-the-badge)
![Platform](https://img.shields.io/badge/Microsoft-Copilot%20Studio-purple?style=for-the-badge)
![API](https://img.shields.io/badge/Microsoft-Graph%20API-blue?style=for-the-badge)

---

> An AI agent that handles the painful parts of cross-timezone interview scheduling so HR doesn't have to.

---

## 🎯 The Problem

Recruiters at global companies spend hours every day juggling calendars across US, India, Mexico and other regions. Manual timezone math, OOO checking, follow-up emails, repeat. **It's a full-time job hidden inside another full-time job.**

---

## 💡 The Solution

A conversational AI agent inside Microsoft Copilot that:

- Reads internal team calendars automatically
- Finds common availability AND individual free slots across timezones
- Detects Out of Office and surfaces next-available dates
- Shows every time in dual timezones (local + HR's timezone)
- Drafts confirmation emails for both candidate and hiring manager
- Keeps HR in control of every scheduling decision

**HR types one sentence. Agent does the rest.**

---

## 🏗️ How It Works (High Level)

```
HR types in Copilot
      ↓
AI Agent (Copilot Studio)
      ↓
Workflow Engine (Power Automate)
      ↓
Microsoft Graph API + OAuth 2.0
      ↓
Real Outlook Calendars
      ↓
Formatted response back to HR
```

The agent uses a 4-prompt architecture, where each prompt has exactly one job. This is the core engineering decision that makes the agent accurate instead of hallucinating.

---

## ⚙️ Tech Stack

- **Microsoft Copilot Studio** — agent platform
- **Power Automate** — workflow orchestration
- **Microsoft Graph API** — calendar data access
- **Azure AD App Registration** — secure authentication via OAuth 2.0
- **Microsoft 365 Outlook** — calendar source

---

## 🔐 Security & Privacy

- No personal credentials stored anywhere
- Tenant-scoped access only — never reaches outside the company
- Token-based authentication that expires hourly
- Full audit trail of every calendar access
- HR approves every email before it sends — agent never acts unilaterally

---

## 🌍 Time Zones Handled

US (Eastern, Central, Mountain, Pacific) · India (IST) · Mexico (CST/EST)

Easily extendable to additional regions.

---

## 🗺️ Roadmap

**V1 (current)** — Working proof of concept with multi-user calendar reading, OOO detection, dual timezone display, and email drafting.

**V2 (next phase)** — Production-grade scalability:
- Dynamic user lists from M365 Groups (no hardcoded names)
- Apply-to-each loops for any team size
- Pagination, retry logic, and error tolerance
- Performance tuning for large-scale tenants

**V3 (future)** — Candidate self-scheduling links, ATS integration, automated reminders, panel interview support.

---

## 💭 Engineering Philosophy

A few principles that shaped this build:

**Separate concerns ruthlessly.** One agent prompt per task means one job done well, not four jobs done poorly.

**Build for the demo first, abstract later.** V1 proves the concept. V2 makes it scale. Skipping V1 to "build it right" usually means building it wrong.

**Keep humans in the loop.** AI presents options. Humans decide. Agents that act unilaterally on irreversible decisions break trust fast.

**Documentation matters.** Every architectural decision is documented so future me (or anyone else) can understand the why, not just the what.

---

## 📝 About This Project

Built as a personal project exploring enterprise AI agent architecture. Working demo proves the system handles real calendars across real timezones with real authentication.

The interesting engineering wasn't writing the AI prompts — it was figuring out the right separation of responsibilities between agent logic, workflow orchestration, and secure API access.

---

*Built by Maithili Deshpande*
