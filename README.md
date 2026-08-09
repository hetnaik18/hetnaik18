# Fly-Chuntaro 🐤⚡

A physics-driven 2D Flappy Bird fan project built in Unity and C#, starring **Chuntaro (Ukogi)**—Zenitsu's resilient Kasugai sparrow from *Demon Slayer (Kimetsu no Yaiba)*.

---

## 📜 Story & Inspiration

In *Demon Slayer*, Kasugai crows deliver critical operational messages across demon-infested territories. While most Demon Slayers are paired with ominous crows, Zenitsu Agatsuma is assigned Chuntaro—a tiny, determined sparrow doing his absolute best against all odds. 

This project gamifies Chuntaro's hazardous journey as he dodges tall obstacles, navigates tight gaps, and survives dangerous flights to deliver his messages.

---

## 🎮 Gameplay Preview

> **Note:** Drag and drop your gameplay `.gif` file directly into this section on GitHub to display your live preview!

![Fly Chuntaro Gameplay Preview](YOUR_GIF_URL_HERE)

---

## 🕹️ Controls

| Action | Input Key | Mechanics |
| :--- | :--- | :--- |
| **Flap / Fly** | `Spacebar` | Applies vertical velocity to Rigidbody2D |

---

## ⚙️ Technical Features

* **Procedural Obstacle Generation:** Dynamic pipe spawner instantiating obstacle prefabs with randomized vertical offsets and automated screen-boundary cleanup logic.
* **Trigger-Based Scoring Architecture:** Decoupled scoring manager utilizing 2D trigger colliders positioned between obstacles to increment score seamlessly upon passage.
* **Physics Collision & Boundaries:** Precise 2D physics layers and collision handlers managing game-over states upon touching obstacles or flying out of vertical camera bounds.
* **State Management:** Isolated UI scene reset and game-over state handling with input locks upon player failure.

---

## 🛠️ Tech Stack & Version Control

* **Engine:** Unity 2D
* **Language:** C#
* **Source Control:** Git, GitHub Desktop, Git LFS (Large File Storage)
* **Project Pipeline:** Custom `.gitignore` configured for Unity build artifacts and temporary cache isolation.

---

## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/hetnaik18/Fly-Chuntaro.git](https://github.com/hetnaik18/Fly-Chuntaro.git)
