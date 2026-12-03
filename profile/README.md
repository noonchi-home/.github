# NOONCHI

**Agentic FSM for Proactive Home Robot**  
LG Electronics × Hanyang University · Software Engineering 26-2

![NOONCHI poster](poster-2026-12-03.png)

> **When should a home robot help first?**

The resident has left the dining table and the cup is still there. If the robot clears it right away, it may take a cup the resident meant to use again. If it asks every time, the resident has to answer whenever anything is tidied. The robot has to know what it can check for itself and when it should ask.

**NOONCHI tracks a user FSM with a home-robot ontology, and an agent decides the robot's action from events and context.** It is a prototype of the decision system for LG's home robot CLOiD.

| | Idea | What it means |
|---|---|---|
| 01 | **Home-robot ontology** | The VLM, the FSM and the agent share one vocabulary, so they connect without translation and every decision leaves its evidence. |
| 02 | **User FSM** | The FSM models the state of the person who lives in the home, not the robot or the objects, and the robot's actions follow from it. |
| 03 | **Proactive decision** | The agent reads the scene graph, decides when and how to help before being asked, and adjusts to the situation. |
| 04 | **Self-reflection** | Every night the agent reviews help that went wrong and fixes the conditions and timers of the user FSM. |

## Quick Links

| Link | Contents |
|---|---|
| [Code](https://github.com/noonchi-home/noonchi) | Architecture, implementation, and evaluation |
| [Wiki](https://noonchi-home.github.io/wiki/) | Project documentation |

## Team

| Name | Email | GitHub |
| --- | --- | --- |
| Jeong-O Heo | [hjo0225@hanyang.ac.kr](mailto:hjo0225@hanyang.ac.kr) | [hjo0225](https://github.com/hjo0225) |
| Jihun Shin | [szhszh0221@gmail.com](mailto:szhszh0221@gmail.com) | [jihoon0221](https://github.com/jihoon0221) |
| Seokjun Park | [david1127@hanyang.ac.kr](mailto:david1127@hanyang.ac.kr) | [seokjoon1127](https://github.com/seokjoon1127) |
| Junhyeong Kim | [humbahumba65@hanyang.ac.kr](mailto:humbahumba65@hanyang.ac.kr) | [junhyung65](https://github.com/junhyung65) |
