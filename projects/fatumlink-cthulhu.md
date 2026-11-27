<div align="right">
  <a href="../README.md">← Back to Portfolio</a> · <b>🇬🇧 English</b> | <a href="./es/fatumlink-cthulhu.md">🇪🇸 Español</a>
</div>

# FatumLink Cthulhu

**Cross-Platform Desktop Director for *Call of Cthulhu* Tabletop RPG Sessions**

![Status](https://img.shields.io/badge/Status-In_Active_Development-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-macOS_%7C_Windows_%7C_Linux-333333?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Flutter_Desktop_%7C_Drift_SQLite_%7C_BLoC-02569B?style=for-the-badge)

- **Type:** Cross-Platform Desktop Application
- **Technologies:** Flutter Desktop, Dart, BLoC, Drift (SQLite), GoRouter, GetIt, fpdart, YAML, Localization (`intl`)
- **Platforms:** macOS, Windows, Linux
- **Status:** Active Development

---

## 📖 Overview

**FatumLink Cthulhu** is a desktop tool designed for Game Masters (Keepers) directing *Call of Cthulhu* role-playing campaigns. It centralizes everything needed before and during a live tabletop session—campaigns, locations, clues, events, investigators, NPCs, creatures, items, vehicles, rules reference, and dice rolling—in a fast, keyboard- and mouse-friendly desktop workspace.

The application runs completely offline with a structured **Drift (SQLite)** local database and supports importing structured adventures from **YAML** files (including a bundled adventure, *El Último Pasaje*).

---

## ✨ Key Features

- **🎲 Live Game Session Table:** Manage active campaigns and sessions from a unified dashboard, tracking investigators' health, sanity, magic points, and inventory in real time.
- **🗺️ Campaigns, Locations & Clue Checklists:** Organize adventures into campaigns and locations with interactive clue and event checklists (including secret Keeper notes).
- **📚 Complete Compendium:** Centralized database for investigators, players, NPCs, Mythos creatures, items, containers, and vehicles.
- **🧠 Smart Derived Stats:** Automatic calculation of derived attributes (dodge, movement, damage bonus, build) and interdependent skills.
- **📥 YAML Adventure Importer:** Import and bundle full adventures, templates, rules, and entities from structured YAML definitions.
- **🎯 Integrated Dice Roller & Rules Guide:** Built-in dice roller and searchable Markdown rules/reference documentation directly inside the app.
- **💾 Local-First Persistence (Drift / SQLite):** Fast, reliable local storage with versioned schema migrations (`v4`).
- **🌐 Multi-Language Support:** Built-in localization via Flutter `l10n`.

---

## 🖼️ Screenshots

<p align="center">
  <img src="../assets/fatumlink_cthulhu/menu.jpg" width="48%" alt="Main Menu" />
  <img src="../assets/fatumlink_cthulhu/campaigns.jpg" width="48%" alt="Campaigns List" />
</p>
<p align="center">
  <img src="../assets/fatumlink_cthulhu/game_table.jpg" width="48%" alt="Live Game Table" />
  <img src="../assets/fatumlink_cthulhu/compendium.jpg" width="48%" alt="Compendium" />
</p>
<p align="center">
  <img src="../assets/fatumlink_cthulhu/investigator.jpg" width="48%" alt="Investigator Sheet" />
  <img src="../assets/fatumlink_cthulhu/player.jpg" width="48%" alt="Player Management" />
</p>
<p align="center">
  <img src="../assets/fatumlink_cthulhu/dice.jpg" width="48%" alt="Dice Roller" />
  <img src="../assets/fatumlink_cthulhu/guide.jpg" width="48%" alt="Rules Guide" />
</p>
<p align="center">
  <img src="../assets/fatumlink_cthulhu/import_game.jpg" width="60%" alt="Adventure Importer" />
</p>

---

## 🏗️ Technical Challenges

- **Complex Domain Modeling:** Designing a relational SQLite/Drift schema (currently v4) that cleanly connects campaigns, locations, clues, investigators, nested item containers, and templates.
- **Desktop-First UX in Flutter:** Adapting Flutter for desktop ergonomics—custom window management (`window_manager`), context menus, dedicated scroll controllers, and dense multi-panel layouts that remain responsive during live gameplay.
- **Functional Error Handling & Modular Architecture:** Combining Clean Architecture, `fpdart`, `get_it`, and feature-based BLoCs to keep a large RPG ruleset maintainable.
- **Structured Content Pipeline:** Building a YAML parser/importer for adventures, rules, and entity templates so new campaigns can be authored and loaded cleanly.

---

## 📅 Timeline

- **06/2025:** Project kickoff & core architecture
- **11/2026:** Schema v4 — Campaigns, decoupled locations, clue/event checklists, and bundled adventure support
