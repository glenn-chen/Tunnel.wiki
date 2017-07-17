Welcome to the Tunnel wiki!

## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the game is to get the character to the end of the tunnel without hitting the walls of the tunnel.

#### Gameplay Mechanics
The player will be moving through a tunnel at a fixed horizontal velocity, and must get to the end of the tunnel by changing some part of how the character moves. If the player touches the walls of the tunnel, he will be forced to restart the level.

#### Level Design
A typical level would take 15-25 seconds on a perfect run and would have many curves in the tunnel. The player will only be able to control one aspect of their character at a time. Different levels will force the player to control the character in different ways. Some levels may have different sections with different controls. The controls will be vertical position, vertical acceleration, and velocity reversal.

[Back to top ^](#)

---

### Technical

#### Scenes
* Main menu scene
* Level selection scene
* Game scene

#### Controls/Input
The player slides their finger or taps the screen, which controls different aspects of their character depending on the level.

#### Classes/SKS
* Classes
  * MainMenu, GameScene
* SKS
  * each level will have its own SKS file
  * main menu, level selection

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your game_
* Think of possible control schemes and level designs

#### Week 2
_finishing a playable build_
* Implement a couple control schemes [1 day]
* Make basic levels and tutorials for controls [3 days]
* Let people test game and collect feedback [2 hours]
* Change stuff based on feedback [3 hours]
* Create main menu [1 hour]

#### Week 3
* Implement float control scheme [2 hours]
* Make tutorial and a couple test levels for float [4 hours]
* Create basic levels for float [2 days]
* Make advanced levels for position and tap [3 days]

#### Week 4
* Make ~5 levels for each control [3 days]
* Create the level selection screen [3 hours]

#### Week 5
_starting the polish_
* Make 10 levels for each control [5 days]

#### Week 6
_submitting to the App Store_
* Find edge cases and debug [2 days]
* Add art [2 days]

[Back to top ^](#)