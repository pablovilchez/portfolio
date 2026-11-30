<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/join-the-pool.md">🇪🇸 Español</a>
</div>

# Join the Pool

**Social Group Gifting & Collective Pools — *"The best gifts, together!"***

![Status](https://img.shields.io/badge/Status-Published_(v1.4.0)-brightgreen?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Full--Stack_Developer-blue?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_%7C_Serverpod_4_%7C_Firebase-02569B?style=for-the-badge)

[![Download on the App Store](https://img.shields.io/badge/Download_on_the-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/join-the-pool/id6768427551)
[![Get it on Google Play](https://img.shields.io/badge/Get_it_on-Google_Play-01875F?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=app.jointhepool.pool)
[![Website](https://img.shields.io/badge/Website-jointhepool.app-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://jointhepool.app)

- **Type:** Full-Stack Mobile App + Flutter Admin Panel
- **Role:** Full-Stack Flutter & Serverpod Developer *(external product — not affiliated with Mysticode)*
- **Technologies:** Flutter, Dart, Serverpod 4, PostgreSQL, Firebase Cloud Messaging, Apple & Google Sign-In, WebSockets, BLoC, GoRouter, GetIt, Freezed, fpdart, Shorebird
- **Platforms:** iOS, Android & Admin Web/Desktop
- **Status:** Published in Production (`v1.4.0+26`)

---

## 📖 Overview

**Join the Pool** is a social mobile platform that makes organizing group gifts and shared pools effortless. Users can create pools for gifts, trips, or experiences, invite friends via deep links, contribute together, track progress in real time, and stay updated via push notifications.

The project is architected as a **Dart monorepo** comprising the mobile client (`pool_fullstack_flutter`), a dedicated administration dashboard (`pool_fullstack_admin`), a typed client package, and a **Serverpod 4** backend (`pool_fullstack_server`).

---

## ✨ Key Features

- **🎁 Collective Pools & Drops:** Create public or private gift pools with target goals, media uploads, participation history, and shared progress tracking.
- **💳 Payments & Contributions:** Integrated payment workflows and contribution management across participants.
- **👥 Social Feed & Friendships:** Friend requests, social activity feed, participating pools history, and per-friend notification muting.
- **🔔 Real-Time & Push Notifications:** Firebase Cloud Messaging (iOS & Android) combined with WebSocket endpoints for live state updates.
- **🔗 Universal Deep Links & Smart Fallback:** Shareable pool URLs (`https://jointhepool.app/pool/:id`) with server-side HTML OpenGraph previews and automatic App Store / Google Play redirects when the app isn't installed.
- **🔐 Multi-Provider Auth:** Email/password with verification codes, Sign in with Apple, and Google Sign-In integrated via Serverpod Auth IDP.
- **🛠️ Dedicated Admin Panel:** Separate Flutter admin application (`pool_fullstack_admin`) for runtime app configuration, feature flags (e.g. public pool creation), moderation, and media management.
- **⚡ OTA Updates:** Integrated **Shorebird** code push for instant bug fixes and seamless user updates.

---

## 🖼️ Screenshots

<p align="center">
  <img src="../assets/join_the_pool/dashboard.jpg" width="28%" alt="Dashboard" />
  <img src="../assets/join_the_pool/pool_screen.jpg" width="28%" alt="Pool Detail" />
  <img src="../assets/join_the_pool/want_screen.jpg" width="28%" alt="Wishlist / Wants" />
</p>
<p align="center">
  <img src="../assets/join_the_pool/calendar.jpg" width="28%" alt="Calendar" />
  <img src="../assets/join_the_pool/friend_profile.jpg" width="28%" alt="Friend Profile" />
  <img src="../assets/join_the_pool/requests.jpg" width="28%" alt="Friend Requests" />
</p>

---

## 🏗️ Technical Challenges

- **Full-Stack Monorepo Architecture:** Coordinating 4 Dart workspace packages (Flutter app, Flutter Admin, Serverpod server, and shared client) with strict type safety and clean feature boundaries.
- **Deep Linking & Web Redirects:** Implementing custom Serverpod web routes that serve dynamic OpenGraph metadata for shared pools and route users seamlessly to iOS/Android stores.
- **Cross-Platform Auth & Push:** Aligning Apple Sign-In callbacks, Google Sign-In, and Firebase Messaging (including iOS Swift Package Manager compatibility) across production store builds.
- **Live Remote Configuration:** Building a tabbed admin configuration system persisted on the server so app behavior and version guards can be updated without shipping a new store binary.

---

## 📅 Timeline

- **03/2026:** Full-stack architecture kickoff (Flutter + Serverpod)
- **2026:** Store launches on iOS App Store & Google Play (`v1.3.x` → `v1.4.0+26`)
