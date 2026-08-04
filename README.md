# Python-Mini-Games
# 🎮 Python Mini Games

A collection of small Python games developed while learning and practicing **game development, object-oriented programming, event handling, collision detection, and graphical interfaces**.

The repository contains three independent projects, each introducing different programming concepts and progressively more complex game mechanics.

## 🕹️ Projects

### 1. 🎯 Hit It

A simple 2D game built with Python's `turtle` library.

The player controls a character and must reach the green goal while avoiding moving enemies.

**Main concepts:**

* Object-Oriented Programming
* Custom `Sprite` class
* Keyboard controls
* Player movement
* Enemy movement
* Collision detection
* Coordinate systems
* Basic game loops
* Score tracking

**Controls:**

* `↑` Move Up
* `↓` Move Down
* `←` Move Left
* `→` Move Right

**Objective:** Reach the goal 3 times without colliding with an enemy.

---

### 2. 🖱️ Clicker Game

A reaction and accuracy game created with **Pygame**.

Four cards appear on the screen, and the player must quickly click the card containing the word **"CLICK"**.

Correct clicks increase the score, while incorrect clicks decrease it.

**Main concepts:**

* Pygame
* Mouse input
* Randomization
* Timers
* Scoring systems
* Event handling
* Collision / point detection
* Object-Oriented Programming
* Game states

**Game rules:**

* 🟢 Correct click → `+1 point`
* 🔴 Incorrect click → `-1 point`
* 🏆 Reach `5 points` to win
* ⏱️ The game runs for a limited amount of time
* `R` → Restart the game

---

### 3. 🧱 Arkanoid

A classic brick-breaker style game developed with **Pygame**.

The player controls a platform and uses a bouncing ball to destroy all the blocks on the screen.

**Main concepts:**

* Pygame
* Object-Oriented Programming
* Classes and inheritance
* Sprite/image handling
* Keyboard controls
* Collision detection
* Game loops
* Ball physics
* Win/lose conditions

**Controls:**

* `←` Move platform left
* `→` Move platform right

**Objective:** Destroy all blocks without letting the ball fall below the platform.

---

## 🧠 Skills Practiced

Across the three projects, this repository demonstrates practical experience with:

```text
Python
├── Object-Oriented Programming
├── Classes & Inheritance
├── Game Loops
├── Event Handling
├── Keyboard Input
├── Mouse Input
├── Collision Detection
├── Randomization
├── Timers
├── Score Systems
├── Coordinate Systems
└── Basic Game Physics
```

## 🛠️ Technologies

* **Python**
* **Pygame**
* **Turtle Graphics**

## 📂 Repository Structure

```text
Python-Mini-Games/
│
├── Hit-It/
│   └── hit_it_game.py
│
├── Clicker-Game/
│   └── clicker_game.py
│
├── Arkanoid/
│   ├── arkanoid.py
│   ├── ball.png
│   ├── platform.png
│   └── enemy.png
│
└── README.md
```

## 🚀 Running the Projects

Install Pygame:

```bash
pip install pygame
```

Then navigate to the folder of the game you want to run.

For example:

```bash
python arkanoid.py
```

`Hit It` uses Python's built-in `turtle` library and does not require Pygame.

## 🎯 Purpose

These projects were created as practical exercises in Python programming and game development.

Rather than focusing only on syntax and theory, the projects apply programming concepts to interactive applications with **real-time input, graphical interfaces, game logic, and object interaction**.

---

## 📈 Progression

The projects represent a progression from simple programming concepts toward more complex interactive systems:

**Hit It**

Movement → Classes → Collision Detection

↓

**Clicker Game**

Events → Randomization → Timers → Scoring

↓

**Arkanoid**

Game Physics → Multiple Objects → Collision Systems → Win/Lose States

---

## 👨‍💻 Author

**Dimitrios Mavrakis**

A collection of Python projects developed as part of my programming and software development journey.


Artificial Inteligence was used to edit this README (ChatGPT). 

