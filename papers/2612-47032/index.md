# Obstacle-Aware Quadruped Dribbling with Timed-Path Planning Among Moving Obstacles

- Paper: [2612.47032](https://arxiv.org/abs/2612.47032v1)
- Authors: Trishit Mondal, Ameya D. Jagtap
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Legged robots that share space with people must cross difficult terrain, keep clear of moving objects and, in some tasks, carry an object along as they walk. Here we show that a single learned planner can serve two such skills on a quadruped: navigating obstacle courses and dribbling a soccer ball through them. The planner is a transformer that reads a short memory of onboard observations (terrain, surrounding moving objects, and the robot's own state) and outputs a timed path that specifies where to go and how fast. For navigation, a follower policy executes the path by acting in the latent space of a motion variational autoencoder trained on a gait library, which keeps every movement natural. For dribbling, a separate policy moves the ball along the path. Moving objects are perceived without object classes, through learned segmentation of moving points, Kalman tracking and a map of safe walking velocities. The planner is trained by imitating a privileged planner and then refined with reinforcement learning, and every deployed component uses onboard inputs. In simulation, the controller crosses various obstacle courses, including static barriers, moving walls, rolling balls, and pedestrians (in the form of moving cylinders), and delivers soccer balls along them. Most failures occur in contact with a moving obstacle, identifying the anticipation of moving obstacles as the main open challenge.

## Summary (pipeline, original wording)

_No summary generated._
