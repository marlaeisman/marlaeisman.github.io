---
layout: default
title: "Perception-Driven Roll Control on Nonplanar Terrain"
permalink: /nonplanar-terrain/
# Your reflection on this project; leave empty to hide the section
reflection: |
---

# Perception-Driven Roll Control on Nonplanar Terrain (2026– )

*Ongoing PhD research. I lead the project and supervise the undergraduate researchers working on it.*

**Talk + poster:** "Efficient Fine-Tuning and Adaptation for High-Speed, Low-Latency Control of High-Dimensional Robots." *Bay Area Robotics Symposium (BARS), 2026.*

**Keywords:** RGB-D perception · sensor fusion · deep RL (PPO) · Isaac Lab · sim-to-real · convex MPC · ROS 2 · Jetson Orin · Unitree Go2W

<img src="/images/nonplanar_stack.svg" alt="Pipeline from depth camera and IMU to terrain lookahead, roll MPC, lean interface and RL locomotion policy" width="100%" style="height:auto;" />

### Goal

My [AVEC 2026 paper]({{ '/wheeled-quadruped/' | relative_url }}) used the legs to roll a wheeled quadruped's body against lateral load transfer on flat ground. This project takes the idea to ramps, cross-sloped streets and a skate park. On those surfaces the robot has to see a bank coming and lean before it reaches it.

### Approach

- **See the terrain ahead:** a depth camera fused with the IMU estimates surface bank up to 3 m ahead, onboard and in real time.
- **Plan the lean:** a fast convex MPC plans body lean ahead of time to minimize load transfer.
- **Keep the policy:** the MPC works on top of an Isaac Lab PPO locomotion policy without retraining it.

### Results so far

- 77% less cornering load transfer in simulation.
- The full perception → MPC → RL loop runs onboard a Jetson Orin, and the robot leans live while driving.

Outdoor runs on sloped streets and a skate park are underway.

**Stack:** Python, PyTorch, Isaac Lab, RSL-RL, MuJoCo, OSQP, ROS 2, Intel RealSense, NVIDIA Jetson Orin.

{% include reflection.html %}
