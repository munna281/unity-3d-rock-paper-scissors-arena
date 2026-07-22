# 3D Rock-Paper-Scissors Combat Arena 🤖✊✋✌️
A 3D modular arena combat game built in Unity (C#) featuring dynamic, adaptive finite state machine (FSM) AI agents governed by Rock-Paper-Scissors transformation rules.

## https://liverpool.instructuremedia.com/embed/ecdc0b68-ef36-4850-a924-5a1b80e6143a

> **MSc Dissertation Project** | **University of Liverpool (Graduated with Merit)**
> **Developer:** Santhosh Banoth
> **Academic Supervisors:** Sebastian Coope & Leszek Gasieniec

---

## 📌 Project Overview & Architecture
This project is an immersive, 3D third-person arena combat game engineered using the **Unity Engine** and **C#**. Moving past simple linear game spaces, the application creates a dynamic battleground where human players actively confront multiple autonomous, adaptive AI entities. 

The entire codebase utilizes a **modular programming paradigm**, ensuring that major components remain relatively independent for clean scalability and easy maintainability:
* **GameManager:** Acts as the central orchestrator handling game loop initialization, transition states, and real-time win conditions.
* **CombatSystem:** Encapsulates the core physics interaction logic, resolving collision responses and automated object morphing.
* **AIController & AIMovement:** Powers independent non-player characters (NPCs) utilizing a dynamic Finite State Machine (FSM) architecture.
* **UIManager:** Crafted via the Unity Canvas framework to handle resolution scaling, reactive HUD metrics, and menu state workflows.

---

## ⚡ Visual Walkthrough & Interface Design

### 1. The Start Menu & Character Selection
Before entering the arena, the player interacts with a minimalist user interface. Using a stylized dropdown menu, the player selects their starting base element layout—**Rock, Paper, or Scissors**—and clicks "Start Game" to initialize the arena coordinates.

<p align="center">
  <img src="start_menu.png" alt="Unity Start Menu Layout" width="600"/>
</p>
<img width="465" height="299" alt="image" src="https://github.com/user-attachments/assets/fc31e53b-09fc-407a-ae57-cf6d946daa64" />

### 2. Live In-Game Arena Interface
Once the game maps initialize, the player enters a 3D battle environment. The user interface continuously tracks scores in real-time based on the numerical count of active item types present in the arena. Dynamic notifications track when special items or speed buffs are picked up.

<p align="center">
  <img src="gameplay.png" alt="Unity Interactive Gameplay Viewport" width="600"/>
</p>
<img width="462" height="301" alt="image" src="https://github.com/user-attachments/assets/7eb9ad07-9cf3-4e48-853d-bb40a6764bee" />

### 3. Automated End Screen Validation
When a definitive win condition is achieved (i.e., one element type completely converts all opposing types), the game loop pauses. The UI displays a bold, highly visible winner declaration screen alongside an interactive restart button to launch a fresh round seamlessly.

<p align="center">
  <img src="end_screen.png" alt="Unity End Game UI Screen" width="600"/>
</p>
<img width="465" height="301" alt="image" src="https://github.com/user-attachments/assets/b26a57b5-ef14-4931-9edf-d1e229cd2b8b" />

---

## 🛠️ Key Technical Implementations

### 1. Finite State Machine (FSM) AI Behaviors
NPC decision trees map real-time proximity triggers using bounding radius evaluations. Entities adapt dynamically depending on the classification profile of surrounding components:
* **Roaming State:** Triggers random wanders across grid coordinates using automated NavSphere algorithms.
* **Chasing State:** Targets and aggressively pursues the nearest weaker entity profile.
* **Fleeing State:** Computes danger metrics and actively runs away from threat objects.

### 2. Algorithmic Combat Loop
When physical entities collide inside the designated arena boundaries, the core evaluation engine resolves conflicts via classic deterministic rules:
$$\text{Rock} \succ \text{Scissors} \succ \text{Paper} \succ \text{Rock}$$

Losing objects instantly morph their structural type (`PlayerType`) and mesh aesthetics (`Renderer.material.color`) to mirror the victor's profile. A timestamp cooldown period is systematically integrated to stop rapid multi-collision physics bugs.

### 3. Asynchronous Speed Modifiers
The architecture features randomly spawning power-up nodes managed asynchronously via C# Coroutines (`IEnumerator`). This workflow applies temporary double-speed modifiers, accurately restoring baseline values upon timer exhaustion.

---

## 📁 Repository Directory Structure
```text
├── Assets/
│   └── Scripts/
│       ├── PlayerMovement.cs   # User input tracking and map coordinate clamping
│       ├── CombatSystem.cs     # Evaluation rules engine and character morphing
│       └── AIMovement.cs       # FSM AI state machine controller (Roam/Chase/Flee)
├── start_menu.png              # Embedded Interface Screenshot
├── gameplay.png                # Embedded Interface Screenshot
└── end_screen.png              # Embedded Interface Screenshot
```
