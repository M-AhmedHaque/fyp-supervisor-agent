# FYP Supervisor Agent 🎓

> An Agentic AI system for automated FYP progress tracking, pattern detection, and supervisor intelligence — built at zero infrastructure cost.

---

## Overview

FYP Supervisor Agent is a multi-agent agentic AI system that automates the Final Year Project supervision process at universities. Three autonomous agents handle the full supervision pipeline — from collecting weekly student progress to detecting behavioral anomalies to delivering AI-generated briefings to supervisors.

Built as a course project for the **Agentic AI** course at **FAST-NUCES Karachi** (Semester 8, Spring 2026).

**Total infrastructure cost: PKR 0/month**

---

## Team

| Name | Roll No | Section |
|---|---|---|
| Muhammad Ahmed Haque | 22K-4232 | A |
| Muhammad Sadiq | 22K-4303 | B |
| Syed Muhammad Irtiza | 22K-4638 | B |

**Course Instructor:** Dr. Muhammad Farrukh Shahid

---

## The Problem

FYP supervision at Pakistani universities is broken:

- Supervisors manage 8–10 groups with no centralized tracking
- No memory of previous discussions across weeks
- No early warning when groups fall behind
- Students get inconsistent, delayed feedback
- Groups that stop submitting receive no follow-up

---

## The Solution — 3 Autonomous Agents

### Agent 1 — Submission Handler
Triggers on every new Google Form submission. Fetches full group history, runs AI analysis, detects suspicious patterns, logs results, emails feedback to student, and alerts supervisor if flags are detected.

### Agent 2 — Monday Supervisor Briefing
Fires every Monday at 8:00 AM. Reads all past-week submissions, generates an AI-written professional briefing per supervisor, and emails it automatically.

### Agent 3 — Missing Submission Detector
Fires every Sunday at 8:00 PM. Detects groups that haven't submitted, sends reminders to group leads, and escalates to supervisor if a group has missed 2+ consecutive weeks.

---

## What Makes This Agentic

| Property | Implementation |
|---|---|
| **Autonomy** | Agents operate on triggers/schedules with zero human input |
| **Memory** | Google Sheets stores full submission history across sessions |
| **Perception** | Agents respond to form submissions and calendar events |
| **Reasoning** | LLaMA 3.3 70B analyzes history to detect patterns |
| **Action** | Emails, sheet updates, alerts — all automatic |
| **Goal-Directedness** | Each agent pursues a specific supervision objective end-to-end |

---

## Tech Stack

| Component | Tool | Cost |
|---|---|---|
| Student input | Google Forms | Free |
| Persistent memory | Google Sheets | Free |
| Workflow engine | n8n Cloud | Free (2,500 runs/mo) |
| AI model | LLaMA 3.3 70B | Free via Groq |
| AI inference | Groq API | Free (500K tokens/day) |
| Email delivery | Gmail API | Free (500/day) |
| **TOTAL** | | **PKR 0/month** |

---

## Pattern Detection

Agent 1 detects 8 behavioral flags across submission history:

- **Repeated Blocker** — same issue mentioned 2+ consecutive weeks
- **Stagnant Progress** — less than 3% change over 2 weeks
- **Declining Progress** — completion % went backwards
- **Contradictory Claim** — re-reporting previously completed work
- **Vague Updates** — submissions becoming less detailed over time
- **Unrealistic Jump** — completion % jumped more than 25% in one week
- **Low Completion %** — significantly behind expected for the week
- **Consistently Behind** — At Risk or Behind for 3+ consecutive weeks

---

## Progress Status Formula

```
Expected % = (Current Week / Total Weeks) × 100
Gap        = Expected % − Actual %

Gap ≤ 15%  →  On Track
Gap ≤ 30%  →  At Risk
Gap > 30%  →  Behind
```

---

## Automated Emails

| # | Email | Recipient | Trigger |
|---|---|---|---|
| 1 | Progress Feedback | Group Lead | Every submission |
| 2 | Supervisor Alert | Supervisor | Flags detected |
| 3 | Monday Briefing | Supervisor | Every Monday 8AM |
| 4 | Submission Reminder | Group Lead | Sunday 8PM if missing |
| 5 | Escalation Alert | Supervisor | Sunday 8PM if 2+ weeks missed |

---

## Repository Structure

