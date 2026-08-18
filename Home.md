# Robot Tools

Robot Tools is an addon for [FreeCAD](https://www.freecad.org/). With it, you make robots from CAD parts, you move them, and you simulate their motion.

Robot Tools puts a standard **Assembly** in a Robot object. You make the robot from CAD parts. You move each joint with sliders. You attach a tool with a TCP. You pull the TCP in the 3D view, and inverse kinematics moves the robot. You teach trajectories and play them.

The addon installs a **global toolbar** with the name "Robot Tools Toolbar". The toolbar shows in all workbenches. You do not go to a different workbench.

## Commands

| Icon | Command | Function |
|---|---|---|
| <img src="images/rbt_createRobot.svg" width="28"> | [[Define Robot\|Define-Robot]] | Make a Robot object from CAD parts in a wizard with 4 steps |
| <img src="images/rbt_animateRobot.svg" width="28"> | [[Animate Robot\|Animate-Robot]] | Move each joint with sliders. Set the home pose and the zero pose |
| <img src="images/rbt_definetool.svg" width="28"> | [[Define Tool\|Define-Tool]] | Attach a tool to the robot and set its TCP |
| <img src="images/rbt_multiControl.svg" width="28"> | [[Multi-Robot Control\|Multi-Robot-Control]] | Control all the robots in the document from one panel |
| <img src="images/rbt_createTraj.svg" width="28"> | [[Robot Trajectory\|Trajectory]] | Teach waypoints and play them as a trajectory |
| <img src="images/rbt_multiPanel.svg" width="28"> | [[Trajectory Player\|Trajectory]] | Play the trajectories of all the robots on one clock |

## First steps

1. [[Installation]] — put the addon in your `Mod` folder.
2. [[Quick Start\|Quick-Start]] — make your first robot and move it.
3. [[Scripting API\|Scripting-API]] — control robots from Python.

## Developer documentation

- [[Architecture]] — objects, modules, and package layout
- [[Joint Model\|Joint-Model]] — BaseFrame root, joint values, per-joint direction
- [[Kinematics]] — FK/IK pipeline and the backend system

## Source and license

- Fork: https://github.com/nishendra3/RobotWB
- Upstream: https://github.com/onekk/robot_tools
- License: LGPL 2.1
