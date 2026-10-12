<div align="center">

# ⚔️ TREASURE HUNTER ⚔️

<!-- Typing SVG Title Banner -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=22&pause=1200&color=F5C842&center=true&vCenter=true&width=680&height=70&lines=TREASURE+HUNTER;10+LEVELS+OF+DUNGEON+MADNESS!;SLASH+MONSTERS+%E2%80%A2+LOOT+GEMS;DEFEAT+THE+DARK+KING+IN+LEVEL+10!;PURE+HTML5+CANVAS+ARCADE+ACTION" alt="Typing SVG Banner" />
</a>

<p align="center">
  <strong>🕹️ A fast-paced, retro 16-bit top-down dungeon crawler built in a single standalone HTML5 Canvas file!</strong>
</p>

<!-- Badges -->
<p align="center">
  <a href="#-play-online-github-pages">
    <img src="https://img.shields.io/badge/%E2%96%B6_PLAY_NOW-GitHub_Pages-3de88a?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Play Now Badge" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5 Badge" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript Badge" />
  <img src="https://img.shields.io/badge/Canvas_2D-000000?style=for-the-badge&logo=mdnwebdocs&logoColor=white" alt="Canvas Badge" />
  <img src="https://img.shields.io/badge/Zero_Dependencies-Standalone-blueviolet?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/License-MIT-gold?style=for-the-badge" alt="MIT License" />
</p>

---

<!-- Hero Banner / Gameplay Showcase -->
<a href="#-play-online-github-pages">
  <img src="./assets/banner.png" alt="Treasure Hunter Retro Arcade Banner" width="100%" style="border-radius: 8px; border: 2px solid #2a2a3e; box-shadow: 0 0 35px rgba(245,200,66,0.25);" />
</a>

<br/>

<table align="center" border="0">
  <tr>
    <td align="center">
      <img src="./assets/gameplay.png" alt="Treasure Hunter Gameplay Canvas Preview" width="600" style="border: 2px solid #f5c842; border-radius: 6px;" onerror="this.onerror=null; this.src='https://placehold.co/640x400/0a0a12/f5c842?text=%E2%9A%94%EF%B8%8F+Insert+Gameplay+GIF+%2F+Screenshot+Here';" />
      <br />
      <em>🎮 Live 640x400 Canvas Display with CRT Scanline Filter & Real-Time Particle Physics</em>
    </td>
  </tr>
</table>

</div>

---

