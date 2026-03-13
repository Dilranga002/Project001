# FinTrack 💼
### Smart Student Job & Earnings Platform

> A centralized mobile and web platform connecting CINEC Campus Faculty of Computing students with verified part-time household service opportunities — built to be safe, flexible, and student-first.

![Status](https://img.shields.io/badge/Status-In%20Development-7c4dff?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20%26%20Mobile-00e5ff?style=for-the-badge)


---

## 📌 Project Overview

**FinTrack** is an academic research project developed by students of the Faculty of Computing, CINEC Campus. The platform aims to bridge the gap between university students seeking flexible part-time income and households in need of reliable, student-provided services.

The system provides a dual-sided platform — students can discover, apply for, and manage part-time jobs, while households can post service requests and connect with verified student workers. The web application is deployed first (Phase 4), followed by a full mobile application for both iOS and Android (Phase 6).

<p align="center">
  <img src="./.assets/Fintrack_UI_Showcase.png" alt="FinTrack UI Showcase" width="800">
</p>

---

## ❗ Problem Statement

Face significant challenges when trying to find part-time work that fits around their academic schedule:

- **No dedicated platform** exists that caters specifically to the student workforce
- **Safety and trust concerns** when dealing with unknown employers or households
- **Inflexible job commitments** that conflict with lecture timetables and exam periods
- **Low pay rates** that do not reflect student skill sets
- **No verification system** to ensure legitimacy of job listings or employers

These barriers discourage students from pursuing part-time opportunities, limiting their financial independence and real-world experience during their studies.

---

## 💡 Proposed Solution

FinTrack addresses these challenges through a structured, verified, and student-centric platform:

- 🔐 **Student ID Verification** — every student must verify their university ID before accessing job listings, building a trusted community
- 🏠 **Household Verification** — households must submit valid identification (Utility Bill or IC) before posting jobs
- 🗓️ **Flexible Scheduling** — job listings display clear time slots (Weekdays / Weekends / Both) so students can filter by availability
- 📊 **Student Dashboard** — tracks earnings, completed jobs, ratings, and skill progress in one place
- 🔔 **Smart Job Alerts** — students receive instant notifications via In-app, Email, or SMS/WhatsApp when matching jobs are posted
- 🤖 **AI Spending Insights** — a Python/Flask module analyses earning patterns and provides personalised financial tips

---

## ⚙️ Key Functional Requirements

| # | Requirement | Priority |
|---|---|---|
| FR-01 | User Registration & Login (Student / Household) | High |
| FR-02 | Student ID Verification via document upload | High |
| FR-03 | Household Verification via Utility Bill or IC | High |
| FR-04 | Job Listing — post, browse, filter, and apply | High |
| FR-05 | Student Dashboard — earnings, jobs, ratings | High |
| FR-06 | Real-time Job Alert Notifications (FCM) | Medium |
| FR-07 | In-app Messaging between Student and Household | Medium |
| FR-08 | Review & Rating system (post-job completion) | Medium |
| FR-09 | AI-based Spending Insights & Earnings Summary | Low |
| FR-10 | Admin Panel — manage users, verify documents | High |

---

## 🏗️ System Architecture

FinTrack follows a **3-tier architecture** separating presentation, application logic, and data management.

```
┌─────────────────────────────────────────────────┐
│               PRESENTATION LAYER                │
│                                                 │
│   React.js (Web App)   React Native (Mobile)    │
│   • Student Dashboard  • iOS & Android          │
│   • Job Listings       • Push Notifications     │
│   • Admin Panel        • Offline Support        │
└─────────────────┬───────────────────────────────┘
                  │  REST API (HTTPS / JSON)
┌─────────────────▼───────────────────────────────┐
│              APPLICATION LAYER                  │
│                                                 │
│           Node.js & Express.js                  │
│   • JWT Authentication & OAuth2                 │
│   • Student ID & Household Verification Logic   │
│   • Job Matching & Notification Engine          │
│   • Firebase FCM (Push Notifications)           │
│   • Python / Flask (AI Insights Module)         │
└─────────────────┬───────────────────────────────┘
                  │  Mongoose ODM
┌─────────────────▼───────────────────────────────┐
│                 DATA LAYER                      │
│                                                 │
│              MongoDB Atlas                      │
│   • Users, Jobs, Applications Collections      │
│   • Verification Documents (AWS S3)             │
│   • Hosted on AWS EC2 / CloudFront CDN          │
└─────────────────────────────────────────────────┘
```

### Tech Stack at a Glance

| Layer | Technology |
|---|---|
| Web Frontend | React.js |
| Mobile App | React Native (iOS & Android) |
| Backend API | Node.js & Express.js |
| Database | MongoDB Atlas |
| File Storage | AWS S3 |
| Hosting | AWS EC2 + CloudFront CDN |
| Auth | JWT + OAuth2 |
| Notifications | Firebase FCM |
| AI Module | Python & Flask |

---

## 🗓️ Project Timeline

> Total Duration: **6 Months** — April to September 2026
> Methodology: **Agile Scrum** (2-week sprints)

| Phase | Focus | Deliverable |
|---|---|---|
| 🎯 Phase 1 | Project Initiation & Planning | SRS Document, Architecture Diagram |
| 🎨 Phase 2 | UI/UX Design & Prototyping | Figma Prototype, Database Schema |
| ⚙️ Phase 3 | Core Backend Development | REST API, Auth System, AWS Setup |
| 🌐 Phase 4 | **Web App Development & Deployment** | Live Web Application ✅ |
| 📱 Phase 5 | Mobile App Development & Testing | Tested iOS & Android Build |
| 🚀 Phase 6 | **Mobile Deployment & Project Closure** | Live on Play Store & App Store ✅ | |

> **Deployment Strategy:** Web application is launched first in Phase 4 to validate core features with real users. Mobile applications for iOS and Android follow in Phase 6 after full testing.

---

## 📄 License

This project is developed for **academic purposes** under the Faculty of Computing, CINEC Campus. All rights reserved © 2026 FinTrack Team.

---

<div align="center">
  <strong>FinTrack</strong> · Faculty of Computing · CINEC Campus · 2026<br>
  <code>#ReactJS</code> <code>#NodeJS</code> <code>#MongoDB</code> <code>#ReactNative</code> <code>#AWS</code>
</div>