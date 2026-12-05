<div align="center">

# ♟️ AI-Powered Robotic Checkers (Dama) Player

**A low-cost robot that plays Dama, the Gulf's game of draughts, against a person, on a real board.**
It sees the board with a camera, decides with its own game engine, and moves real pieces with a robotic arm.

[![Live demo](https://img.shields.io/badge/▶_Live_3D_demo-Play_now-E0A92E?style=for-the-badge)](https://salmanfairouz.github.io/dama-robot/)

![Status](https://img.shields.io/badge/status-FYP1_·_design_complete-2E9E5B?style=flat-square)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry_Pi_5-8_GB-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-3D_demo-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Budget](https://img.shields.io/badge/budget-≈318_KWD-E0A92E?style=flat-square)

<img src="assets/hero.jpg" alt="Concept illustration: an elderly man playing Dama against the robot arm, with the webcam above the board and the touchscreen beside it" width="860">

<sub><i>Concept illustration of the finished system</i></sub>

</div>

---

## 📌 Contents

- [The problem](#-the-problem)
- [Our solution](#-our-solution)
- [Live 3D demo](#-live-3d-demo)
- [System architecture](#-system-architecture)
- [Hardware and budget](#-hardware-and-budget)
- [Software](#-software)
- [Planned tests](#-planned-tests)
- [Roadmap](#-roadmap)
- [Run the demo locally](#-run-the-demo-locally)
- [Team](#-team)

---

## 🧩 The problem

Dama needs **two players**. Without a partner who knows the rules and is free at the same time, there is no game. Mobile apps can play, but you tap a screen instead of holding pieces, and no one sits across the table. Robots that play board games exist for chess and checkers, but they rely on costly arms, special boards or a separate PC, and **none of them plays Dama**.

## 💡 Our solution

A tabletop robot that is always ready to play. The player moves pieces by hand, exactly as in a normal game. Every robot turn is the same loop:

<div align="center">
<img src="assets/loop.gif" alt="Animated loop: See, Decide, Move and Verify light up in turn" width="560">
</div>

| Step | What happens | Built with |
|:---:|---|---|
| 👁️ **See** | A webcam above the board reads all 64 squares | USB webcam · OpenCV |
| 🧠 **Decide** | Our own Dama engine picks the reply | Python · minimax with alpha-beta pruning |
| 🦾 **Move** | The arm moves its piece, removes captures, swaps in kings | SO-101 arm · inverse kinematics |
| ✅ **Verify** | The camera reads the board again, then the turn passes back | Webcam · one automatic retry |

> **One Raspberry Pi 5 · no laptop · no internet · an ordinary board and pieces · Easy, Medium and Hard**

---

## 🎮 Live 3D demo

**▶ [salmanfairouz.github.io/dama-robot](https://salmanfairouz.github.io/dama-robot/)**

A browser simulation of the full setup, built on the real SO-101 arm model. It runs on laptops and phones with nothing to install.

<img src="assets/demo.jpg" alt="The 3D demo: SO-101 arm, Dama board, webcam stand, Raspberry Pi and touchscreen, with the control panel on the right" width="100%">

- **Play a turn**: the robot reads the board, thinks and moves with real inverse kinematics
- **Play it yourself**: tap one of your gold pieces, then a marked square; the robot answers on its own
- **Full Dama rules**: orthogonal moves, mandatory and multiple captures, promotion and flying kings
- **King swap demo**: watch the arm replace a promoted piece with a spare king
- **Camera view**: click the webcam to see what the robot sees and what OpenCV makes of it
- **Part info**: hover or tap any part to see what it is and what it costs

<details>
<summary><b>👁️ What the robot sees (click to expand)</b></summary>
<br>
<img src="assets/opencv-view.jpg" alt="Webcam view next to the OpenCV view: corrected 8×8 grid with every piece detected, and the board matrix passed to the engine" width="100%">

The webcam image is perspective-corrected into an 8 × 8 grid, every piece is classified, and the board becomes a matrix for the engine: `1` robot piece, `-1` player piece, `2` / `-2` kings, `0` empty.
</details>

---

## 🏗️ System architecture

```mermaid
flowchart LR
    CAM["📷 USB webcam<br/>1080p, 60 cm above"] -- USB --> PI
    PI["🍓 Raspberry Pi 5 · 8 GB<br/>Vision · Dama engine<br/>Arm control · Game log"] -- "Display + touch" --> SCR["🖥️ 7-inch touchscreen"]
    PI -- USB --> ADP["🔌 Servo bus adapter"]
    ADP -- "Serial bus" --> ARM["🦾 SO-101 arm<br/>6 × STS3215 servos"]
    P5["⚡ 5 V · 27 W"] --> PI
    P12["⚡ 12 V · 5 A"] --> ADP
    style PI fill:#33290F,stroke:#E0A92E,stroke-width:2px,color:#EEF1F4
```

### One game, turn by turn

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant Cam as Webcam
    participant Pi as Raspberry Pi
    participant Arm as SO-101 arm
    Player->>Player: Moves a piece by hand
    Cam->>Pi: Hand gone, board still for 2 s
    Pi->>Pi: Read board, check the move against Dama rules
    alt Illegal move
        Pi-->>Player: Screen shows which pieces to put back
    else Legal move
        Pi->>Pi: Minimax + alpha-beta picks a reply
        Pi->>Arm: Inverse kinematics, then move
        Arm->>Arm: Place piece · capture to tray · swap in king
        Cam->>Pi: Read the board again
        Pi-->>Player: Your turn
    end
```

### The touchscreen during a game

<div align="center">
<img src="assets/touchscreen.gif" alt="Animated touchscreen: the player moves, the robot thinks, then captures and the score updates" width="560">
</div>

---

## 🔩 Hardware and budget

<div align="center">
<img src="assets/hardware.jpg" alt="Raspberry Pi 5, USB webcam, servo bus adapter, 12 V supply, 27 W USB-C supply and an STS3215 servo" width="720">
</div>

| Group | Items | KWD |
|---|---|---:|
| 🦾 Robotic arm | SO-101 kit with six STS3215 servos, bus adapter and 12 V supply · spare servo | 98 |
| 🍓 Computing, vision and display | Raspberry Pi 5 (8 GB), 27 W supply, cooler, microSD · 7-inch Touch Display 2 · 1080p webcam | 108 |
| ♟️ Board, pieces and mechanical | 3D printing · wooden pieces and spare kings · cloth mat · cables and parts | 58 |
| 🚚 Shipping and customs | For the imported arm and servos | 25 |
| 🛟 Reserve (≈10%) | Price changes and replacements | 29 |
| **Total** | **About 1,040 USD** | **318** |

All software is free and open source.

---

## 🧠 Software

| Part | Choice | Why |
|---|---|---|
| Vision | **OpenCV** | No changes to the board or pieces, and it can also see hands |
| Game engine | **Our own minimax + alpha-beta** | Legal moves only, fully offline; search depth sets the level |
| Language | **Python** | Ready OpenCV and servo libraries |
| Interface | **Touchscreen + SQLite** | No keyboard or phone; the game log works offline |
| Demo | **three.js** | The real arm model in any browser |

### Dama in 20 seconds

- 8 × 8 board of one colour, **16 pieces each** on the second and third rows
- Pieces move **straight** (forward or sideways), **not diagonally**
- **Captures are mandatory**, and several can chain in one turn
- A piece reaching the last row becomes a **king** that moves any distance

---

## 🧪 Planned tests

| Test | How | Pass mark |
|---|---|---|
| 📷 Board reading | Set positions under bright, dim and shadowed light | **95%** of readings correct |
| 🦾 Pick and place | 50 drops over corners, edges, centre and trays | **90%** (45 of 50) |
| 📜 Rules engine | Hand-checked positions with forced captures, chains and kings | **0** illegal moves |
| 🎲 Full games | 10 complete games | **8 of 10** with no help |
| ⏱️ Response time | End of the player's turn until the arm moves (Medium) | **≤ 10 s** |
| 🛑 Safety | Hand over the board; STOP tapped mid-move | Arm waits / halts **every time** |
| 🕵️ Cheat detection | Secretly add, remove or slide a piece | Every change caught |

**How cheat detection works:** after every move the system knows exactly what the board should look like. Each camera reading is compared with that expected matrix square by square, and any difference stops the game until the board is fixed.

```text
 expected            camera
 1 1 1 1 1 1 1 1     1 1 1 1 1 1 1 1
 1 1 1 1 1 1 1 1     1 1 1 1 0 1 1 1   ← a robot piece vanished
 0 0 0 0 0 0 0 0  ≠  0 0 0 0 0 0 0 0
```

---

## 🗺️ Roadmap

- [x] **FYP1 · Fall 2026**: literature review, requirements, architecture, design, budget, test plan
- [x] Interactive 3D simulation with the real arm model and a working Dama engine
- [ ] **FYP2 · Spring 2027**: order parts and assemble the arm, camera and board
- [ ] Calibrate the arm and build the OpenCV board reader
- [ ] Port the engine to the Pi and add the three levels
- [ ] Integrate, then run the tests above
- [ ] Final demo · May 2027

---

## 💻 Run the demo locally

The demo is a single static page. Serve the folder over HTTP (opening the file directly blocks loading the arm model):

```bash
git clone https://github.com/SalmanFairouz/dama-robot.git
cd dama-robot
python -m http.server 8000
# then open http://localhost:8000
```

```text
dama-robot/
├── index.html     # the whole 3D demo: scene, Dama engine, inverse kinematics, UI
├── arm.json       # SO-101 arm model: joints and parts
├── arm.b64.txt    # SO-101 arm meshes
└── assets/        # images used in this README
```

The demo loads three.js and the fonts from public CDNs, so it needs an internet connection.

---

## 👥 Team

<div align="center">

**Team 1 · Computer Engineering · Kuwait College of Science and Technology (KCST)**

| Member | ID |
|---|---|
| Salman Mohammed Fairouz | 231133 |
| Ahmad Mohammed Alblooshi | 231150 |
| Yousef Majed Albusaili | 231072 |
| Yousef Mohamed Ahmed | 231419 |

**Adviser:** Dr. Hasan Kazan

<sub>Final Year Project · 2026–2027</sub>

</div>
