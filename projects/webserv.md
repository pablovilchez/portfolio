<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/webserv.md">🇪🇸 Español</a>
</div>

# Webserv

**HTTP/1.1 Web Server Built from Scratch in C++ (42 Curriculum)**

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-C++_%7C_Unix_Sockets_%7C_HTTP%2F1.1-00599C?style=for-the-badge)

- **Type:** HTTP Web Server / Systems Programming
- **Technologies:** C++, Unix Sockets, Non-blocking I/O (`poll`), CGI, Makefile
- **Status:** Completed

---

## 📖 Overview

**Webserv** is a fully functional **HTTP/1.1 web server** written from scratch in **C++** as part of the 42 curriculum. Designed to handle concurrent client connections without blocking, it serves static files, executes dynamic content via CGI, and supports an Nginx-inspired configuration file format.

---

## ✨ Key Features

- **🖥️ HTTP/1.1 Protocol Compliance:** Request parsing, chunked transfer handling, response generation, and persistent connections.
- **⚡ Non-Blocking I/O:** Single-threaded event loop powered by `poll()` to multiplex multiple simultaneous client sockets efficiently.
- **📝 CGI Execution:** Dynamic content generation through Common Gateway Interface scripts with safe child process management.
- **🗂️ Custom Configuration Parser:** Nginx-style server blocks, routes, redirections, and custom error pages.
- **🛠️ Robust Error Handling:** Resilient management of malformed requests, timeouts, and socket disconnections.

---

## 🖼️ Screenshots

![Webserv Banner](../assets/webserv/webserv_01.png)

---

## 🏗️ Technical Challenges

- Implementing a compliant HTTP/1.1 parser and state machine from scratch in C++98.
- Managing concurrent non-blocking reads/writes cleanly without deadlocks or memory leaks.
- Handling CGI child processes, pipes, and timeouts safely on Unix systems.

---

## 📅 Timeline

- **02/2024 – 04/2024:** Developed & evaluated at 42 Málaga