## 📜 Table of Contents
- [✨ Game Overview](#-game-overview)
- [🎮 Play Online (GitHub Pages)](#-play-online-github-pages)
- [🕹️ How to Play](#️-how-to-play)
- [⌨️ Controls](#️-controls)
- [🗺️ Level Progression](#️-level-progression)
- [👾 Bestiary (Enemies & Bosses)](#-bestiary-enemies--bosses)
- [💎 Scoring & Gem Economy](#-scoring--gem-economy)
- [🚀 Key Features](#-key-features)
- [💻 Run Locally](#-run-locally)
- [📂 Project Structure](#-project-structure)
- [🛣️ Roadmap](#️-roadmap)
- [🏆 Credits & Author](#-credits--author)
- [⭐ Show Your Support](#-show-your-support)

---

## ✨ Game Overview

**Treasure Hunter** is an arcade-inspired 2D dungeon crawler running entirely inside an HTML5 `<canvas>` element. With zero external libraries, zero build pipelines, and zero dependencies, the entire game engine—including an **AABB collision system**, a **procedural floor generator**, an **object-oriented particle emitter**, **patrol & chase enemy AI**, and an **epic multi-phase final boss**—is packed into one single clean file: [`2d game.html`](./2d%20game.html).

Step into the boots of a dungeon knight, wield your sword against legions of demons and golems, scavenge rare gems across 10 dangerous biomes, and claim the mythical golden chest before your health runs dry!

---

## 🎮 Play Online (GitHub Pages)

Jump straight into the dungeon from your web browser with zero setup:

[![Play Now](https://img.shields.io/badge/%E2%96%B6_LAUNCH_GAME-CLICK_HERE_TO_PLAY-3de88a?style=for-the-badge&logo=googlechrome&logoColor=black)](https://rajrishabh23959-oss.github.io/RISHABH-2D-TRESURER-HUNT-GAME/2d%20game.html)

> 🔗 **Live URL:** `https://rajrishabh23959-oss.github.io/RISHABH-2D-TRESURER-HUNT-GAME/2d%20game.html`  
> *(If hosting on your own fork, navigate to **Settings > Pages** and select the `main` branch to activate in 30 seconds!)*

---

## 🕹️ How to Play

The dungeon is unforgiving, but fortune favors the brave! Follow these essential explorer guidelines:

```
  ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
  │  💎 1. COLLECT  │ ───►  │  ⚔️ 2. BATTLE   │ ───►  │  📦 3. UNLOCK   │
  │  Every gem on   │       │  Slay monsters &│       │  Open golden    │
  │   the floor     │       │  dodge spikes   │       │ chest to clear! │
  └─────────────────┘       └─────────────────┘       └─────────────────┘
```

1. **💎 Collect All Stage Gems:** Every level contains between 5 and 12 glowing gems (Sapphires, Emeralds, Rubies, Amethysts, and Citrines). The legendary chest is sealed until all gems are in your pocket.
2. **⚔️ Slay Lurking Monsters:** Hack and slash aggressive dungeon dwellers with your sword. Foes drop bonus score and burst into vibrant arcade sparks.
3. **⚠️ Avoid Deadly Hazards:** Floor spikes deal continuous piercing damage if stepped on. Narrow corridors require pinpoint maneuvering.
4. **👑 Slay the Dark King (Level 10):** In the final chamber, collecting the gems is not enough—you must defeat the 2-phase Dark King and dodge his projectile barrages before the chest reveals its loot.
5. **📦 Escape Through the Chest:** Touch the golden chest once all conditions are met to receive massive bonus points, recover HP, and advance to the next labyrinth!

---

## ⌨️ Controls

Responsive arcade controls supported across standard keyboard inputs:

| Key / Input | Action | In-Game Effect |
| :--- | :--- | :--- |
| <kbd>W</kbd> or <kbd>↑</kbd> | **Move Up** | Strides Northward through corridors |
| <kbd>A</kbd> or <kbd>←</kbd> | **Move Left** | Faces Left and moves West |
| <kbd>S</kbd> or <kbd>↓</kbd> | **Move Down** | Strides Southward |
| <kbd>D</kbd> or <kbd>→</kbd> | **Move Right** | Faces Right and moves East |
| <kbd>Space</kbd> | **Sword Slash** | Swings your blade (deals 30 DMG, triggers knockback & cooldown) |
| <kbd>Mouse Click</kbd> | **UI Interaction** | Start Game, Next Level, Retry, Play Again buttons |

> 💡 **Combat Tip:** Time your sword thrusts! Striking an enemy pushes them back, giving you breathing room before their counter-attack hits your health bar.

---

## 🗺️ Level Progression

Explore **10 meticulously crafted dungeon floors**, each featuring unique pixel wall architectures, themed procedural floorboards, custom enemy formations, and ramping hazards:

| # | Dungeon Floor | Theme / Palette | Gems Required | Enemy Lineup | Special Hazard & Layout |
| :-: | :--- | :--- | :-: | :--- | :--- |
| **01** | **Open Fields** | Stone 🏛️ | 5 Gems | 2x Imps | Introductory arena with scattered pillars |
| **02** | **Pillar Hall** | Castle 🏰 | 7 Gems | 2x Imps, 1x Golem | Tight column grid; first armored golem |
| **03** | **Lava Pits** | Magma 🌋 | 7 Gems | 2x Imps, 1x Golem | Narrow volcanic walkways & floor spike traps |
| **04** | **Cursed Maze** | Crypt ⚰️ | 8 Gems | 2x Imps, 1x Golem, 1x Ogre | Winding labyrinth with brute-force Ogres |
| **05** | **Ice Cavern** | Frost ❄️ | 9 Gems | 2x Fast Imps, 2x Fast Golems, 1x Ogre | Diamond chamber with high-speed enemies |
| **06** | **Ancient Forest** | Forest 🌲 | 9 Gems | 2x Imps, 1x Golem, 2x Ogres | Dense foliage clusters and blind ambush spots |
| **07** | **Desert Ruins** | Desert 🏜️ | 10 Gems | 2x Imps, 2x Golems, 2x Ogres | Ancient crumbling corridors lined with spikes |
| **08** | **Void Realm** | Cosmic 🌌 | 11 Gems | 2x Imps, 2x Golems, 4x Ogres | Symmetrical X-cross layout with enemy swarms |
| **09** | **Haunted Temple** | Temple ⛩️ | 12 Gems | 2x Imps, 4x Golems, 4x Ogres | Altar ring labyrinth with spike gauntlets |
| **10** | **Boss Lair** | Inferno 🔥 | 6 Rare Gems | **👑 The Dark King** | **400 HP Final Boss**, ranged projectile barrage & enrage phase! |

---

## 👾 Bestiary (Enemies & Bosses)

Every dungeon denizen has distinct speed, health, and combat behaviors:

```
  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
  │   🔥 IMP     │       │  🛡️ GOLEM    │       │  👹 OGRE     │       │ 👑 DARK KING │
  │ HP: 40       │       │ HP: 90       │       │ HP: 140      │       │ HP: 400 (Boss)│
  │ Speed: 65    │       │ Speed: 45    │       │ Speed: 38    │       │ Speed: 55-80 │
  │ DMG: 10      │       │ DMG: 18      │       │ DMG: 25      │       │ Ranged Magic │
  └──────────────┘       └──────────────┘       └──────────────┘       └──────────────┘
```

- **🔥 Imp:** Nimble red fiend with sharp horns. Patrols erratically and chases explorers at high speed once within aggro range.
- **🛡️ Golem:** Armored stone defender with an azure core. Absorbs significant damage before crumbling into dust.
- **👹 Ogre:** Heavy green hulking behemoth. Hits with massive melee damage (25 DMG per blow)—keep your distance!
- **👑 The Dark King (Final Boss):**
  - **Phase 1 (100% - 50% HP):** Casts homing fire projectiles across the arena while hunting you down.
  - **Phase 2 (Enrage Mode, < 50% HP):** Surges with crimson aura, gains +45% movement speed, and unleashes **triple-spread projectile barrages**!

---

## 💎 Scoring & Gem Economy

Collect gems and eliminate adversaries to maximize your final score:

| Item / Action | Point Yield | Description |
| :--- | :--- | :--- |
| 💎 **Cyan Sapphire** | **+10 PTS** | Common crystal |
| 💚 **Emerald Gem** | **+25 PTS** | Radiant dungeon gem |
| ❤️ **Ruby Crystal** | **+60 PTS** | High-value precious stone |
| ⚔️ **Sword Hit** | **+30 PTS** | Awarded on every successful weapon connection |
| 💀 **Minion Defeated** | **+100 PTS** | Bonus for eradicating an Imp, Golem, or Ogre |
| 👑 **Boss Slain** | **+1,000 PTS** | Massive bounty for vanquishing the Dark King |
| 📦 **Level Clear Chest** | **+500 × Level** | Exponential bounty per completed dungeon floor |
| 💖 **Level Health Regen**| **+20 HP** | Carried forward HP with vitality restore between rounds |

---

## 🚀 Key Features

- **⚡ Zero Setup, 100% Standalone:** No `npm install`, no build tools, no external stylesheets. Simply open `2d game.html` and play immediately.
- **🎨 Pure HTML5 2D Canvas Engine:**
  - Custom **AABB (Axis-Aligned Bounding Box)** collision detection with slide-against-wall resolution.
  - Custom **ParticleSystem** rendering bursts of color, gravity, sparks, and floating embers.
  - Multi-theme **FloorRenderer** that paints procedural stone, lava, ice, and crypt tiling with zero image assets.
  - Retro **CRT Scanline overlay** and ambient vignette lighting for authentic 90s arcade vibes.
- **🤖 State-Machine Enemy AI:** Intelligent patrol patterns, field-of-view aggro triggers, wall bounce vectors, and player-tracking chasing algorithms.
- **📊 Real-Time HUD & Progress Tracker:**
  - Live animated health bar with damage flash.
  - Stage indicator with a 10-dot progression tracker.
  - Retro green CRT terminal message ticker (`VT323` font) with level announcements and battle alerts.
- **💾 Responsive Performance:** Rock-solid 60 FPS gameplay using optimized `requestAnimationFrame` delta-timing.

---

## 💻 Run Locally

Running **Treasure Hunter** on your machine takes less than 5 seconds:

### Method 1: Instant 1-Click Launch (Recommended)
1. Download or clone this repository.
2. Locate the file [`2d game.html`](./2d%20game.html).
3. **Double-click** the file to open it in your default web browser (Chrome, Edge, Firefox, Brave, Safari).
4. Hit **▶ START GAME** and begin your quest!

---

### Method 2: Clone via Git & Local Server
If you prefer running through a lightweight local development server:

```bash
# 1. Clone the repository
git clone https://github.com/rajrishabh23959-oss/RISHABH-2D-TRESURER-HUNT-GAME.git

# 2. Navigate to the project directory
cd RISHABH-2D-TRESURER-HUNT-GAME

# 3. Open directly in browser (Windows PowerShell)
Start-Process "2d game.html"

# OR serve using Python 3
python -m http.server 8000

# OR serve using Node.js
npx serve .
```
Visit `http://localhost:8000/2d%20game.html` in your browser.

---

## 📂 Project Structure

A clean, minimalist layout with zero clutter:

```plaintext
📦 RISHABH-2D-TRESURER-HUNT-GAME-main
 ┣ 📜 2d game.html        # 🎮 The complete standalone game (HTML, CSS, JS Canvas Engine)
 ┣ 📜 README.md           # 📖 Project documentation & game guide
 ┗ 📂 assets/             # 🖼️ Media & graphical assets
    ┣ 🖼️ banner.png       # 🎨 16-bit retro arcade poster banner
    ┗ 🖼️ gameplay.png     # 📸 In-game 640x400 gameplay screenshot
```

---

## 🛣️ Roadmap

Exciting features planned for upcoming arcade updates:

- [ ] 🔊 **8-Bit Audio System:** Chiptune background melodies and retro sound effects (sword swish, gem ding, monster hit, victory fanfare) via Web Audio API.
- [ ] 📱 **Mobile Touch Controls:** On-screen virtual joystick and touch attack buttons for phones and tablets.
- [ ] 🏆 **High Score Leaderboard:** LocalStorage persistent high scores and optional global arcade leaderboard.
- [ ] 🧪 **Dungeon Power-ups:** Collectible speed boots, invulnerability shields, and heart potions.
- [ ] ⏱️ **Speedrun Timer:** Dedicated milliseconds speedrun timer with per-level split records.
- [ ] 🧙 **Class Selection:** Playable Rogue (high speed, dual daggers) and Mage (fireball spells).

---

## 🏆 Credits & Author

Crafted with ❤️ and retro arcade nostalgia by:

<div align="center">

### **Rishabh**  
*Game Developer & Creative Programmer*  

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rajrishabh23959-oss)
[![Portfolio](https://img.shields.io/badge/Portfolio-255E63?style=for-the-badge&logo=About.me&logoColor=white)](https://github.com/rajrishabh23959-oss)

</div>

**Special Thanks & Assets:**
- Retro fonts provided via Google Fonts: [`Press Start 2P`](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38 & [`VT323`](https://fonts.google.com/specimen/VT323) by Peter Hull.
- Inspired by the timeless golden era of 16-bit dungeon crawlers and arcade classics.

---

<div align="center">

### ⭐ Don't Forget to Star! ⭐

If you conquered the dungeon, vanquished the Dark King, or enjoyed playing **Treasure Hunter**, please give this repository a star on GitHub! It means the world and fuels future updates! 🚀

```
   ┌─────────────────────────────────────────────────────┐
   │  ⭐ INSERT STAR TO CONTINUE • 10 CREDITS REMAINING  │
   └─────────────────────────────────────────────────────┘
```

[⬆ Back to Top](#-treasure-hunter-)

</div>
