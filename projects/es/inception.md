<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../inception.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Inception

**Infraestructura Multiservicio en Contenedores desde Cero (Currículum 42)**

![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Docker_%7C_Nginx_%7C_MariaDB_%7C_Bash-2496ED?style=for-the-badge)

- **Tipo:** Contenedores y DevOps
- **Tecnologías:** Docker, Docker Compose, Nginx (TLS), MariaDB, WordPress (PHP-FPM), Redis, Bash, Makefile, Redes Linux
- **Estado:** Completado

---

## 📖 Descripción

**Inception** es un proyecto de administración de sistemas y DevOps del currículum de 42 enfocado en desplegar una infraestructura web multiservicio aislada completamente desde cero, escribiendo `Dockerfile` propios sin depender de imágenes preconstruidas de aplicación.

---

## ✨ Funcionalidades Principales

- **🐳 Imágenes Docker Propias:** Cada servicio (Nginx, WordPress + PHP-FPM, MariaDB, Redis) construido desde imágenes base Debian/Alpine mediante Dockerfiles propios.
- **🔒 HTTPS y Proxy Inverso:** Nginx configurado como único punto de entrada con TLS v1.2/v1.3 hacia la red interna de contenedores.
- **🔗 Red Aislada y Volúmenes Persistentes:** Red bridge dedicada y volúmenes persistentes para base de datos y archivos web.
- **🛠️ Orquestación Automatizada:** Despliegue reproducible mediante `Makefile`, `docker-compose.yml` y scripts de inicialización en Bash.

---

## 🖼️ Capturas de Pantalla

![Inception Banner](../../assets/inception/inception_01.png)

---

## 🏗️ Retos Técnicos

- Construir cada imagen de servicio desde cero respetando buenas prácticas de PID 1 y ciclo de vida de contenedores.
- Coordinar dependencias de arranque, inicialización de base de datos y persistencia entre reinicios.
- Asegurar el aislamiento de red y la terminación TLS.

---

## 📅 Cronología

- **04/2024 – 05/2024:** Desarrollado y evaluado en 42 Málaga
