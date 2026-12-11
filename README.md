<div align="center">

# 🧟 ZOMBIE SURVIVAL ARENA 🧟

### *The dead are walking. The clock is ticking. How long can you last?*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-PyOpenGL-5586A4?style=for-the-badge&logo=opengl&logoColor=white)
![Genre](https://img.shields.io/badge/Genre-Survival%20Shooter-8B0000?style=for-the-badge)

</div>

---

## 🩸 The Story

You wake up inside a walled arena. The gates are sealed. Gravestones and rubble litter the ground, gold coins glint in the dirt, and from every direction the shambling green horde is closing in.

Your only hope is a lone gun, a hidden **bunker** in the corner, and **90 seconds** of pure nerve.

Grab the gold. Blast the undead. Don't get eaten.

---

## 🎮 Features

- 🌍 **Fully 3D arena** rendered in real time with OpenGL, with a free-zoom, rotatable camera
- 🧟 **Two breeds of zombie**: fast, fragile **Runners** (1 hit) and slow, tanky **Brutes** (3 hits)
- 🌊 **Zombie waves** at the **30s** and **60s** marks double the horde for 10 brutal seconds
- 🪙 **Coin economy**: collect gold to win, or cash it in to patch your wounds
- 🛖 **Safe bunker** for a breather, but stay too long and it becomes your tomb
- 🎚️ **Three difficulty levels**, each with more obstacles, more zombies and fewer bunker visits
- 🕹️ **Escape mode**: freeze the whole horde in place for 20 seconds when things get desperate

---

## 🚀 Getting Started

### Requirements

- Python 3.x
- [PyOpenGL](https://pypi.org/project/PyOpenGL/) with GLUT support

### Installation

```bash
# Clone the arena
git clone https://github.com/mahzabinsandria/Zombie-Survival-Arena.git
cd Zombie-Survival-Arena

# Install the dependencies
pip install PyOpenGL PyOpenGL_accelerate
```

> 💡 **Windows tip:** if you get a `NullFunctionError` about `glutInit`, your PyOpenGL install is missing the GLUT DLL. Install a PyOpenGL wheel that bundles freeglut, or put `freeglut.dll` next to the game script.

### Launch

```bash
python Group7_Zombie-Survival-Arena.py
```

---

## 🕹️ How to Play

### 1. Title screen
Press **`ENTER`** (or **`SPACE`**) to enter the arena.

### 2. Choose your fate

| Key | Difficulty | Zombies | Obstacles | Bunker Entries | 🏆 Win Condition |
|:---:|:----------:|:-------:|:---------:|:--------------:|:-----------------|
| **`1`** | 🟢 **Easy** | 6 | 6 | 5 | Collect **6 coins** |
| **`2`** | 🟡 **Medium** | 10 | 10 | 3 | Collect **10 coins** |
| **`3`** | 🔴 **Hard** | 14 | 14 | 2 | Collect **10 coins** *and* get **10 kills** |

### 3. Survive

---

## ⌨️ Controls

<div align="center">

| Action | Control |
|:-------|:-------:|
| 🏃 Move forward / backward | **`↑`** / **`↓`** |
| ↩️ Turn left 90° and step | **`←`** |
| ↪️ Turn right 90° and step | **`→`** |
| 🔄 Rotate player (fine aim) | **`A`** / **`D`** |
| 🔫 Shoot | **Left Mouse Click** |
| 🔍 Camera zoom in / out | **`W`** / **`S`** |
| 🌐 Rotate the arena | **`+`** / **`-`** |
| ❤️ Redeem coins for health | **`C`** |
| 🧊 Escape mode (freeze zombies) | **`V`** |
| 🔁 Restart the current game | **`R`** |
| 🏠 Back to title (after win/loss) | **`ENTER`** |

</div>

---

## 📜 Rules of the Arena

### ❤️ Health
- You start with **100 HP**.
- Every zombie that reaches you takes a **10 HP bite** (and then lurches back to a random spot).
- Hit **0 HP** and it's game over.

### 🪙 Coins
- Three gold coins are always somewhere in the arena. Walk over one to grab it, and a new one appears elsewhere.
- Press **`C`** to trade **2 coins → +10 HP** (max 100).
- ⚠️ Coins you spend are subtracted from your total, so **every heal pushes your victory further away.** Spend wisely.

### 🧟 Zombies
| Type | Hits to Kill | Speed |
|:-----|:------------:|:-----:|
| **Runner** | 1 | ⚡ Fast |
| **Brute** | 3 | 🐢 Slow |

The arena is always kept topped up: kill one and another rises to take its place.

### 🌊 Waves
At **30 seconds** and again at **60 seconds**, a wave doubles the number of zombies on the field. Brace yourself.

### 🛖 The Bunker (top-left corner)
- Step inside and zombies **can't hurt you**. Any that touch the bunker are thrown back.
- Each difficulty only gives you a limited number of entries (shown on the HUD).
- 💀 **Stay inside for 15 seconds or more and you lose.** It's a shelter, not a hiding place.

### 🧊 Escape Mode
Press **`V`** to freeze every zombie in place for **20 seconds**. Use the moment to grab coins or line up your shots.

### ⏱️ The Clock
You have **90 seconds**. If time runs out before you meet your win condition, the horde wins.

---

## 🖥️ Reading the HUD

```
Health: 80%                                        Coins: 4
                                                   Kills: 7
Tired of fighting? Press V for an escape           Time: 52
                                                   Remaining bunker entries: 2
```

A **health bar** also tracks your HP, and a **CHEAT MODE ACTIVE!** banner with a countdown appears while escape mode is running.

---

## 🧠 Survival Tips

1. 🎯 **Prioritise Runners.** They go down in one shot and close distance fast.
2. 🧱 **Use obstacles as shields.** Zombies march straight at you, so put rubble between you and them.
3. 🛖 **Save the bunker for waves.** Duck in at 30s and 60s, then get out before the 15s limit.
4. 🧊 **Pair escape mode with a coin run.** Twenty seconds of frozen zombies is plenty of time to sweep the map.
5. 💰 **Heal only when you must.** On Medium and Hard, every coin counts toward the win.
6. 🔍 **Zoom out with `S`** to see the whole battlefield and spot incoming threats.

---

## 🏁 Endings

| Outcome | Screen |
|:--------|:-------|
| 🏆 Meet the win condition | **YOU WIN!** |
| 💀 HP hits zero, time runs out, or you camp in the bunker too long | **GAME OVER! The zombies ate your brain!** |

From either screen, press **`R`** to jump straight back in, or **`ENTER`** to return to the title screen.

---

<div align="center">

### 🧟 *Good luck, survivor. You're going to need it.* 🧟

Built with Python & OpenGL

</div>
