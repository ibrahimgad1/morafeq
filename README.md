# 🏠 Morafeq — Student Housing Platform


# Morafeq Demo video
https://github.com/user-attachments/assets/d0ea759f-37ae-4516-976a-a040e5506c86





> A complete student-housing ecosystem connecting property owners with students through AI-powered roommate matching, escrow payments, and real-time communication.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Roles](#system-roles)
- [Architecture Highlights](#architecture-highlights)
- [Key Modules](#key-modules)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)

---

## Overview

**Morafeq** (Arabic: رفيق, meaning "companion") is a full-stack student housing platform built to simplify the process of finding student accommodation. It goes beyond simple listings — students can evaluate roommate compatibility, explore area insights, and complete the entire booking and payment process within the platform.

---

## Features

### 👤 User & Authentication
- Role-based authentication: **Admin**, **Owner**, **Expatriate (Student)**
- Profile system with verification, messaging, reviews, and notifications
- Owner identity verification via national ID upload reviewed by admin

### 🏢 Apartment Management
- Draft → Submit → Admin Approval workflow
- Full room management: room names, capacities, room-specific images
- Strict validation: bed count must match tenant capacity; room totals must match apartment max
- Re-approval required on any edit to a published apartment

### 🔍 Student Browsing
- Listings with search, filters, and apartment ratings
- Favorites, detailed apartment pages, area insights, roommate compatibility
- Public owner profiles (name, photo, ratings — no private data exposed)

### 🤝 Roommate Matching
- Dedicated **Roommate Match Profile** covering:
  - Academic info, housing preferences, lifestyle habits
  - Cleanliness level, sleep schedule, smoking preferences
  - Guest policy, cooking habits, conflict-resolution style, personal interests
- Compatibility score with match strengths and potential warnings
- Roommate cards showing only public info: photo, display name, university, faculty, interests, compatibility %

### 📍 Area Insights
- Auto-analyzes ~1km radius around each property on creation/update
- Identifies: hospitals, pharmacies, supermarkets, restaurants, cafés, universities, transport
- Generates **Area Score**, advantages, disadvantages, and walking-distance info

### 📅 Booking System
- Room selection → booking request → owner approval → payment window (1 hour)
- Auto-expiry on missed payment: reserved place released, capacity recalculated, both parties notified
- Detailed invoice: rent + deposit + platform fee breakdown

### 💰 Escrow Payments
- Funds split into rent, deposit, and platform fee components and held securely
- Post move-in: student confirms occupancy → funds released to owner
- **Dispute flow**: admin reviews → student refund (full) or owner gets deposit + platform keeps fee + partial rent refund to student

### ⭐ Reviews & Messaging
- Students: one review per apartment, one per owner
- Owners: one review per student
- Reviews affect average ratings across cards, detail pages, and profiles
- Deleted reviews archived internally for historical records
- Direct messaging between owners and students throughout the lifecycle

### 🤖 AI Assistant — "رفيق"
- Available only to authenticated users
- Floating button → sidebar (non-intrusive)
- Helps with booking procedures, payments, roommate matching, area insights, and platform usage

### 📊 Owner Analytics Dashboard
- Pending and received funds
- Apartment occupancy stats, room-level breakdowns
- Booking activity and apartment performance metrics

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Backend | NestJS, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Auth | JWT + Role-based guards |
| Payments | Escrow system (internal) |
| Real-time | WebSockets / Notifications |
| AI | Integrated AI assistant backend |
| Maps | Google Maps API (Area Insights) |

---

## System Roles

| Role | Capabilities |
|---|---|
| **Admin** | Verify owner IDs, approve/reject apartments, resolve disputes |
| **Owner** | Create apartments, manage rooms, view analytics, communicate with students |
| **Expatriate** | Browse listings, book rooms, pay via escrow, review, and use AI assistant |

---

## Architecture Highlights

- **Escrow payment split** — rent, deposit, and platform fee tracked as separate components internally
- **Dynamic capacity tracking** — apartments hidden only when fully occupied; capacity restored on expiry/cancellation
- **Re-approval gate** — any edit to a live apartment pulls it from listings until admin re-approves
- **Privacy-first roommate cards** — phone/email never exposed; only public profile info shown
- **Area Insights pipeline** — triggered automatically on apartment create/update via geolocation service

---

## Key Modules

```
src/
├── auth/              # JWT, guards, role decorators
├── users/             # Profiles, verification, reviews
├── apartments/        # CRUD, approval workflow, capacity management
├── rooms/             # Room definitions, images, occupancy
├── bookings/          # Request flow, expiry, payment triggers
├── payments/          # Escrow logic, fund splitting, refunds
├── disputes/          # Admin review, resolution outcomes
├── roommate-profile/  # Structured lifestyle profile
├── compatibility/     # Matching engine, score calculation
├── area-insights/     # Geolocation analysis, scoring
├── messaging/         # Real-time chat
├── notifications/     # Event-driven alerts
├── analytics/         # Owner dashboard data
└── ai-assistant/      # رفيق assistant integration
```

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/morafeq.git
cd morafeq

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Run database migrations
npx prisma migrate dev

# Start development server
npm run start:dev
```

---

## Environment Variables

```env
DATABASE_URL=postgresql://user:password@localhost:5432/morafeq
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
GOOGLE_MAPS_API_KEY=your_google_maps_key
PAYMENT_SECRET=your_payment_secret
AI_API_KEY=your_ai_api_key
```

---

## Project Structure

```
morafeq/
├── client/                  # React frontend
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── services/
├── server/                  # NestJS backend
│   ├── src/
│   │   ├── modules/
│   │   ├── common/
│   │   └── prisma/
├── prisma/
│   └── schema.prisma
└── docker-compose.yml
```

---

*Built with ❤️  *
