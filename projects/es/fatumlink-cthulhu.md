<div align="right">
  <a href="../../README.es.md">← Volver al Portfolio</a> · <a href="../fatumlink-cthulhu.md">🇬🇧 English</a> | <b>🇪🇸 Español</b>
</div>

# FatumLink Cthulhu

**Aplicación de Escritorio Multiplataforma para Dirigir Partidas de *La Llamada de Cthulhu***

![Estado](https://img.shields.io/badge/Estado-En_Desarrollo_Activo-orange?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Plataforma-macOS_%7C_Windows_%7C_Linux-333333?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_Desktop_%7C_Drift_SQLite_%7C_BLoC-02569B?style=for-the-badge)

- **Tipo:** Aplicación de Escritorio Multiplataforma
- **Tecnologías:** Flutter Desktop, Dart, BLoC, Drift (SQLite), GoRouter, GetIt, fpdart, YAML, Localización (`intl`)
- **Plataformas:** macOS, Windows, Linux
- **Estado:** En desarrollo activo

---

## 📖 Descripción

**FatumLink Cthulhu** es una herramienta de escritorio diseñada para Guardianes que dirigen campañas de rol de *La Llamada de Cthulhu*. Centraliza todo lo necesario antes y durante una sesión en mesa —campañas, localizaciones, pistas, eventos, investigadores, PNJs, criaturas, objetos, vehículos, guía de reglas y lanzador de dados— en un espacio de trabajo rápido pensado para ordenador.

Funciona 100% offline sobre una base de datos local **Drift (SQLite)** y permite importar aventuras estructuradas en formato **YAML** (incluyendo una aventura integrada, *El Último Pasaje*).

---

## ✨ Funcionalidades Principales

- **🎲 Mesa de Juego en Vivo:** Panel unificado para dirigir partidas activas y actualizar vida, cordura, puntos de magia e inventario de los investigadores en tiempo real.
- **🗺️ Campañas, Localizaciones y Pistas:** Organización por campañas y localizaciones con checklists interactivos de pistas y eventos (incluyendo notas secretas para el Guardián).
- **📚 Compendio Completo:** Gestión centralizada de investigadores, jugadores, PNJs, criaturas de los Mitos, objetos, contenedores y vehículos.
- **🧠 Cálculo Automático de Estadísticas:** Cálculo dinámico de atributos derivados (esquivar, movimiento, bonificación al daño, complexión) y habilidades interdependientes.
- **📥 Importador de Aventuras YAML:** Importación de campañas completas, plantillas, reglas y entidades desde archivos YAML estructurados.
- **🎯 Lanzador de Dados y Guía de Reglas:** Tiradas integradas y documentación de referencia en Markdown consultable sin salir de la app.
- **💾 Persistencia Local (Drift / SQLite):** Almacenamiento rápido y fiable con migraciones versionadas de esquema (`v4`).
- **🌐 Soporte Multi-idioma:** Interfaz preparada para localización con Flutter `l10n`.

---

## 🖼️ Capturas de Pantalla

<p align="center">
  <img src="../../assets/fatumlink_cthulhu/menu.jpg" width="48%" alt="Menú Principal" />
  <img src="../../assets/fatumlink_cthulhu/campaigns.jpg" width="48%" alt="Listado de Campañas" />
</p>
<p align="center">
  <img src="../../assets/fatumlink_cthulhu/game_table.jpg" width="48%" alt="Mesa de Juego" />
  <img src="../../assets/fatumlink_cthulhu/compendium.jpg" width="48%" alt="Compendio" />
</p>
<p align="center">
  <img src="../../assets/fatumlink_cthulhu/investigator.jpg" width="48%" alt="Ficha de Investigador" />
  <img src="../../assets/fatumlink_cthulhu/player.jpg" width="48%" alt="Gestión de Jugadores" />
</p>
<p align="center">
  <img src="../../assets/fatumlink_cthulhu/dice.jpg" width="48%" alt="Lanzador de Dados" />
  <img src="../../assets/fatumlink_cthulhu/guide.jpg" width="48%" alt="Guía de Reglas" />
</p>
<p align="center">
  <img src="../../assets/fatumlink_cthulhu/import_game.jpg" width="60%" alt="Importar Partida" />
</p>

---

## 🏗️ Retos Técnicos

- **Modelado de Dominio Complejo:** Diseño de un esquema relacional en SQLite/Drift (actualmente v4) que relaciona campañas, localizaciones, pistas, investigadores, contenedores anidados y plantillas.
- **UX de Escritorio en Flutter:** Adaptación a ergonomía desktop —gestión de ventana (`window_manager`), menús contextuales, scroll controllers dedicados y vistas multipanel fluidas en partida.
- **Arquitectura Modular y Manejo Funcional de Errores:** Combinación de Clean Architecture, `fpdart`, `get_it` y BLoCs por feature para mantener escalable un reglamento extenso.
- **Pipeline de Contenido Estructurado:** Parser/importador YAML para cargar aventuras, reglas y entidades de forma declarativa.

---

## 📅 Cronología

- **06/2025:** Inicio del proyecto y arquitectura base
- **11/2026:** Esquema v4 — Campañas, localizaciones desacopladas, checklists de pistas/eventos y aventura integrada
