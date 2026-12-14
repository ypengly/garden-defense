# 🌻 Garden Defense

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Canvas 2D](https://img.shields.io/badge/Canvas-2D-22C55E?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No Build](https://img.shields.io/badge/No-Build_Step-4CAF50?style=for-the-badge)
![100 Levels](https://img.shields.io/badge/Levels-100-FFB454?style=for-the-badge)
![10 Worlds](https://img.shields.io/badge/Worlds-10-8B5CF6?style=for-the-badge)
![3 Modes](https://img.shields.io/badge/Modes-3-0EA5E9?style=for-the-badge)
![Save](https://img.shields.io/badge/Save-LocalStorage-FFA500?style=for-the-badge)

**A lane-based tower defense game.**

*Defend the garden across 100 levels in 10 worlds.*

[🚀 Run](#-run) • [🎮 Controls](#-controls) • [✨ Features](#-features) • [🏗️ Architecture](#️-architecture)

</div>

---

## 📖 Overview

**Garden Defense** is a **lane-based tower defense game**.

### Core Idea

> **Defend the garden. One lane at a time.**
>
> **100 levels across 10 worlds** — **bosses every 10th level, survival levels every 5th.**

### The Defense Loop

```mermaid
flowchart LR
    Sun["☀️ Tap the sun<br/>collect energy"] --> Card["🃏 Pick a card<br/>choose a plant"] --> Tile["🌱 Tap a tile<br/>place it"]
    Tile --> Wave["🌊 Enemy wave<br/>advances down the lane"]
    Wave --> Defend["🛡️ Plants defend<br/>fire at enemies"]
    Defend --> Clear{"Wave cleared?"}
    Clear -->|Yes| Next["➡️ Next wave<br/>or next level"]
    Clear -->|No| Wave
    Next --> Sun

    style Sun fill:#FFD700,color:#000
    style Card fill:#61DAFB,color:#000
    style Tile fill:#22C55E,color:#fff
    style Wave fill:#FF6B6B,color:#fff
    style Defend fill:#8B5CF6,color:#fff
    style Clear fill:#FFB454,color:#000
    style Next fill:#0f3460,color:#fff
```

---

## 🚀 Run

**Open `index.html`** in any modern browser.

> ✅ **No build step.**

---

## 🎮 Controls

<div align="center">

| Input | Action |
|:-----:|--------|
| **Tap / click the sun** | Collect energy |
| **Pick a card** | Choose a plant |
| **Tap a tile** | Place the plant |
| **Space / Esc** | Pause |

</div>

---

## ✨ Features

<div align="center">

| 🗺️ Adventure Mode | 👹 Bosses |
|:---:|:---:|
| **100 levels** across **10 worlds** | **Every 10th level** |
| **🛡️ Survival Levels** | **♾️ Endless Mode** |
| **Every 5th level** | **Procedural waves** |
| **🏗️ Sandbox Mode** | **💾 Persistent Progress** |
| **Build freely, test defenses** | **Stars, coins, and volume** saved to `LocalStorage` |

</div>

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire Game"]
        direction TB

        subgraph RENDER["🎨 Rendering"]
            Canvas["Canvas 2D<br/>lane · plants · enemies<br/>effects"]
        end

        subgraph GAME["⚙️ Game Logic"]
            Waves["Wave system<br/>enemy spawning"]
            Plants["Plant system<br/>placement · targeting"]
            Enemies["Enemy system<br/>lane movement · boss"]
            Sun["Sun / energy<br/>economy"]
        end

        subgraph MODES["🎮 Modes"]
            Adventure["Adventure<br/>100 levels · 10 worlds"]
            Endless["Endless"]
            Sandbox["Sandbox"]
        end

        subgraph UI["🖥️ UI"]
            HUD["HUD<br/>sun · wave · health"]
            Cards["Card picker"]
            Menus["Menus"]
        end

        subgraph INPUT["🎮 Input"]
            Click["Tap / click"]
            Keys["Space · Esc"]
        end

        subgraph PERSIST["💾 Save"]
            LS[("LocalStorage<br/>progress · stars<br/>coins · volume")]
        end
    end

    INPUT --> GAME
    MODES --> GAME
    GAME --> RENDER
    GAME --> UI
    GAME --> PERSIST

    style FILE fill:#1e293b,color:#fff
    style RENDER fill:#22C55E,color:#fff
    style GAME fill:#8B5CF6,color:#fff
    style MODES fill:#FFB454,color:#000
    style UI fill:#61DAFB,color:#000
    style INPUT fill:#FF6B6B,color:#fff
    style PERSIST fill:#FFA500,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero dependencies** | **The whole game is `index.html`** — **no build step, no bundler, no packages** |
| **🎮 Simple controls** | **Tap the sun → pick a card → tap a tile** — **no complex menus or drag-and-drop** |
| **🗺️ Content is structured** | **100 levels across 10 worlds** — **bosses every 10th, survival every 5th** |
| **🎨 Procedural visuals** | **Canvas 2D rendering** — **no image assets** |
| **💾 Local persistence** | **Progress, stars, coins, and volume** saved to `LocalStorage` |
| **♾️ Multiple modes** | **Adventure, Endless, Sandbox** — **different ways to play** |

</div>

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single-file, dependency-free HTML game
- [x] Canvas 2D rendering
- [x] Lane-based tower defense gameplay
- [x] **Adventure Mode** — 100 levels across 10 worlds
- [x] **Boss levels** every 10th level
- [x] **Survival levels** every 5th level
- [x] **Endless Mode** — procedural waves
- [x] **Sandbox Mode** — build freely
- [x] Sun / energy collection by tapping
- [x] Card-based plant selection
- [x] Tile-based plant placement
- [x] Wave progression and enemy spawning
- [x] Pause with Space or Esc
- [x] **Progress saved to LocalStorage** — stars, coins
- [x] **Volume saved to LocalStorage**
- [x] **No build step** — open `index.html` and play

### 🔜 Future Ideas

- [ ] **Additional plant types** — beyond the current roster
- [ ] **Additional enemy types** — beyond the current roster
- [ ] **Additional boss patterns** — beyond the current boss design
- [ ] **Additional worlds** — beyond the current 10
- [ ] **Endless mode leaderboards** — local, then optionally shared
- [ ] **Daily challenge** — with a fixed seed
- [ ] **Sound effects and music** — synthesized with Web Audio
- [ ] **Achievements** — for milestones
- [ ] **Difficulty levels** — in addition to the campaign curve
- [ ] **Localization** — bilingual UI

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep it dependency-free** — no frameworks, no image assets
4. **Preserve the simple controls** — tap sun, pick card, tap tile
5. **Keep level data structured** — 100 levels across 10 worlds
6. **Preserve `LocalStorage` compatibility** without a migration path
7. **Keep bosses every 10th level and survival levels every 5th**
8. **Test in Chrome, Edge, Firefox, and Safari** before submitting
9. Submit a Pull Request

### Guidelines

- **Never add a required external dependency**
- **Never require a build step** — `index.html` and nothing else
- **Never ship image assets** — everything is drawn in code
- **Never break the level progression structure**
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Canvas 2D** — for making a full tower defense game possible in one file
- **Every tower defense game that ever made you think "one more wave"** — this one's for you

---

<div align="center">

### 🌻 TAP. PLANT. DEFEND. SURVIVE.

**A lane-based tower defense game.**

**100 levels. 10 worlds. Three modes. Zero build step.**

<br>

> 🗺️ **Bosses every 10th level · Survival every 5th level**

<br>

⭐ If Garden Defense kept your garden safe, consider giving it a star.

<br>

[⬆ Back to Top](#-garden-defense)

</div>
