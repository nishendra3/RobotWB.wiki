# Trajectory

Two commands operate together. **Robot Trajectory** teaches and plays one trajectory. **Trajectory Player** plays the trajectories of all the robots on one clock.

## Robot Trajectory

<img src="images/rbt_createTraj.svg" width="28"> The command makes a Trajectory object for a robot, or opens the panel of a selected trajectory again.

- With a **trajectory** selected: the command opens its panel.
- Without a selection: the command uses the selected robot (or the only robot in the document) and makes a new Trajectory object.

### Add waypoints

| Button | Function |
|---|---|
| **Teach** | Record the current pose of the robot as a waypoint |
| **Pick 3D** | Click model geometry in the 3D view to add waypoints |
| **Add XYZ** | Type the coordinates for a new waypoint (X, Y, Z, Yaw, Pitch, Roll — robot coordinates) |

Tip: set the pose with [[Animate Robot|Animate-Robot]] or pull the TCP sphere. Then click **Teach**.

### Edit waypoints

The table shows each waypoint with its name, mode, motion type, pace, and pose.

| Button | Function |
|---|---|
| **Up / Down** | Move the selected waypoint in the sequence |
| **Delete** | Remove the selected waypoint |
| **Go to** | Move the robot to the selected waypoint |
| **Update** | Record the current pose into the selected waypoint |

Each waypoint has a mode (**Joint** or **Cartesian**) and a motion type (**PTP** = point-to-point in joint space, **LIN** = linear in Cartesian space).

### Playback

| Control | Function |
|---|---|
| **Play / Stop** | Start or stop the trajectory preview |
| **Scale** | Simulation speed override. It does not change the plan |
| **Loop** | Play the trajectory again and again |

The trajectory keeps the waypoints as JSON in its `WaypointsJson` property. Thus they save with the document.

## Trajectory Player

<img src="images/rbt_multiPanel.svg" width="28"> The **Trajectory Player** command plays the trajectories of **all** the robots in the document on one clock. The command is available when at least one trajectory has more than one waypoint.

Use it to examine multi-robot cells for time and coordination.
