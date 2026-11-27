<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../cub3d.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# Cub3D

**Motor Minimalista de Raycasting 3D en C (Currículum 42)**

![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-C_%7C_Raycasting_%7C_MiniLibX-A8B9CC?style=for-the-badge)

- **Tipo:** Gráficos 3D / Motor de Juego
- **Tecnologías:** C, Raycasting (DDA), MiniLibX, Álgebra Lineal, Makefile
- **Estado:** Completado

---

## 📖 Descripción

**Cub3D** es un motor gráfico de raycasting 3D construido desde cero en **C**, inspirado en el clásico *Wolfenstein 3D*. Desarrollado dentro del currículum de 42, pone a prueba el renderizado gráfico a bajo nivel, la trigonometría, la gestión estricta de memoria y el manejo de eventos en Unix mediante MiniLibX.

---

## ✨ Funcionalidades Principales

- **🖼️ Motor de Raycasting en Tiempo Real:** Renderizado en primera persona a partir de un mapa 2D usando el algoritmo DDA.
- **🎨 Mapeado de Texturas:** Texturas direccionales proyectadas dinámicamente sobre cada columna de pared.
- **🎮 Controles Fluidos:** Desplazamiento, movimiento lateral, rotación de cámara y detección de colisiones.
- **🗺️ Parser de Mapas Personalizado:** Lectura y validación de archivos `.cub`, colores y rutas de texturas.

---

## 🖼️ Capturas de Pantalla

![Cub3D Gameplay](../../assets/cub3d/cub3d_01.gif)

---

## 🏗️ Retos Técnicos

- Implementar las matemáticas de raycasting y corrección de perspectiva desde cero en C sin motor externo.
- Optimizar el renderizado en buffer de píxeles con gestión manual de memoria libre de fugas.
- Validar mapas 2D arbitrarios para garantizar recintos cerrados y casos límite.

---

## 📅 Cronología

- **01/2024 – 02/2024:** Desarrollado y evaluado en 42 Málaga
