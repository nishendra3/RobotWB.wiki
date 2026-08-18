# Define Tool

<img src="images/rbt_definetool.svg" width="28"> The **Define Tool** command makes a Tool object on the active robot and sets its TCP (Tool Center Point). The command is available only when the document contains a robot.

To edit a tool, select it. Then start the command again. **OK** keeps the changes. **Cancel** removes them.

## Panel fields

| Field | Function |
|---|---|
| **Tool name** | Label of the new Tool object (fixed when you edit) |
| **Tool shape** | Import a shape file for the tool geometry |
| **Mass** | Tool mass |
| **Tool offset** (x, y, z, w, p, r) | Position of the tool on the robot flange |
| **TCP offset** (x, y, z, w, p, r) | Position of the TCP on the tool |

The offsets are millimeters and degrees (yaw w, pitch p, roll r).

## Function of the tool

- The Tool object calculates a world `TCP_placement` each time the robot moves.
- The 3D view shows a **sphere** at the TCP. Pull the sphere, and inverse kinematics moves the robot to it. See [[Kinematics]].
- With a tool, the kinematic chain ends at the TCP, not at the last joint frame. Trajectories and IK then aim at the TCP.
