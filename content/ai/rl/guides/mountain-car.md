# Mountain Car

<!--toc:start-->

- [Mountain Car](#mountain-car)
  - [Description](#description)
  - [The 5 Core Components of an MDP](#the-5-core-components-of-an-mdp)
  - [Terms](#terms)
  - [Sources](#sources)

<!--toc:end-->

![Mountain Car GIF](../assets/gif/mountain-car.gif)

This environment is part of the Classic Control environments which contains general information about the environment.

| Property                | Value                                            |
| ----------------------- | ------------------------------------------------ |
| Environment             | `MountainCar-v0`                                 |
| Action Space            | `Discrete(3)`                                    |
| Observation Space       | `Box([-1.2, -0.07], [0.6, 0.07], (2,), float32)` |
| Import / Initialization | `gymnasium.make("MountainCar-v0")`               |

## Description

The **Mountain Car MDP** is a deterministic MDP that consists of a car placed stochastically at the bottom of a sinusoidal valley, with the only possible actions being the accelerations that can be applied to the car in either direction. The goal of the MDP is to strategically accelerate the car to reach the goal state on top of the right hill. There are two versions of the mountain car domain in gymnasium: one with discrete actions and one with continuous.

> [!IMPORTANT]
> This version is the one with discrete actions

## The 5 Core Components of an MDP

| Component               | Meaning                                                           | In MountainCar-v0 (Gymnasium)                                                                                                   |
| ----------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **States (S)**          | All possible situations the agent can be in.                      | Continuous 2D vector: $[position, velocity]$ <br> - Position: $[-1.2, 0.6]$ <br> - Velocity: $[-0.07, 0.07]$                    |
| **Actions (A)**         | Choices the agent can make in a state.                            | Discrete set of 3 actions: <br> - 0: Accelerate left <br> - 1: Do nothing <br> - 2: Accelerate right                            |
| **Transitions \(P\)**   | Physics/rules determining the next state $s'$ given $(s,a)$.      | Deterministic physics equations: <br><br> $v_{t+1} = v_t + (a-1)\cdot f - \cos(3x_t)\cdot g$ <br><br> $x_{t+1} = x_t + v_{t+1}$ |
| **Reward \(R\)**        | Immediate scalar feedback for taking an action.                   | $-1$ per timestep until reaching the flag ($x \geq 0.5$) or hitting the 200-step limit.                                         |
| **Discount ($\gamma$)** | Value between 0 and 1 weighing future rewards vs. immediate ones. | Usually set by the solver (e.g., $\gamma = 0.99$) to encourage reaching the flag quickly.                                       |

> [!NOTE]
> $x: Position$
> $v: Velocity$
> $g: Gravity$
> $f: Force = 0.001$
> $a: Action = 0.0025$

## Terms

- MDP: **M**arkov **D**ecision **P**rocess

## Sources

- [gymnasium - Mountain Car](https://gymnasium.farama.org/environments/classic_control/mountain_car)
- [Markov Decision Process](https://www.geeksforgeeks.org/machine-learning/markov-decision-process)
- [gymnasium - Training an Agent](https://gymnasium.farama.org/introduction/train_agent)
- [Train an AI Agent to play Mountain Car with Reinforcement Learning](https://isaac-the-man.dev/posts/reinforcement-learning-mountain-car)
- [Modelling a Reinforcement Learning Agent For Mountain Car Problem Using Q – Learning With Tabular Discretization](https://ieeexplore.ieee.org/document/9972352)
- [Exploring Markov Decision Processes: A Comprehensive Survey of Optimization Applications and Techniques](https://www.igminresearch.com/articles/html/igmin210)
