<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../mi-fortitu.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Mi Fortitú

**El Ecosistema Móvil Full-Stack para Estudiantes de la Red 42**

![Estado](https://img.shields.io/badge/Estado-Publicada_(v2.3.0)-brightgreen?style=for-the-badge)
![Estudio](https://img.shields.io/badge/Publicado_por-Mysticode-152c3a?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_%7C_Serverpod_4_%7C_PostgreSQL-02569B?style=for-the-badge)

[![Descargar en App Store](https://img.shields.io/badge/Descargar_en-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6774077078)
[![Disponible en Google Play](https://img.shields.io/badge/Disponible_en-Google_Play-01875F?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.mysticodeapps.mi_fortitu)

- **Tipo:** App Móvil Full-Stack + Backoffice Web
- **Estudio:** [Mysticode](https://pablovilchez.github.io/mysticode/)
- **Tecnologías:** Flutter, Dart, Serverpod 4, PostgreSQL, Redis, BLoC/Cubit, GoRouter, GetIt, 42 OAuth2, Clean Architecture
- **Plataformas:** iOS y Android
- **Estado:** Publicada en producción (`v2.3.0+32`)

---

## 📖 Descripción

**Mi Fortitú** es una plataforma móvil full-stack creada específicamente para los estudiantes de la **red 42**. Nació como proyecto de especialización en Flutter apoyado en Supabase y evolucionó hasta convertirse en un ecosistema **100% Dart Full-Stack** con **Serverpod 4**, compartiendo modelos tipados entre cliente y servidor, endpoints propios, control de acceso por roles y un backoffice web para gestionar campus, clubes y funciones de comunidad.

La aplicación se conecta de forma segura tanto a la **API oficial de la Intranet de 42** como a su propio servidor, ofreciendo una experiencia nativa, rápida y *dark-mode first* para el día a día en el campus.

---

## ✨ Funcionalidades Principales

- **🔐 Autenticación Oficial 42 OAuth2:** Inicio de sesión fluido con la Intra de 42, gestión segura de tokens y enfoque *device-first* para proteger los datos académicos.
- **📊 Dashboard Académico:** Vista instantánea de nivel, progreso de XP, Wallet (₳), puntos de evaluación, cursus activo e historial de proyectos.
- **🗺️ Mapas 2D de Clústeres en Vivo:** Mapas interactivos del campus para ver estudiantes conectados y su puesto exacto.
- **👥 Amigos y Localizador de Compañeros:** Lista de amigos persistida en servidor (`UserFriend`) para localizar rápidamente a compañeros en el campus o en el mismo proyecto.
- **📅 Eventos y Slots de Evaluación:** Consulta e inscripción a eventos del campus y gestión de slots de evaluación desde el móvil.
- **🎭 Clubes y Minijuegos:** Creación y gestión de clubes estudiantiles, juegos creados por alumnos y módulo de gamificación en desarrollo (*Incubator / Titu*).
- **🛠️ Backoffice Web de Administración:** Panel para gestionar mapas de clústeres, alias de dominio, feedbacks, clubes y juegos.
- **🌍 Multi-idioma:** Localizada en español, inglés y francés.

---

## ⚙️ Arquitectura y Backend

- **Stack 100% Dart:** Protocolo compartido y cliente tipado generado entre la app Flutter (`mi_fortitu_flutter`) y el servidor Serverpod 4 (`mi_fortitu_server`).
- **Clean Architecture:** Separación clara de capas Data, Domain y Presentation con BLoC/Cubit, `go_router` e inyección de dependencias con `get_it`.
- **PostgreSQL y Redis:** Base de datos relacional para funciones sociales, clubes, mapas y feedback, junto con caché en Redis.
- **Control de Acceso por Roles:** Permisos diferenciados para estudiantes, testers, staff de campus y administradores.

---

## 🖼️ Capturas de Pantalla

<p align="center">
  <img src="../../assets/mi_fortitu/dashboard.png" width="22%" alt="Dashboard" />
  <img src="../../assets/mi_fortitu/dashboard_2.png" width="22%" alt="Dashboard Extendido" />
  <img src="../../assets/mi_fortitu/clusters.png" width="22%" alt="Mapa de Clústeres" />
  <img src="../../assets/mi_fortitu/calendar.png" width="22%" alt="Calendario" />
</p>
<p align="center">
  <img src="../../assets/mi_fortitu/slots.png" width="22%" alt="Slots de Evaluación" />
  <img src="../../assets/mi_fortitu/friends.png" width="22%" alt="Amigos" />
  <img src="../../assets/mi_fortitu/event.png" width="22%" alt="Detalle de Evento" />
  <img src="../../assets/mi_fortitu/profile.png" width="22%" alt="Perfil de Estudiante" />
</p>

---

## 🏗️ Retos Técnicos

- **Migración Full-Stack (Supabase → Serverpod 4):** Diseño de esquemas relacionales, endpoints propios, refresco de tokens y migración de datos locales a servidor sin interrumpir a los usuarios activos.
- **Autenticación Dual y Límites de la API de 42:** Orquestar sesiones de Serverpod junto al ciclo de vida OAuth2 de 42 con caché inteligente para llamadas pesadas de campus.
- **Mapeo Multi-Campus:** Sistema flexible de coordenadas y backoffice para que distintos campus de 42 puedan mantener sus planos actualizados.
- **Publicación Multiplataforma:** Gestión de releases en App Store y Google Play, control de actualización obligatoria, deep links (`app_links`) y privacidad.

---

## 📅 Cronología

- **12/2024:** Concepto y desarrollo inicial en Flutter
- **07/2025:** Primera beta cerrada (edición BaaS)
- **03/2026:** Migración full-stack a Serverpod
- **11/2026:** Versión `v2.3.0` en producción (iOS y Android) con backoffice web, clubes y amigos en servidor
