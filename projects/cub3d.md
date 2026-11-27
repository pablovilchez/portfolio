<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/cub3d.md">🇪🇸 Español</a>
</div>

# Cub3D

**Minimalistic 3D Raycasting Engine in C (42 Curriculum)**

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-C_%7C_Raycasting_%7C_MiniLibX-A8B9CC?style=for-the-badge)

- **Type:** 3D Graphics / Game Engine
- **Technologies:** C, Raycasting (DDA), MiniLibX, Linear Algebra, Makefile
- **Status:** Completed

---

## 📖 Overview

**Cub3D** is a 3D raycasting engine built from scratch in **C**, inspired by the classic *Wolfenstein 3D*. Developed as part of the 42 curriculum, it demonstrates low-level graphics rendering, trigonometry/linear algebra, strict memory management, and Unix event handling using MiniLibX.

---

## ✨ Key Features

- **🖼️ Real-Time Raycasting Engine:** Renders a first-person 3D perspective from a 2D tile map using the DDA algorithm.
- **🎨 Wall Texture Mapping:** Directional textures mapped dynamically onto rendered wall slices.
- **🎮 Smooth Player Controls:** Real-time movement, strafing, camera rotation, and wall collision detection.
- **🗺️ Custom Map Parser:** Parses and validates `.cub` level definitions, colors, and texture paths.

---

## 🖼️ Screenshots

![Cub3D Gameplay](../assets/cub3d/cub3d_01.gif)

---

## 🏗️ Technical Challenges

- Implementing raycasting math and perspective correction from scratch in C without a game engine.
- Optimizing pixel-buffer rendering and strict manual memory management to guarantee zero leaks.
- Validating arbitrary 2D maps for closed boundaries and edge cases.

---

## 📅 Timeline

- **01/2024 – 02/2024:** Developed & evaluated at 42 Málaga
