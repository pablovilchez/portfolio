<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/inception.md">🇪🇸 Español</a>
</div>

# Inception

**Containerized Multi-Service Infrastructure from Scratch (42 Curriculum)**

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Docker_%7C_Nginx_%7C_MariaDB_%7C_Bash-2496ED?style=for-the-badge)

- **Type:** Containerization & DevOps
- **Technologies:** Docker, Docker Compose, Nginx (TLS), MariaDB, WordPress (PHP-FPM), Redis, Bash, Makefile, Linux Networking
- **Status:** Completed

---

## 📖 Overview

**Inception** is a system administration and DevOps project from the 42 curriculum focused on building a complete, isolated multi-container web infrastructure from scratch—writing custom `Dockerfile`s without relying on pre-built application images.

---

## ✨ Key Features

- **🐳 Custom Docker Images:** Every service (Nginx, WordPress + PHP-FPM, MariaDB, Redis) built from base Debian/Alpine images via custom Dockerfiles.
- **🔒 HTTPS & Reverse Proxy:** Nginx configured as the sole TLS v1.2/v1.3 entry point into the container network.
- **🔗 Isolated Networking & Volumes:** Dedicated Docker bridge network and persistent host volumes for database and website data.
- **🛠️ Automated Orchestration:** Reproducible build, startup, and teardown workflows via `Makefile`, `docker-compose.yml`, and Bash initialization scripts.

---

## 🖼️ Screenshots

![Inception Banner](../assets/inception/inception_01.png)

---

## 🏗️ Technical Challenges

- Building every service image cleanly from scratch while adhering to PID 1 and container lifecycle best practices.
- Coordinating startup dependencies, database initialization, and persistent volumes across container restarts.
- Securing inter-container communication and TLS termination.

---

## 📅 Timeline

- **04/2024 – 05/2024:** Developed & evaluated at 42 Málaga
