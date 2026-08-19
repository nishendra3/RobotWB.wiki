Part of the [[Trajectory]] panel. This page tells you how to add, examine, and correct waypoints.

## The panel sections

The top section shows the robot and the name field of the trajectory.

![Robot and name field](images/06_Traj/tr02_1.png)

The middle section is the waypoint table. Each waypoint is one row.

![Waypoint table](images/06_Traj/tr02_2.png)

The table has these columns:

![Table columns](images/06_Traj/tr03.png)

| Column | Content |
|---|---|
| **Name** | Name of the waypoint |
| **Mode** | Target data: **Joint** values or **Cartesian** pose |
| **Motion** | **PTP** = point-to-point in joint space. **LIN** = linear in Cartesian space |
| **Pace** | The speed value for the segment |
| **Unit** | The unit of the pace, see below |
| **Pose** | The recorded position |

## Add waypoints

![Buttons below the table](images/06_Traj/tr02_2_1.png)

| Button | Function |
|---|---|
| **Teach** | Record the current pose of the robot as a waypoint |
| **Pick 3D** | Click model geometry in the 3D view to add waypoints |
| **Add XYZ** | Type the coordinates for a new waypoint (X, Y, Z, Yaw, Pitch, Roll, in robot coordinates) |

Tip: set the pose with [[Animate Robot|Animate-Robot]] or pull the TCP sphere. Then click **Teach**.

## Edit waypoints

| Button | Function |
|---|---|
| **Up / Down** | Move the selected waypoint in the sequence |
| **Delete** | Remove the selected waypoint |
| **Go to** | Move the robot to the selected waypoint |
| **Update** | Record the current pose into the selected waypoint |

## Set the mode, the motion, and the pace

A valid waypoint row shows its settings in dropdown lists.

![Valid waypoint row](images/06_Traj/t4.png)

Select the motion type for each waypoint: **PTP** or **LIN**.

![Motion dropdown with PTP and LIN](images/06_Traj/t6.png)

The pace of a new waypoint comes from the robot's speed properties (`PtpSpeedDefault`, `LinSpeedDefault`). See [[Trajectory]].

The unit of the pace changes with the motion type:

- **LIN**: speed in `mm/s`, or time in `sec`.

  ![LIN units](images/06_Traj/t6_1.png)

- **PTP**: percent of the maximum speed (`%`), or time in `sec`.

  ![PTP units](images/06_Traj/t6_2.png)

## Waypoints that are not valid

A red row shows a waypoint that is not valid.

![Red row](images/06_Traj/tr05.png)

Hold the pointer above the row. The tooltip shows the cause, for example a joint limit or a speed that is not sufficient.

![Tooltip with the cause](images/06_Traj/t3.png)

Back: [[Trajectory]] · Next: [[Teach example|Trajectory-Teach-Example]]
