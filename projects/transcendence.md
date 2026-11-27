<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/transcendence.md">🇪🇸 Español</a>
</div>

# Transcendence

**Real-Time Multiplayer Pong Web Platform (42 Common Core Capstone)**

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Python_%7C_Django_%7C_JavaScript_%7C_Solidity_%7C_Docker-092E20?style=for-the-badge)

- **Type:** Full-Stack Web Application
- **Technologies:** Python, Django, JavaScript, HTML5/CSS3, PostgreSQL, WebSockets, Solidity (Blockchain), Docker & Docker Compose, 42 OAuth2, JWT
- **Status:** Completed

---

## 📖 Overview

**Transcendence** is the final capstone project of the **42 Common Core**. It is a containerized full-stack web application built for real-time multiplayer Pong battles, tournaments, live chat, and player statistics.

Developed with **Python / Django** on the backend, **vanilla JavaScript** on the frontend, **WebSockets** for real-time game state and chat, **PostgreSQL** for relational persistence, and **Solidity** smart contracts for immutable tournament score recording.

---

## ✨ Key Features

- **🕹️ Real-Time Multiplayer Pong:** Smooth browser-based gameplay synchronized over WebSockets, including tournament brackets.
- **⛓️ Blockchain Tournament Scores:** Solidity smart contract integration to record tournament results immutably.
- **🔒 Authentication & Security:** Secure user registration, 42 OAuth2 login, JWT/session management, and 2FA support.
- **💬 Live Chat & Social:** Real-time messaging, game invitations, friend lists, and online presence.
- **🏆 Match History & Rankings:** Persistent player profiles, win/loss stats, and leaderboards backed by PostgreSQL.
- **🐳 Containerized Deployment:** Reproducible multi-container setup orchestrated with Docker and Docker Compose.

---

## 🖼️ Screenshots

![Transcendence Banner](../assets/transcendence/transcendence_01.png)

---

## 🏗️ Technical Challenges

- Synchronizing real-time Pong physics and player inputs with low latency over WebSockets.
- Integrating a Solidity smart contract workflow cleanly into a Django + Docker stack.
- Designing a responsive Single-Page Application experience in vanilla JavaScript without frontend frameworks.
- Coordinating multi-service container networking, HTTPS/TLS, and security best practices.

---

## 📅 Timeline

- **04/2024:** Development started
- **10/2024:** Completed & evaluated at 42 Málaga
