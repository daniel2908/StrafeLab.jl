# StrafeLab.jl

![Julia](https://img.shields.io/badge/Julia-9558B2?style=for-the-badge&logo=julia&logoColor=white)
![CUDA.jl](https://img.shields.io/badge/CUDA.jl-76B900?style=for-the-badge)
![Reinforcement Learning](https://img.shields.io/badge/Reinforcement_Learning-4063D8?style=for-the-badge)
![Experimental](https://img.shields.io/badge/Status-Experimental-CB3C33?style=for-the-badge)
### bhop_ambience backwards style (22.91s)

![Ambience Run](./StrafeLab_bhop_ambience_22.91s_comp.gif)

### bhop_cks_easy model invented half-beat (57.94s)

![CKS Easy Run](./StrafeLab_bhop_cks_easy_57.94s_comp.gif)

### Learning Source engine movement

*An experiment in reinforcement learning and high-skill movement.*

So far its fun to see what styles the agent discovers, I've yet to see it converge on a style that looks human but that why this is fun.
Originally, I wanted it to bhop in normal autohop, but in a simulation with decompiled .bsp map files it does not need to see, so it develops cool styles like a half-beat q3 thingie on cks_easy.

So far, navigation and making decent time is the most difficult part of this. It learned how to finish the map and air-strafe fairly quickly, within 1 million iterations.
Its not even close to top100 time on any map.

---

## The idea

Bunnyhopping looks simple until you try to do it well. Speed depends on precisely timed inputs, air acceleration, camera movement, and a constant stream of tiny corrections. Players learn these interactions through practice, often without consciously calculating them.

**Can an agent learn to do the same?**

StrafeLab is a Julia-first research playground for training neural agents to acquire, generalize, and optimize movement skills in physics-based first-person games.

Rather than hard-coding optimal strafe sequences or replaying human runs, the goal is to investigate whether an agent can develop useful control strategies through experience.

The project currently focuses on Source engine bunnyhopping, using accelerated physics simulation for training and eventually Momentum Mod for real-game evaluation.

## Training

Training is divided into three broad research objectives:

### 1. Movement

Learn the fundamentals of movement physics:

- Ground acceleration and prestrafing
- Air strafing and directional control
- Momentum preservation
- Jump timing and autohopping
- Landing control and braking

Movement should eventually become a transferable skill rather than something the agent needs to relearn on every map.

### 2. Navigation

Learn to apply movement skills to unfamiliar environments. This includes identifying reachable platforms, navigating obstacles, skipping unnecessary landings, and connecting individual jumps into reliable full-course runs.

### 3. Speedrunning

Once the agent can reliably complete a map, investigate how far its performance can be optimized through improved racing lines, momentum management, alternative routes, and more efficient strafing.

The long-term goal is to challenge competitive human times.

## Current progress

The experimental agent has learned to complete multiple bunnyhop maps, including bhop_cks_easy and bhop_ambience.

Preliminary results include:

- Emergent strafing strategies without human demonstrations in the curriculum-based training experiments.
- Transfer of pretrained movement knowledge between maps.
- Horizontal speeds exceeding 1,200 units per second.
- Independent discovery of platform skips.
- Full-course completion and subsequent time optimization.

Current results are obtained in simulation and have not yet been validated against the live Momentum Mod client.

## Implementation

- Julia-based reinforcement learning
- CUDA-accelerated neural network training
- Discrete soft actor-critic with a REDQ-style critic ensemble
- Up to 256 parallel training environments
- Physics simulation at 100 Hz
- Goal-conditioned policies
- Mastery-based curriculum learning
- Physics-derived auxiliary air acceleration objectives
- Experience replay and successful trajectory retention
- Geometry-aware platform reachability
- Trajectory recording and analysis

The simulation backend builds upon the open-source
[cs-movement](https://github.com/unsurf/cs-movement) project.

## Simulation to Momentum Mod

Training directly in Momentum Mod is computationally expensive and limits the rate at which experience can be collected.

Instead, StrafeLab uses a physics simulator to accelerate experimentation and collect experience across parallel environments.

The eventual goal is to deploy trained policies in the actual game, investigate discrepancies between simulated and real movement, and evaluate how well learned skills transfer.

## Aspirations :)

| Movement | Questions worth investigating |
| --- | --- |
| Bunnyhopping / air strafing | Can an agent learn movement skills that generalize across unfamiliar maps? |
| Normal, HSW, and sideways | Can different movement strategies emerge naturally? |
| Speedrunning | Can a learned policy outperform experienced human players? |
| Surf | Can a trained controller adapt to ramp-based movement? |
| DeFRaG / CPMA | What transfers between related Quake-family movement physics? |
| Rocket jumping | Can an agent coordinate aiming, firing, and movement to learn weapon-assisted jumps? |

These are research directions, not a list of completed features.

## Project status

StrafeLab is experimental and under active development. The training architecture, observation space, reward functions, and transfer-learning methodology continue to evolve.

---

**Special thanks to the Julia clan, the cs-movement contributors,
and the Momentum Mod devs :).**
