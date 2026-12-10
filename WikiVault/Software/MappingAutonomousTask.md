# Mapping & Autonomous Task

Draft summary (version 1.0, last updated 5 June 2026) of the Australian Rover Challenge 2026 Mapping & Autonomous task requirements, from the Control Systems team's notes. Check the official rules before relying on any of this.

Total points: 125

Task Points: 100

Efficiency Multiplier: 25 points

RQ12.3 - Explore a new area given a rudimentary map, contains a series of landmarks that require imaging in more detail.

- Navigate to the landmarks without human intervention.
- Construct a larger-scale map of the arena with determined locations of the landmarks highlighted, either autonomously or under operator control.

RQ12.4 - Outputs must be dervived from data collected by the rover during only the task.

RQ12.5 - Exploration task prohibits manual rover repositioning.

RQ12.6.2 - During the start of the autonomous phase the base station team members shall interact with the controls **only before** the rover has moved for the first time.

RQ12.6.2.1 - All interactions (even things that do not directly influence the rover, like repositioning GUI windows) count as interacting with controls and are forbidden in the autonomous phase once the rover has moved for the first time.

RQ12.6.2.3 - initialise the rover, and its autonomous subsystems, perform brief in-situ calibration like adjusting, camera exposure, set up the base station displays as required

RQ12.6.2.4 - If an intervention is called, the task moves to the non-autonomous phase.

RQ12.6.2.5 - Avoid collision with supply caches and/or artificial obstacles.

RQ12.6.2.6 - E-STOP must be immediately pressed if the rover leaves the arena bounds.

RQ12.7 - Rover entirely exits the starting square (which will be on the ground, not on the lander) autonomously.

RQ12.8 - Autonomous Landmark navigation

![Australian Rover Challenge 2026 Mapping & Autonomous arena map, 1 m grid, landmarks marked](../images/arch-2026-mapping-autonomous-arena.png)
