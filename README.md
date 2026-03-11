# Super Mario Bros - Academic Project
## Project Overview
This repository contains a Java-based recreation of the iconic *Super Mario Bros*, developed as a final assignment for a university course by a 5-student team. The project covers the full software development lifecycle, including UML modeling (reduced, extended, and sequence diagrams), entity abstraction, and final implementation.

The application features two distinct gameplay experiences:
1. **Classic Mode**: A faithful tribute to the original NES mechanics.
2. **Alternative Mode**: A crossover version inspired by the dark aesthetics of *DOOM*.

## Key Functionalities
* **Leaderboard System**: High scores are stored and managed using Java’s `Serializable` class for data persistence.
* **Menu Interface**: Fully functional menu navigated via keyboard inputs.
* **Gameplay Dynamics**:
    * Players start each session with 3 lives.
    * Movement is mapped to `W` (jump/up), `A` (left), and `D` (right).
    * *Note: Pipes are not accessible.*
* **End-of-Session Flow**:
    * Upon game over, players can input a 4-character name for the ranking.
    * Pressing `Enter` confirms the score and triggers the final screen.
    * From the Game Over screen, players can return to the main menu to restart or quit.
* **Adjusted Enemy Logic**: Some enemy behaviors were simplified compared to the original source material.

## Input Map
| Action | Menu Navigation | In-Game Movement |
| :--- | :--- | :--- |
| **Up / Jump** | `W` | `W` |
| **Down** | `S` | - |
| **Left** | - | `A` |
| **Right** | - | `D` |
| **Confirm / Select** | `Enter` | `Enter` |

## Technical Constraints & Known Bugs
* **Lakitu Stability**: There are unresolved issues regarding Lakitu’s behavior patterns that could not be patched before the submission deadline.
* **Visual Contrast**: In the final stages, the background colors clash with the *Buzzy Beetle* sprites, making them difficult to distinguish during gameplay.

## Running the Application
To launch the game, execute the **Launcher** class found within the `launcher` package.
