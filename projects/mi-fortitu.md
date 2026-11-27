<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/mi-fortitu.md">🇪🇸 Español</a>
</div>

# Mi Fortitú

**The Full-Stack Mobile Companion Ecosystem for 42 Network Students**

![Status](https://img.shields.io/badge/Status-Published_(v2.3.0)-brightgreen?style=for-the-badge)
![Studio](https://img.shields.io/badge/Published_by-Mysticode-152c3a?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_%7C_Serverpod_4_%7C_PostgreSQL-02569B?style=for-the-badge)

[![Download on the App Store](https://img.shields.io/badge/Download_on_the-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6774077078)
[![Get it on Google Play](https://img.shields.io/badge/Get_it_on-Google_Play-01875F?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.mysticodeapps.mi_fortitu)

- **Type:** Full-Stack Mobile App + Web Backoffice
- **Publisher:** [Mysticode](https://pablovilchez.github.io/mysticode/)
- **Technologies:** Flutter, Dart, Serverpod 4, PostgreSQL, Redis, BLoC/Cubit, GoRouter, GetIt, 42 OAuth2, Clean Architecture
- **Platforms:** iOS & Android
- **Status:** Published in Production (`v2.3.0+32`)

---

## 📖 Overview

**Mi Fortitú** is a full-stack mobile platform built specifically for students of the **42 Network**. Originally started as a Flutter specialization project backed by Supabase, it was re-architected into a **100% Dart Full-Stack** ecosystem powered by **Serverpod 4**, enabling shared typed models, custom endpoints, role-based access control, and a dedicated web backoffice for managing campuses, clubs, and community features.

The app connects securely to both the official **42 Intranet API** and its own Serverpod backend, delivering a fast, native, dark-mode-first experience for daily campus life.

---

## ✨ Key Features

- **🔐 Official 42 OAuth2 Integration:** Seamless login via 42 Intra with secure token management and silent refresh, keeping sensitive academic data device-first.
- **📊 Academic Dashboard:** Instant overview of Level, XP progress, Wallet (₳), Evaluation Points, active cursus, and project history.
- **🗺️ Live 2D Cluster Maps:** Interactive campus cluster maps showing online students and exact workstation locations.
- **👥 Friends & Peer Locator:** Server-persisted friend lists (`UserFriend`) to quickly see which peers are on campus or working on the same projects.
- **📅 Events & Evaluation Slots:** Browse and subscribe to campus events, and manage evaluation slots directly from mobile.
- **🎭 Student Clubs & Campus Games:** Create, discover, and manage campus clubs, plus student-created mini-games and an in-progress gamification module (*Incubator / Titu*).
- **🛠️ Web Backoffice Dashboard:** Admin interface for managing campus cluster layouts, domain aliases, user feedback, clubs, and games.
- **🌍 Multi-Language Support:** Full localization in English, Spanish, and French.

---

## ⚙️ Architecture & Backend

- **100% Dart Stack:** Shared protocol definitions and generated client between the Flutter app (`mi_fortitu_flutter`) and the Serverpod 4 server (`mi_fortitu_server`).
- **Clean Architecture:** Strict separation of Data, Domain, and Presentation layers with BLoC/Cubit state management, `go_router`, and `get_it` dependency injection.
- **PostgreSQL & Redis:** Relational persistence for social features, clubs, campus maps, and feedback, paired with Redis caching.
- **Role-Based Access Control:** Multi-tier permissions separating standard students, testers, campus staff, and system administrators.

---

## 🖼️ Screenshots

<p align="center">
  <img src="../assets/mi_fortitu/dashboard.png" width="22%" alt="Dashboard" />
  <img src="../assets/mi_fortitu/dashboard_2.png" width="22%" alt="Dashboard Extended" />
  <img src="../assets/mi_fortitu/clusters.png" width="22%" alt="Cluster Map" />
  <img src="../assets/mi_fortitu/calendar.png" width="22%" alt="Calendar" />
</p>
<p align="center">
  <img src="../assets/mi_fortitu/slots.png" width="22%" alt="Evaluation Slots" />
  <img src="../assets/mi_fortitu/friends.png" width="22%" alt="Friends" />
  <img src="../assets/mi_fortitu/event.png" width="22%" alt="Event Details" />
  <img src="../assets/mi_fortitu/profile.png" width="22%" alt="Student Profile" />
</p>

---

## 🏗️ Technical Challenges

- **Full-Stack Migration (Supabase → Serverpod 4):** Designing relational schemas, custom endpoints, refresh-token authentication, and migrating legacy local data to server-side persistence without disrupting active users.
- **Dual Auth & 42 API Rate Limits:** Orchestrating Serverpod sessions alongside the 42 OAuth2 token lifecycle while caching heavy campus/cluster payloads cleanly.
- **Multi-Campus Cluster Mapping:** Building a flexible coordinate and backoffice system so different 42 campuses worldwide can map and update their physical clusters.
- **Cross-Platform Store Publishing:** Managing iOS App Store and Google Play releases, force-update flows, deep links (`app_links`), and privacy compliance.

---

## 📅 Timeline

- **12/2024:** Concept & initial Flutter development
- **07/2025:** First closed beta release (BaaS edition)
- **03/2026:** Full-stack migration to Serverpod
- **11/2026:** Production release `v2.3.0` on iOS & Android with web backoffice, clubs, and server-side friends
