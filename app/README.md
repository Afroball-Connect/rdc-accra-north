# RDC App — Architecture & Setup

## Overview

The RDC app is the digital backbone of the academy. It serves four user types: **Players**, **Parents**, **Coaches**, and **Scouts**. It's built as a mobile-first application with a web dashboard for coaches and administrators.

---

## Tech Stack

| Layer        | Technology                              | Rationale                                          |
|--------------|-----------------------------------------|----------------------------------------------------|
| Mobile App   | React Native (Expo)                     | Cross-platform (iOS + Android), fast development   |
| Web Dashboard| Next.js 14 (App Router)                 | SEO-friendly, server components, Vercel-ready      |
| Backend      | Supabase (PostgreSQL + Auth + Realtime)  | Open source, generous free tier, real-time data    |
| Storage      | Supabase Storage                        | Player videos, profile photos, documents           |
| Payments     | Paystack / MoMo API                     | Ghana-native payment processing                    |
| Push         | Expo Push Notifications                 | Match reminders, fee due notices, achievements     |
| Hosting      | Vercel (web) + EAS (mobile builds)      | Fast, reliable, good free tiers                    |

---

## User Roles & Features

### 👤 Player (Ages 6–18)
- View training schedule and attendance record
- See personal stats (goals, assists, fitness scores)
- Track badges and achievements
- View coach feedback
- Match day notifications
- Highlight reel (video clips uploaded by coaches)

### 👨‍👩‍👧 Parent
- Everything the player sees, plus:
- Fee payment (Paystack / Mobile Money)
- Coach messaging
- Progress reports (termly)
- Book extra sessions
- Emergency contact management
- Consent forms (medical, photo/video, travel)

### 🏃 Coach
- Squad management (rosters, positions)
- Attendance logging
- Session planning and logging
- Player ratings (technical, tactical, physical, mental)
- Match result entry
- Video upload (highlights, training clips)
- Communication with parents

### 🔍 Scout
- Browse player profiles (with consent)
- Filter by age, position, location
- View player stats and video highlights
- Flag players of interest
- Request player for trial
- Track scouting history

---

## Database Schema (Supabase)

```sql
-- Core Tables

players (
  id uuid PRIMARY KEY,
  first_name text,
  last_name text,
  date_of_birth date,
  gender text,
  position text,
  nationality text,
  photo_url text,
  rdc_location text,  -- 'accra-north', 'kumasi', etc.
  joined_date date,
  status text,  -- 'active', 'trial', 'graduated', 'transferred'
  parent_id uuid REFERENCES parents(id),
  created_at timestamptz
);

parents (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  first_name text,
  last_name text,
  phone text,
  email text,
  relationship text,  -- 'father', 'mother', 'guardian'
  created_at timestamptz
);

coaches (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  first_name text,
  last_name text,
  qualifications text[],
  specialisation text,  -- 'goalkeeper', 'fitness', 'technical'
  rdc_location text,
  created_at timestamptz
);

sessions (
  id uuid PRIMARY KEY,
  rdc_location text,
  age_group text,  -- 'u10', 'u13', 'u15', 'u18'
  session_date date,
  start_time time,
  end_time time,
  coach_id uuid REFERENCES coaches(id),
  notes text,
  created_at timestamptz
);

attendance (
  id uuid PRIMARY KEY,
  session_id uuid REFERENCES sessions(id),
  player_id uuid REFERENCES players(id),
  status text,  -- 'present', 'absent', 'late', 'excused'
  notes text
);

player_stats (
  id uuid PRIMARY KEY,
  player_id uuid REFERENCES players(id),
  season text,
  matches_played int,
  goals int,
  assists int,
  yellow_cards int,
  red_cards int,
  minutes_played int,
  fitness_score decimal,
  technical_score decimal,
  tactical_score decimal,
  mental_score decimal,
  updated_at timestamptz
);

badges (
  id uuid PRIMARY KEY,
  player_id uuid REFERENCES players(id),
  badge_type text,  -- 'top_scorer', 'iron_player', 'most_improved', etc.
  awarded_date date,
  season text
);

scouting_reports (
  id uuid PRIMARY KEY,
  player_id uuid REFERENCES players(id),
  scout_name text,
  club text,
  rating decimal,
  notes text,
  recommendation text,  -- 'trial', 'watch', 'sign', 'pass'
  created_at timestamptz
);

fee_payments (
  id uuid PRIMARY KEY,
  player_id uuid REFERENCES players(id),
  amount decimal,
  currency text DEFAULT 'GHS',
  payment_method text,  -- 'momo', 'paystack', 'bank_transfer'
  status text,  -- 'pending', 'completed', 'failed', 'refunded'
  payment_date date,
  reference text,
  created_at timestamptz
);
```

---

## App Screens

### Mobile (Player/Parent)
1. **Home** — upcoming sessions, recent results, latest badge
2. **Schedule** — weekly training calendar
3. **Stats** — personal performance dashboard
4. **Badges** — achievements gallery
5. **Payments** — fee status and payment history
6. **Messages** — coach communication
7. **Profile** — player details, medical info

### Web Dashboard (Coach/Admin)
1. **Dashboard** — overview: attendance, revenue, player count
2. **Players** — full roster with search and filters
3. **Sessions** — create, edit, log attendance
4. **Stats** — enter match and training data
5. **Scouting** — manage player profiles visible to scouts
6. **Payments** — fee tracking and reconciliation
7. **Reports** — termly player progress reports
8. **Settings** — RDC configuration, user management

---

## Development Roadmap

### Phase 1 — MVP (Months 1–3)
- [ ] Supabase project setup with schema
- [ ] Authentication (email + phone)
- [ ] Player profiles (basic)
- [ ] Session scheduling and attendance
- [ ] Parent fee payment (Paystack)
- [ ] Coach dashboard (basic)

### Phase 2 — Core Features (Months 3–6)
- [ ] Player stats tracking
- [ ] Badge/achievement system
- [ ] Coach-parent messaging
- [ ] Video upload (player highlights)
- [ ] Push notifications
- [ ] Mobile app (Expo) — player + parent views

### Phase 3 — Scouting & Network (Months 6–9)
- [ ] Scout portal (player browsing, filtering)
- [ ] Scouting report system
- [ ] Multi-location support (franchise ready)
- [ ] Advanced analytics and reports
- [ ] Termly progress report generation

### Phase 4 — Scale (Months 9–12)
- [ ] AI-powered player recommendations
- [ ] Automated highlight reel generation
- [ ] Sponsor integration
- [ ] Tournament management module
- [ ] Multi-language support (English, Twi, Ga)
