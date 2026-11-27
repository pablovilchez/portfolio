<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../transcendence.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Transcendence

**Plataforma Web Multijugador de Pong en Tiempo Real (Proyecto Final del Common Core de 42)**

![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Python_%7C_Django_%7C_JavaScript_%7C_Solidity_%7C_Docker-092E20?style=for-the-badge)

- **Tipo:** Aplicación Web Full-Stack
- **Tecnologías:** Python, Django, JavaScript, HTML5/CSS3, PostgreSQL, WebSockets, Solidity (Blockchain), Docker y Docker Compose, 42 OAuth2, JWT
- **Estado:** Completado

---

## 📖 Descripción

**Transcendence** es el proyecto final del **Common Core de 42**. Consiste en una plataforma web full-stack contenerizada para disputar partidas multijugador de Pong en tiempo real, organizar torneos, chatear y consultar estadísticas e historial de partidas.

Desarrollado con **Python / Django** en el backend, **JavaScript vanilla** en el frontend, **WebSockets** para la sincronización de partidas y chat, **PostgreSQL** para persistencia relacional y contratos inteligentes en **Solidity** para registrar resultados de torneos de forma inmutable.

---

## ✨ Funcionalidades Principales

- **🕹️ Pong Multijugador en Tiempo Real:** Partidas fluidas en navegador sincronizadas mediante WebSockets, incluyendo sistema de torneos.
- **⛓️ Puntuaciones en Blockchain:** Integración de contratos en Solidity para almacenar de forma inmutable los resultados de los torneos.
- **🔒 Autenticación y Seguridad:** Registro seguro, inicio de sesión con 42 OAuth2, gestión de sesiones/JWT y soporte de 2FA.
- **💬 Chat en Vivo y Funciones Sociales:** Mensajería en tiempo real, invitaciones a partida, lista de amigos y estado de conexión.
- **🏆 Rankings e Historial:** Perfiles persistentes, estadísticas de victorias/derrotas y clasificaciones en PostgreSQL.
- **🐳 Despliegue Contenerizado:** Entorno reproducible multiservicio orquestado con Docker y Docker Compose.

---

## 🖼️ Capturas de Pantalla

![Transcendence Banner](../../assets/transcendence/transcendence_01.png)

---

## 🏗️ Retos Técnicos

- Sincronización de físicas de juego y controles en tiempo real con baja latencia sobre WebSockets.
- Integración limpia de contratos Solidity dentro de un stack Django + Docker.
- Construcción de una experiencia SPA fluida en JavaScript puro sin frameworks frontend.
- Orquestación segura de múltiples contenedores, HTTPS/TLS y buenas prácticas de seguridad web.

---

## 📅 Cronología

- **04/2024:** Inicio del desarrollo
- **10/2024:** Completado y evaluado en 42 Málaga
