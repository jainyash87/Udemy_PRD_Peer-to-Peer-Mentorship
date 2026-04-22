# 📚 Udemy Peer-to-Peer Mentorship Feature — Product Requirements Document

> A complete, production-grade PRD for a peer mentorship feature designed to reduce course drop-off, resolve learner doubts in real time, and build a collaborative learning ecosystem on Udemy India.

![PRD Version](https://img.shields.io/badge/Version-1.0-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Platform](https://img.shields.io/badge/Platform-Udemy%20India-red)
![Audience](https://img.shields.io/badge/Audience-B2C%20Learners-green)
![Language](https://img.shields.io/badge/Language-English%20%7C%20Hindi-purple)

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Solution Summary](#-solution-summary)
4. [User Personas](#-user-personas)
5. [Feature Highlights](#-feature-highlights)
6. [User Flows](#-user-flows)
7. [Technical Architecture](#-technical-architecture)
8. [Success Metrics](#-success-metrics)
9. [Edge Cases Handled](#-edge-cases-handled)
10. [Document Structure](#-document-structure)
11. [How to Use This PRD](#-how-to-use-this-prd)
12. [About the Author](#-about-the-author)
13. [Read the Full Article](#-read-the-full-article)

---

## 🧭 Project Overview

| Attribute       | Detail                                              |
|-----------------|-----------------------------------------------------|
| Product         | Udemy Peer-to-Peer Mentorship Feature               |
| Market          | India — B2C Learners                                |
| Scope           | English-language courses · Top 5 high-dropout categories |
| PRD Version     | 1.0                                                 |
| Date            | April 2026                                          |
| Document Type   | Product Requirements Document (PRD)                 |
| Target Timeline | Measurable impact within 6 months of feature launch |

---

## ❗ Problem Statement

Udemy's current learning experience is **fully asynchronous**. When learners get stuck, they post a question in the course Q&A and wait — often **3+ days** — for a response that may be incomplete, unverifiable, or never come at all.

This gap is causing measurable learner drift toward **live, interactive platforms**.

### Core Pain Points

| # | Challenge | Impact |
|---|-----------|--------|
| 1 | Instructor response time often exceeds 3 days | Learner momentum is lost |
| 2 | Answers are often incomplete or half-baked | Follow-up queries pile up |
| 3 | No trust signal on answer quality | Learners cannot verify correctness |
| 4 | No motivation for learners to post queries | Doubts go unresolved silently |
| 5 | Instructors unavailable 24×7 | No real-time help during active learning |
| 6 | Posting queries is cumbersome | Friction reduces engagement |
| 7 | No live or interactive resolution path | Learners migrate to competitor platforms |

---

## 💡 Solution Summary

A **Peer-to-Peer Mentorship system** that connects motivated learners with Udemy-vetted peer mentors in real time — directly within the platform.

```
Learner gets stuck
       ↓
Opens Mentorship page (availability loads in <0.1 sec)
       ↓
Finds mentor by skill, availability, channel, rating
       ↓
Books a 30/45/60 min session OR joins a Live Now mentor instantly
       ↓
Session via Zoom (embedded) + Google Calendar invite auto-sent
       ↓
Post-session: mandatory rating + optional review
       ↓
Mentor earns: free courses / coupons / loyalty points
```

---

## 👤 User Personas

### Priority Persona: Motivated Learner ⭐

> All design, scope, and feature decisions are primarily optimized for this persona.

| Attribute | Details |
|-----------|---------|
| Name | Rahul / Priya |
| Background | College students, working professionals, career switchers across India |
| Enrolled in | Data Science, AWS, Product Management (top dropout categories) |
| Motivation | Genuinely wants to complete courses but loses momentum when stuck |
| Frustration | Stuck mid-course with no one to turn to; Q&A is slow and unreliable |
| Goal | Complete course with deep understanding; resolve doubts without losing momentum |

### Secondary Personas

| Persona | Role | Likely Behaviour |
|---------|------|-----------------|
| Ultra Motivated Learner | Mentor | Self-driven; may become a high-quality mentor |
| Unmotivated Learner | Passive Mentee | Low adoption unless nudged |

---

## ✨ Feature Highlights

### For Learners (Mentees)
- **Mentorship Discovery Page** — filter by skill, availability, channel, rating
- **Live Now** badge — join a mentor instantly with one tap
- **Session Booking** — 30, 45, or 60 min slots with Zoom + Google Calendar
- **2 sessions/week limit** — demand-supply balance; resets every Monday 00:00 IST
- **Post-session chat** — async follow-up with the same mentor
- **Mandatory rating** for sessions > 15 min; builds mentor trust signals

### For Mentors
- **Mentor Dashboard** — manage availability, channels, upcoming sessions
- **Reward System** — free courses, coupons, loyalty points per session hour
- **Live Status Toggle** — single-tap availability control
- **Strike System** — fair accountability for last-minute cancellations
- **Session History** — ratings received, hours completed, rewards earned

---

## 🔄 User Flows

### Mentee Flow

```
Entry (2 paths):
  A. Within course → "Get Help from a Mentor" (contextual)
  B. Navbar → Mentorship page (direct browse)

Core:
Browse & filter → Select mentor → 
  [Live Now] → Join Zoom instantly
  [Not available] → Book 30/45/60 min slot
→ Email + Calendar confirmation
→ Session conducted
→ Rating & review prompt (if session > 15 min)

Follow-up:
Doubt unresolved → Rebook OR async chat
```

### Mentor Flow

```
Onboarding (2 paths):
  A. Learner applies via in-platform form
  B. Udemy invites high-performing learners

Core:
Vetted & approved → Profile setup (skills, channels, availability)
→ Session request received
→ Accept / Reject / Propose alternate
→ Calendar booked + 30-min reminder
→ Session conducted
→ Rewards auto-credited to dashboard
```

---

## 🛠 Technical Architecture

### Integrations

| Component | Tool | Notes |
|-----------|------|-------|
| Video sessions | Zoom SDK | No external login required; embedded in platform |
| Calendar | Google Calendar | Auto-event creation on booking confirmation |
| Email | Transactional email service | SLA: delivered within 1 minute of trigger |
| Platform | iOS, Android, Web | Fully responsive at launch |
| Language | English + Hindi | Toggle persistent across sessions |

### Non-Functional Requirements (Key)

| Requirement | Target |
|-------------|--------|
| Availability data load | ≤ 0.1 seconds |
| Email delivery SLA | ≤ 1 minute |
| Concurrent session support | 1,000 at launch → 5,000 within 12 months |
| Double-booking prevention | Slot locked in < 1 second |
| Transcript retention | 90 days (Udemy admin access only) |
| Data compliance | India DPDP Act 2023 |

---

## 📊 Success Metrics

### Business Metrics (6-month targets)

| Metric | Baseline | Target |
|--------|----------|--------|
| Mentor session booking rate | 0% | 15% of MAU |
| Monthly Active Users (MAU) | Current at launch | +20% growth |
| Course completion rate (mentored) | 20% | 35% |
| Mentor retention rate | 0% | 60% (3 consecutive months) |
| Revenue per user | Current RPU | +10% vs non-mentored |

### User Metrics (6-month targets)

| Metric | Target |
|--------|--------|
| Learner satisfaction score | ≥ 4.0 / 5.0 |
| Quality mentor availability | ≥ 70% of booking attempts fulfilled within 24 hrs |
| Doubt resolution rate | ≥ 75% |
| Session repeat rate | ≥ 30% of mentees rebook within same month |
| Mentor NPS | ≥ 40 |

---

## 🚨 Edge Cases Handled

This PRD documents **11 edge cases** across three categories:

### Booking & Scheduling
| Edge Case | System Behaviour |
|-----------|-----------------|
| Mentor no-show | 5 min grace → auto-cancel → doesn't count against mentee's 2/week limit |
| Last-minute cancellation (< 30 min) | Strike logged; 3 strikes in 30 days → temporary suspension |
| Double-booking race condition | Real-time slot lock in < 1 sec; second mentee sees "Slot just taken" |
| Mentee hits 2/week limit | Blocked with reset date shown (Mondays, 00:00 IST) |
| Session overrun | 5-min warning; Zoom flagged at time limit; prompt to rebook |

### Safety & Integrity
| Edge Case | System Behaviour |
|-----------|-----------------|
| Inappropriate content | Auto-flag transcript → admin alert within 24 hrs → review → possible suspension |
| Reward manipulation (fake sessions) | Reward requires verified session ≥ 15 min + mentee rating; suspicious pairs flagged for audit |
| Google Calendar conflict | System checks calendar before confirming; conflicting slots shown as unavailable |

### Technical
| Edge Case | System Behaviour |
|-----------|-----------------|
| Zoom link failure | Auto-retry ×2; fallback Google Meet link sent via email |
| Email delivery failure | Retry ×3 within 5 min; fallback in-app notification |
| Stale "Live Now" status | Auto-update within 60 sec of disconnect; badge removed immediately |

---

## 📁 Document Structure

```
udemy-p2p-mentorship-prd/
│
├── README.md                          ← You are here
│
├── PRD/
│   ├── Udemy_PRD_Peer_Mentorship.docx ← Full PRD (Word format)
│   └── PRD___Udemy.txt                ← Raw PRD draft
│
├── Wireframes/
│   ├── Screen_1_Mentorship_Discovery.jpg  ← Mentor discovery page
│   ├── Screen_2_Mentor_Profile_Booking.jpg ← Profile + booking flow
│   └── Screen_3_Mentor_Dashboard.jpg      ← Mentor admin dashboard
│
└── Assets/
    └── linkedin_posts.md              ← LinkedIn post drafts
```

---

## 📖 How to Use This PRD

This PRD is designed to be **immediately usable** by cross-functional teams:

**For Engineers** — Jump to Section 6 (Requirements) for technical specs, integrations, and NFRs. Edge cases in Section 8 cover system behaviours that need to be built.

**For Designers** — Section 6.2 (Design Requirements) and Section 7 (Wireframes) cover every screen. Section 4 (User Stories + Acceptance Criteria) defines pass/fail conditions for each UI state.

**For Data / Analytics** — Section 9 (Success Metrics) includes baselines, 6-month targets, and a quarterly review framework ready to be loaded into any tracking tool.

**For PMs building their portfolio** — This PRD demonstrates: persona prioritization rationale, constraint-based feature design, structured edge case thinking, and a metric framework with review cadence — not just targets.

---

## 👋 About the Author

This PRD was written as part of a PM portfolio project exploring real-world feature design for major EdTech platforms.

The goal: demonstrate how a structured product thinking process — from problem framing to metric design — translates into a document that an actual cross-functional team could ship from.

> 💬 Open to feedback, collaboration, and PM conversations. Connect on [LinkedIn](#).

---

## 📰 Read the Full Article

A detailed Medium article breaking down the product thinking behind this PRD is available here:

**→ [How I Designed Udemy's Missing Feature: A Peer-to-Peer Mentorship System (Full PRD Breakdown)](#)**

The article covers:
- Why I chose the Motivated Learner as the priority persona (and what I ruled out)
- The constraint that saved the feature from failing at scale (the 2 sessions/week limit)
- How I structured rewards so mentors stay motivated beyond the first session
- The 3 edge cases that changed the core design
- What I'd do differently in v2

---

## 📜 License

This PRD is shared for educational and portfolio purposes.  
Feel free to reference, adapt, or build on it — attribution appreciated.

---

*Version 1.0 · April 2026 · Udemy India — B2C Peer Mentorship Feature*