```
fyp-supervisor-agent/
├── workflows/
│   ├── workflow1_submission_handler.json
│   ├── workflow2_monday_briefing.json
│   └── workflow3_missing_submission_detector.json
├── docs/
│   ├── FYP_Supervisor_Agent_Course_Proposal.docx
│   └── FYP_Supervisor_Agent_IEEE_Report.docx
└── README.md
```

---

## Setup Guide

### Prerequisites
- n8n Cloud account (free) — [app.n8n.io](https://app.n8n.io)
- Google account (Gmail + Forms + Sheets)
- Groq API key (free) — [console.groq.com](https://console.groq.com)

---

### Step 1 — Google Form

Create a Google Form with these fields:

| Field | Type |
|---|---|
| Group Name | Dropdown (your group names) |
| Project Title | Short answer |
| Group Lead Name | Short answer |
| Group Lead Email | Short answer |
| Week Number | Dropdown (Week 1 – Week 12) |
| What did your group complete this week? | Paragraph |
| What blockers did your group face? | Paragraph |
| What is your plan for next week? | Paragraph |
| Overall completion % | Dropdown (0-10%, 11-20% ... 91-100%) |
| Do you need supervisor help? | Multiple choice (Yes / No) |
| If yes, describe what help you need | Paragraph |

Link the form to a Google Sheet: **Responses → Link to Sheets → Create new spreadsheet**

Name the sheet: `FYP Progress Tracker`

---

### Step 2 — Google Sheets Setup

In the linked sheet, add these columns after the last form field:

```
Expected %  |  Gap  |  Progress Status  |  Flags  |  AI Feedback  |  Supervisor Alerted  |  Email Sent
```

Add a second sheet tab named `Groups Registry` with these columns:

```
Group Name | Project Title | Group Lead Name | Group Lead Email | All Member Names | Supervisor Name | Supervisor Email | Start Date | Total Weeks | Active
```

Add one row per FYP group.

---

### Step 3 — Groq API Key

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with Google
3. API Keys → Create API Key
4. Copy the key (starts with `gsk_...`)

---

### Step 4 — n8n Credentials

In n8n → Settings → Credentials, add:

**Google Sheets OAuth2**
- Click Sign in with Google → authorize access

**Gmail OAuth2**
- Click Sign in with Google → authorize access

**Header Auth (for Groq)**
- Header Name: `Authorization`
- Header Value: `Bearer YOUR_GROQ_KEY`

---

### Step 5 — Import Workflows

1. In n8n, click **New Workflow → Import from file**
2. Import each of the 3 JSON files from the `workflows/` folder
3. In each workflow, update the credential references to your connected accounts
4. Update the **Sheet ID** in all Google Sheets nodes with your actual sheet ID (from the URL)
5. Activate all 3 workflows using the toggle (top right)

---

### Step 6 — Test

1. Fill the Google Form with test data
2. Wait 1 minute (or manually trigger Workflow 1)
3. Check: sheet updated, feedback email received
4. Manually trigger Workflow 2 to test the Monday briefing
5. Manually trigger Workflow 3 to test missing submission detection

---

## Key Implementation Notes

**Completion % as dropdown:** Google Forms linear scale maxes at 10. We use dropdown ranges (0-10%, 11-20% etc.) converted to midpoint numbers in the Code node.

**Excel timestamps:** Google Sheets stores timestamps as serial numbers. Agent 3 converts them using:
```javascript
const excelEpoch = new Date(1899, 11, 30);
const date = new Date(excelEpoch.getTime() + serialValue * 86400000);
```

**History isolation:** Agent 1 filters out the current week from history before passing to AI, preventing false duplicate detection.

**Current model:** `llama-3.3-70b-versatile` (llama-3.1-70b-versatile was deprecated — update if you encounter a model deprecation error).

---

## Scaling Thresholds

| Scenario | Condition | Fix |
|---|---|---|
| n8n limit hit | 600+ students/week | n8n Starter — $20/month |
| Groq rate limit | Many simultaneous submissions | Add Wait node between AI calls |
| Gmail limit hit | 500+ emails/day | SendGrid free tier as backup |

---

## Future Roadmap

- **Phase 2** — Meeting prep agent (supervisor emails → get full group history doc back)
- **Phase 3** — Google Sheets dashboard with progress charts per group
- **Phase 4** — WhatsApp/Telegram integration for student submissions
- **Phase 5** — Multi-university deployment with web dashboard

---

## License

MIT License — free to use, modify, and deploy.

---

*Built with n8n · LLaMA 3.3 70B · Groq · Google Workspace*
*FAST-NUCES Karachi · Agentic AI Course · Spring 2026*