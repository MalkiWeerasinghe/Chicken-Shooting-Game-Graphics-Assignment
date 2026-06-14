# Chicken Invaders — OpenGL Computer Graphics Project

A 2D arcade-style space shooter game built in C++ using **OpenGL** and **GLUT** (OpenGL Utility Toolkit). This project is designed to showcase core Computer Graphics (CG) concepts in a real-time, interactive environment.

---

## 🎮 Game Controls
* **Move Spaceship:** `W` / `A` / `S` / `D` or **Arrow Keys** (Left, Right, Up, Down)
* **Start / Restart Game:** Press `SPACE` or `ENTER` on Menu, Game Over, or Win screens.
* **Pause / Resume:** Press `P` during gameplay.
* **Quit to Main Menu:** Press `Q` while paused.
* **Shooting:** Automatic rapid-fire shooting.

---

## 🚀 Key Features & Gameplay Mechanics
* **Dynamic Levels (1 to 3):** Chicken waves get progressively harder, introducing new enemy types.
* **Enemy Varieties:** Normal, Fast, and Armored chickens that drop eggs, coins, food, and power-ups.
* **Boss Fights:** Spawns at the end of each wave, firing egg barrages and a warning-based laser beam.
* **Collectibles & Upgrades:**
  * 🟡 **Coins:** Boosts your high score and coins tally.
  * 🍏 **Food:** Collect food to gain **Extra Lives** (or bonus points if lives are full).
  * ⚡ **Power-Ups:** Fire Rate upgrades, Invincibility Shields, and Stronger Bullets.
* **Particle System:** Real-time physics-based explosion particles that respond to gravity.

---

## 💻 Computer Graphics (CG) Concepts Orchestrated
1. **Double Buffering:** Prevents screen tearing by drawing entities to the back buffer and swapping buffers atomically (`glutSwapBuffers`).
2. **Window-to-Viewport Transformation:** Orchestrated via `glOrtho` to map world dimensions `(800 x 600)` to Normalized Device Coordinates (NDC).
3. **Bresenham & DDA Line Algorithms:** Custom rasterization implementations used to render title board decorations and sparkle animations.
4. **Scanline Polygon Filling:** Custom algorithm implemented to render ship geometries and filled shapes.
5. **Fixed Game Loop (60 FPS):** Driven by `glutTimerFunc` for frame-independent game simulation physics.
6. **Parallax Scrolling Background:** Parallax starfield twinkling and scrolling background to simulate depth in space.
7. **AABB (Axis-Aligned Bounding Box) Collision Detection:** Real-time intersection testing between bullets, players, eggs, and enemies.

---

## 🛠 How to Build and Run

### 🍎 On macOS (Apple Silicon & Intel)
macOS has native support for OpenGL and GLUT frameworks. You do not need to install additional graphics libraries.

1. Open your **Terminal** program.
2. Navigate to the inner `Chicken_Shooting` folder:
   ```bash
   cd Chicken_Shooting
   ```
3. Compile the game using the provided Makefile:
   ```bash
   make
   ```
4. Run the compiled executable:
   ```bash
   make run
   ```

---

### 🪟 On Windows (via Code::Blocks MinGW)
This project is configured to use the GCC compiler bundled inside your Code::Blocks installation.

#### Option 1: Using the helper script (Easiest)
1. Navigate to the inner `Chicken_Shooting` folder.
2. Double-click `run_windows.bat`. It will set the environment path, compile, and run the game automatically.

#### Option 2: Manually from PowerShell / Command Prompt
Open your terminal in the inner `Chicken_Shooting` folder and execute:
```powershell
$env:PATH = "C:\Program Files\CodeBlocks\MinGW\bin;" + $env:PATH
mingw32-make.exe run
```
## 🎥 Gameplay Video
[Click here to watch the gameplay recording](gameplay_recording.mp4)
