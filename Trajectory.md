Two commands operate together. **Robot Trajectory** teaches and plays one trajectory. **Trajectory Player** plays the trajectories of all the robots on one clock.

## Robot Trajectory

<img src="images/rbt_createTraj.svg" width="28"> The command makes a Trajectory object for a robot, or opens the panel of a selected trajectory again.

- With a **trajectory** selected: the command opens its panel.
- Without a selection: the command uses the selected robot (or the only robot in the document) and makes a new Trajectory object.

### Open the panel

1. Select the robot for the new trajectory.

   ![Robot selected in the tree](images/06_Traj/tr01.png)

2. Click the **Robot Trajectory** icon in the toolbar.

   ![Robot Trajectory icon](images/06_Traj/tr01_1.png)

3. The panel opens. It has three sections: the robot and the trajectory name, the waypoint table, and the playback controls.

   ![Trajectory panel with three sections](images/06_Traj/tr02.png)

### Waypoints

The waypoint table is the center of the panel. See these pages:

- [[Waypoints|Trajectory-Waypoints]]: the table columns, the buttons, the pace units, and rows that are not valid.
- [[Teach example|Trajectory-Teach-Example]]: a short trajectory, step by step.

### Playback

![Playback section](images/06_Traj/tr02_3.png)

| Control | Function |
|---|---|
| **Play / Stop** | Start or stop the trajectory preview |
| **Scale** | Simulation speed override. It does not change the plan |
| **Loop** | Play the trajectory again and again |

The trajectory keeps the waypoints as JSON in its `WaypointsJson` property. Thus they save with the document.

### Speed and preview properties

These properties control the speeds and the path preview. Select the robot or the trajectory in the tree to see them.

| Property | On | Function |
|---|---|---|
| `PtpSpeedDefault` | Robot (Kinematics group) | Pace of a new PTP waypoint, % of the maximum speed |
| `LinSpeedDefault` | Robot (Kinematics group) | Pace of a new LIN waypoint, mm/s |
| `SpeedOverride` | Robot (Kinematics group) | Global speed scale for the plan, 1 to 100 % |
| `PreviewSamples` | Trajectory (Display group) | Path preview points for each segment |

Note the difference: **Scale** in the panel changes only the playback preview. `SpeedOverride` changes the plan and its duration.

## Trajectory Player

<img src="images/rbt_multiPanel.svg" width="28"> The **Trajectory Player** command plays the trajectories of **all** the robots in the document on one clock. The command is available when at least one trajectory has more than one waypoint.

Use it to examine multi-robot cells for time and coordination.
