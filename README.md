# WeedWhacker

![Unity](https://img.shields.io/badge/Unity-2019.3.14f1-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET-239120?style=for-the-badge&logo=csharp&logoColor=white)
![GMTK Game Jam 2020](https://img.shields.io/badge/GMTK%20Game%20Jam-2020-ff4f5e?style=for-the-badge)

Source code for **WeedWhacker**, a 2D top-down arcade shooter built for **GMTK Game Jam 2020** by **Asdeph**.

---

## Overview

**WeedWhacker** is a fast-paced 2D arcade survival game centered around momentum-based movement, a continuously rotating aim, and an "out of control" rampage mechanic. Cut through escalating waves of grass-blade enemies, line up multi-kill piercing shots for high-score multipliers, and survive as long as possible.

---

## Gameplay & Mechanics

- **Auto-Rotating Aim & Latched Movement**  
  Your character continuously rotates at an oscillating speed while directional inputs latch your movement vector, requiring constant adaptation as you navigate the arena.
- **10-Shot Rampage State**  
  You hold 10 shots per cycle. Firing your 10th shot triggers a 1-second **Out of Control** rampage, launching you forward in the direction you are facing before reloading.
- **Piercing Shots & Combo Multipliers**  
  Bullets pierce through enemies. Each enemy hit by a single shot increments that shot's combo multiplier (`100 × combo`), with escalating visual feedback at `5x` and `10x+` streaks.
- **Dynamic Drops**  
  High-combo shots have a chance to drop **Health** (prioritized when at 1 HP) and **Shield** pickups (raises health to 3 with an active shield), each on a 60-second cooldown.
- **Escalating Enemy Waves**  
  - **Standard Enemies** pursue the player directly and speed up when far away.  
  - **Intercept Enemies** (`TargetAheadEnemy`) begin spawning after 10 kills and aim ahead of the player's path.  
  - After 50 kills, waves spawn both enemy types simultaneously as spawn intervals tighten down to `0.5s`.
- **Local High Score Tracking**  
  High scores are saved locally using Unity `PlayerPrefs`.

---

## Controls

| Action | Input |
| :--- | :--- |
| **Steer / Change Direction** | `W` `A` `S` `D` or `Arrow Keys` |
| **Shoot** | `Space` |

---

## Getting Started

### Prerequisites

- **Unity Hub** with **Unity `2019.3.14f1`** installed.

### Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/aryanisran/GMTK-Jam-2020.git
   cd GMTK-Jam-2020
   ```

2. **Open in Unity**
   - Open **Unity Hub**, click **Add** (or **Open**), and select the cloned `GMTK-Jam-2020` folder.
   - Launch the project with Unity `2019.3.14f1`.

3. **Play**
   - Open `Assets/Scenes/Title Screen.unity` (or `Assets/Scenes/SampleScene.unity` to jump straight into gameplay) and press **Play** in the Unity Editor.

---

## Project Structure

```text
GMTK-Jam-2020/
├── Assets/
│   ├── Animations/       # Animator controllers and animation clips
│   ├── Art/              # Sprites, UI assets, and backgrounds
│   ├── Audio/            # Sound effects and ambient audio
│   ├── Fonts/            # Typography assets
│   ├── Prefabs/          # Player, enemies, projectiles, pickups, and VFX
│   ├── Scenes/           # Title Screen.unity and SampleScene.unity
│   └── Scripts/          # C# gameplay, spawning, UI, and audio scripts
├── Packages/             # Unity package manifest (2D, TextMeshPro, UGUI, etc.)
└── ProjectSettings/      # Unity project configuration
```

---

## Built With

- **Engine:** Unity `2019.3.14f1`
- **Language:** C#
- **Key Packages:**
  - `com.unity.2d.animation`, `com.unity.2d.pixel-perfect`, `com.unity.2d.sprite`, `com.unity.2d.tilemap`
  - `com.unity.textmeshpro`
  - `com.unity.ugui`
  - `com.unity.timeline`
