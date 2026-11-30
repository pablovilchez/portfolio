<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../join-the-pool.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Join the Pool

**Regalos Grupales y Botes Compartidos — *«¡Los mejores regalos, entre todos!»***

![Estado](https://img.shields.io/badge/Estado-Publicada_(v1.4.0)-brightgreen?style=for-the-badge)
![Rol](https://img.shields.io/badge/Rol-Desarrollador_Full--Stack-blue?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_%7C_Serverpod_4_%7C_Firebase-02569B?style=for-the-badge)

[![Descargar en App Store](https://img.shields.io/badge/Descargar_en-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/join-the-pool/id6768427551)
[![Disponible en Google Play](https://img.shields.io/badge/Disponible_en-Google_Play-01875F?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=app.jointhepool.pool)
[![Web](https://img.shields.io/badge/Web-jointhepool.app-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://jointhepool.app)

- **Tipo:** App Móvil Full-Stack + Panel Admin en Flutter
- **Rol:** Desarrollador Full-Stack Flutter & Serverpod *(producto externo — no pertenece a Mysticode)*
- **Tecnologías:** Flutter, Dart, Serverpod 4, PostgreSQL, Firebase Cloud Messaging, Apple & Google Sign-In, WebSockets, BLoC, GoRouter, GetIt, Freezed, fpdart, Shorebird
- **Plataformas:** iOS, Android y Panel Admin Web/Desktop
- **Estado:** Publicada en producción (`v1.4.0+26`)

---

## 📖 Descripción

**Join the Pool** es una plataforma social móvil pensada para organizar regalos grupales y botes compartidos sin fricción. Permite crear pools para regalos, viajes o experiencias, invitar amigos mediante enlaces profundos, aportar conjuntamente, seguir el progreso en tiempo real y recibir avisos mediante notificaciones push.

Está diseñada como un **monorepo en Dart** compuesto por la app móvil (`pool_fullstack_flutter`), un panel de administración propio (`pool_fullstack_admin`), el cliente tipado compartido y el servidor en **Serverpod 4** (`pool_fullstack_server`).

---

## ✨ Funcionalidades Principales

- **🎁 Pools Colectivos y Drops:** Creación de botes públicos o privados con objetivo, imágenes, historial de participaciones y seguimiento compartido.
- **💳 Pagos y Aportaciones:** Flujo integrado de pagos y gestión de contribuciones entre participantes.
- **👥 Feed Social y Amistades:** Solicitudes de amistad, actividad social, historial de pools en los que participas y silenciamiento selectivo por amigo.
- **🔔 Tiempo Real y Push Notifications:** Firebase Cloud Messaging (iOS y Android) combinado con WebSockets para actualizaciones instantáneas.
- **🔗 Deep Links Universales y Redirección Inteligente:** Enlaces compartibles (`https://jointhepool.app/pool/:id`) con previsualización OpenGraph generada desde el servidor y redirección automática a App Store o Google Play si la app no está instalada.
- **🔐 Autenticación Multi-Proveedor:** Email/contraseña con verificación, Sign in with Apple y Google Sign-In mediante Serverpod Auth IDP.
- **🛠️ Panel Admin Dedicado:** Aplicación Flutter independiente (`pool_fullstack_admin`) para configuración remota en caliente, feature flags, moderación y gestión de medios.
- **⚡ Actualizaciones OTA:** Integración de **Shorebird** para desplegar correcciones instantáneas sin esperar revisión de tiendas.

---

## 🖼️ Capturas de Pantalla

<p align="center">
  <img src="../../assets/join_the_pool/dashboard.jpg" width="28%" alt="Dashboard" />
  <img src="../../assets/join_the_pool/pool_screen.jpg" width="28%" alt="Detalle del Pool" />
  <img src="../../assets/join_the_pool/want_screen.jpg" width="28%" alt="Lista de Deseos" />
</p>
<p align="center">
  <img src="../../assets/join_the_pool/calendar.jpg" width="28%" alt="Calendario" />
  <img src="../../assets/join_the_pool/friend_profile.jpg" width="28%" alt="Perfil de Amigo" />
  <img src="../../assets/join_the_pool/requests.jpg" width="28%" alt="Solicitudes" />
</p>

---

## 🏗️ Retos Técnicos

- **Arquitectura Monorepo Full-Stack:** Coordinar 4 paquetes en Dart workspace (app Flutter, panel Admin, servidor Serverpod y cliente compartido) con tipado estricto.
- **Deep Links y Fallback Web:** Rutas web en Serverpod que sirven metadatos OpenGraph dinámicos para cada pool compartido y redirigen según el dispositivo.
- **Auth y Push Multiplataforma:** Integración de Apple Sign-In, Google Sign-In y Firebase Messaging (incluyendo compatibilidad con Swift Package Manager en iOS) en builds de producción.
- **Configuración Remota en Caliente:** Sistema de configuración persistido en servidor desde el panel admin para controlar versiones y funcionalidades en tiempo real.

---

## 📅 Cronología

- **03/2026:** Arranque de la arquitectura full-stack (Flutter + Serverpod)
- **2026:** Publicación en App Store y Google Play (`v1.3.x` → `v1.4.0+26`)
