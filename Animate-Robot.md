# Animate Robot

<img src="images/rbt_animateRobot.svg" width="28"> The **Animate Robot** command opens the joint-jog panel for a robot. Each joint has one row of controls. The robot follows in the 3D view.

## Controls for each joint

| Control | Function |
|---|---|
| Slider + value box | Set the joint value. Degrees for revolute joints, millimeters for sliders |
| Min / max buttons | Go to the joint limit. The tooltip shows the limit value |
| Flip checkbox | Invert the jog direction of this joint in the panel |

## Panel controls

| Control | Function |
|---|---|
| **Step** | Jog step size in joint units (° or mm) |
| **Reset** | Set all joints back to their start values |
| **Reload FPO** | Read the robot data again (for example, the stored joint directions) |
| **Go Home** | Move all joints to the saved home pose |
| **Set Home** | Keep the current pose as the home pose |
| **Set Zero** | Make the current pose the zero pose ("mastering"). All joints read 0 at this pose. The limits and the home pose are relative to it. The Assembly joint dialog continues to show the raw values |

## Notes

- The panel writes the joint values to the assembly joints. The assembly solves again. Thus the pose is real, not only visual.
- The panel applies the per-joint direction that the robot keeps. A positive slider movement always turns the joint in the same direction. See [[Joint Model|Joint-Model]].
- You can also set the pose through the tool. Add a tool first ([[Define Tool|Define-Tool]]). Then pull the TCP sphere in the 3D view ([[Kinematics]]).
