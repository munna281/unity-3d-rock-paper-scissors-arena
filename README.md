# 3D Rock-Paper-Scissors Combat Arena 🤖✊✋✌️

[![Unity](https://img.shields.io/badge/Unity-2021.3%2B-blue.svg?logo=unity)](https://unity.com/)
[![C#](https://img.shields.io/badge/Language-C%23-green.svg?logo=c-sharp)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![Degree](https://img.shields.io/badge/MSc_Dissertation-Merit-gold.svg)](#)

A 3D modular arena combat game engineered in Unity (C#) featuring dynamic, adaptive Finite State Machine (FSM) AI agents governed by cyclic Rock-Paper-Scissors transformation rules.

---

> **MSc Dissertation Project** | **University of Liverpool** *(Graduated with Merit)* > **Developer:** Santhosh Banoth  
> **Academic Supervisors:** Dr. Sebastian Coope & Dr. Leszek Gasieniec  
> 📹 **Demo / Presentation:** [Watch Project Video Embed](https://liverpool.instructuremedia.com/embed/ecdc0b68-ef36-4850-a924-5a1b80e6143a)

---

## 📌 Project Overview & Architecture

Moving past simple linear game environments, this project features a dynamic 3D battleground where human players actively interact with and confront multiple autonomous, adaptive AI entities. 

The application utilizes a **modular architecture** to enforce clean separation of concerns, ensuring high performance, easy maintainability, and scalability:

* **`GameManager`:** Serves as the central state orchestrator controlling the global game loop, entity initialization, state transitions, and real-time victory conditions.
* **`CombatSystem`:** Encapsulates physical collision mechanics, deterministic rule resolution, and dynamic object morphing.
* **`AIController` & `AIMovement`:** Powers independent Non-Player Characters (NPCs) utilizing a dynamic Finite State Machine (FSM) driven by proximity triggers.
* **`UIManager`:** Built using the Unity Canvas framework to handle resolution scaling, reactive real-time HUD population metrics, and menu state workflows.

---

## ⚡ Visual Walkthrough & Interface Design

### 1. Start Menu & Character Selection
Before entering the arena, the player interacts with a minimalist user interface. Using a dropdown menu, the player selects their starting base element—**Rock**, **Paper**, or **Scissors**—and initializes the arena session.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc31e53b-09fc-407a-ae57-cf6d946daa64" alt="Unity Start Menu Layout" width="700"/>
</p>

---

### 2. Live In-Game Arena Interface
Upon map initialization, the player enters the 3D battle zone. The reactive HUD continuously updates active population counts per element type in real time. Dynamic notification banners alert players when special items or speed buffs are acquired.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7eb9ad07-9cf3-4e48-853d-bb40a6764bee" alt="Unity Interactive Gameplay Viewport" width="700"/>
</p>

---

### 3. Automated End Screen Validation
When a definitive win condition is met (e.g., one element type completely converts all opposing entities), the main game loop pauses. The interface displays an end-game victory declaration alongside a seamless restart trigger to launch a new round.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b26a57b5-ef14-4931-9edf-d1e229cd2b8b" alt="Unity End Game UI Screen" width="700"/>
</p>

---

## 🛠️ Key Technical Implementations

### 1. Finite State Machine (FSM) AI System
NPC decision engines evaluate entity proximity in real time using radial bounding volumes. Entities transition adaptively across three core operational states:
* **Roaming State:** Triggers random target selection across grid coordinates using automated `NavSphere` destination algorithms.
* **Chasing State:** Acquires and aggressively pursues the nearest vulnerable target profile.
* **Fleeing State:** Calculates real-time threat metrics and executes evasion vectors away from dominant target types.

---

### 2. Algorithmic Combat Loop & State Morphing
Physical collisions within arena bounds are resolved deterministically via classic cyclic dominance rules:

$$\text{Rock} \succ \text{Scissors} \succ \text{Paper} \succ \text{Rock}$$

* **Dynamic Morphing:** Defeated entities instantly alter their internal classification (`PlayerType`) and mesh aesthetics (`Renderer.material.color`) to match the victor's profile.
* **Debounce Cooldown:** A timestamp-based collision cooldown system prevents continuous transformation loops and physics engine collision bugs.

---

### 3. Asynchronous Speed Modifiers
Power-up nodes spawn dynamically across the arena. Managed asynchronously via C# Coroutines (`IEnumerator`), picking up a modifier applies a temporary double-speed multiplier before restoring baseline movement parameters upon timer completion.

---

## 📁 Repository Directory Structure

```text
.
├── Assets/
│   └── Scripts/
│       ├── PlayerMovement.cs   # User input tracking, movement vectors, & bounds clamping
│       ├── CombatSystem.cs     # Cyclic collision evaluation engine & character morphing
│       └── AIMovement.cs       # FSM AI state machine controller (Roam / Chase / Flee)
├── start_menu.png              # UI Start Menu screenshot asset
├── gameplay.png                # Live Gameplay viewport screenshot asset
├── end_screen.png              # Victory / End screen screenshot asset
└── README.md                   # Repository documentation
