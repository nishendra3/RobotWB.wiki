<img src="images/rbt_animateRobot.svg" width="28"> The **Animate Robot** command opens the joint-jog panel for a robot. Each joint has one row of controls. The robot follows in the 3D view.

## Open the panel

1. Select the robot in the model tree.

   ![Robot selected in the tree](images/04_anim/an01.png)

2. Click the **Animate Robot** icon in the toolbar.

   ![Animate Robot icon](images/04_anim/an02.png)

3. The panel shows one row for each joint. There are two ways to jog: move a slider, or type a value.

   ![Robot Animator panel](images/04_anim/an03.png)

The joint limits come from the assembly joints. See *Set the joint limits* below.

## Jog with the sliders

Drag a slider to move a joint. Or click the arrow buttons at the two ends of the slider. Each click moves the joint one step. Set the step in the **Step** box at the bottom. The tooltip of each arrow button shows the joint limit.

![Sliders and Step box](images/04_anim/an04.png)

Select **Flip** to invert the jog direction of that joint in the panel.

![Flip check boxes](images/04_anim/an05.png)

## Type a value

Type a value in the **Value** column. The joint goes to that value. Units: degrees for revolute joints, millimeters for sliders.

![Value column](images/04_anim/an06.png)

## Set the joint limits

The limits are properties of each assembly joint, not of the robot object.

1. In the model tree, expand the robot assembly and open its **Joints** group. Select the joint.

   ![Joint 1 selected in the tree](images/04_anim/al01.png)

2. In the property editor, open the **Limits** group and set the limits:
   - Revolute joint: set the **Enable Angle Min** and **Enable Angle Max** boxes. Then set **Angle Min** and **Angle Max** (degrees).
   - Slider joint: set the **Enable Length Min** and **Enable Length Max** boxes. Then set **Length Min** and **Length Max** (millimeters).

   ![Limits group of the joint properties](images/04_anim/al02.png)

3. Click **Reload FPO** in the panel. The slider and the arrow tooltips show the new limits. In this example, J1 can go only to -90°.

   ![Panel row with the new limit](images/04_anim/al03.png)

A joint without enabled limits gets the default range: ±180° for a revolute joint, ±500 mm for a slider.

## Panel buttons

![Buttons at the bottom of the panel](images/04_anim/an07.png)

| Control | Function |
|---|---|
| **Step** | Jog step size in joint units (° or mm) |
| **Reset** | Set all the joints to 0 |
| **Reload FPO** | Read the robot data again (the stored joint directions and limits) and refresh the panel. The robot does not move |
| **Go Home** | Move all joints to the saved home pose |
| **Set Home** | Keep the current pose as the home pose |
| **Set Zero** | Make the current pose the zero pose ("mastering"). All joints read 0 at this pose. The limits and the home pose are relative to it. The Assembly joint dialog continues to show the raw values |

## Notes

- The panel writes the joint values to the assembly joints. The assembly solves again. Thus the pose is real, not only visual.
- The panel applies the per-joint direction that the robot keeps. A positive slider movement always turns the joint in the same direction. See [[Joint Model|Joint-Model]].
- You can also set the pose through the tool. Add a tool first ([[Define Tool|Define-Tool]]). Then pull the TCP sphere in the 3D view ([[Kinematics]]).
- To control more than one robot, see [[Multi-Robot Control|Multi-Robot-Control]].
