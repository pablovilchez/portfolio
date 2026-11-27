<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../webserv.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Webserv

**Servidor Web HTTP/1.1 Programado desde Cero en C++ (Currículum 42)**

![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-C++_%7C_Unix_Sockets_%7C_HTTP%2F1.1-00599C?style=for-the-badge)

- **Tipo:** Servidor Web HTTP / Programación de Sistemas
- **Tecnologías:** C++, Unix Sockets, I/O No Bloqueante (`poll`), CGI, Makefile
- **Estado:** Completado

---

## 📖 Descripción

**Webserv** es un servidor web **HTTP/1.1** completamente funcional desarrollado desde cero en **C++** como parte del currículum de 42. Gestiona múltiples conexiones concurrentes sin bloqueo, sirve contenido estático y dinámico mediante CGI y soporta un archivo de configuración inspirado en Nginx.

---

## ✨ Funcionalidades Principales

- **🖥️ Cumplimiento HTTP/1.1:** Parseo de peticiones, transferencia *chunked*, generación de respuestas y conexiones persistentes.
- **⚡ I/O No Bloqueante:** Bucle de eventos monohilo con `poll()` para multiplexar múltiples sockets de clientes de forma eficiente.
- **📝 Soporte CGI:** Ejecución de scripts dinámicos con gestión segura de procesos hijo y pipes.
- **🗂️ Parser de Configuración Propio:** Bloques de servidor estilo Nginx, rutas, redirecciones y páginas de error personalizadas.
- **🛠️ Manejo Robusto de Errores:** Gestión resiliente de peticiones malformadas, timeouts y desconexiones.

---

## 🖼️ Capturas de Pantalla

![Webserv Banner](../../assets/webserv/webserv_01.png)

---

## 🏗️ Retos Técnicos

- Implementar un parser HTTP/1.1 y máquina de estados conforme al estándar desde cero en C++98.
- Gestionar lecturas y escrituras no bloqueantes concurrentes sin bloqueos ni fugas de memoria.
- Controlar procesos CGI, descriptores de archivo y timeouts de forma segura en Unix.

---

## 📅 Cronología

- **02/2024 – 04/2024:** Desarrollado y evaluado en 42 Málaga
