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

## How It Works

1. **See.** A phone stands in for CLOiD's eyes. YOLO26 and Qwen3-VL-9B describe each scene only in ontology words, as a scene graph such as `(person, sitting on, sofa, living room)`.
2. **Track.** Changes in the scene graph become triggers such as `person.location → not visible`, which move the user FSM between activities like *drinking* and *watching TV*.
3. **Decide.** Qwen3.5-27B reads the user FSM transition and decides whether to act now, prepare a plan and wait, or cancel. When the resident moves on to the TV, it clears the cup. When they come back for the cup, it stops.
4. **Reflect.** Each night it compares the day's triggers with the execution results and writes tomorrow's user FSM.

The Node.js core (Sensing Module, Decision Agent, Execution Module) runs on Redis Streams with World State and a Neo4j graph for the ontology, the user and robot FSMs, and history. The vision and reasoning models run on one AWS EC2 g6e.2xlarge (NVIDIA L40S 48GB), reached over a Tailscale VPN.

## Highlights

- **About 1/5 of the cost.** Describing scenes with a 9B model in ontology words costs 0.51 against 2.56 for 27B with the ontology, with about 3 %p lower description accuracy (93.5% vs 96.4%).
- **More events caught in time.** With the 9B ontology, 9 of 12 events were detected within the allowed window (vs 3 for 27B ontology), with fewer false positives (6 vs 10).
- **Fits on a robot.** An 8B-class VLM needs about 5 GB of GPU memory, within the Jetson Thor (128 GB) used in robots such as 1X NEO and Atlas.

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
