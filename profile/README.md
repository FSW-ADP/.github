# Automated Driving Project (ADP)

**Open-source building blocks for automated driving, built on ROS 2.**

The ADP modules together form the **AD Stack** (Automated Driving Stack): route planning, maneuver and motion planning, and lateral and longitudinal vehicle control. Each module lives in its own repository and can be used on its own or combined into an application, in simulation or in a real vehicle.

Everything is released under the **Apache License 2.0**.

---

## Start here: run the stack in simulation

The fastest way to see the AD Stack working is the demo application **[simCar_adpDemo](https://github.com/FSW-ADP/simCar_adpDemo)**. It clones the matching module versions, builds the stack and runs it in a [Webots](https://cyberbotics.com) simulation with a small GUI.

Prerequisites, setup and run instructions are in the **[simCar_adpDemo README](https://github.com/FSW-ADP/simCar_adpDemo#readme)**.

---

## How the project is organized

| Type | Meaning |
|---|---|
| **ADP Module** | A reusable function of the AD Stack, one repository per module. |
| **ADP Application** | A concrete use of the stack, for example in simulation or in a real vehicle. An application repository collects everything needed to reproduce that use: version-pinned module list, clone scripts, launch files and configuration. |

### ADP Modules

| Repository | Description |
|---|---|
| [route_planner](https://github.com/FSW-ADP/route_planner) | Determines the combination of map lanelets leading from the current GPS position to the goal selected in the GUI. Prepares the input for the maneuver planner. |
| [maneuver_planner](https://github.com/FSW-ADP/maneuver_planner) | Combines static route information (available lanes, speed limits) with dynamic information from sensors such as cameras (traffic sign recognition) and V2X. Provides the motion planner with an up-to-date selection of drivable lanes and areas. |
| [motion_planner](https://github.com/FSW-ADP/motion_planner) | Turns information on drivable lanes, surrounding static objects and detected vehicles into a trajectory. |
| [mpcPathControl](https://github.com/FSW-ADP/mpcPathControl) | Lateral vehicle control along a given path, using model predictive control. |
| [vehicle_control_lon](https://github.com/FSW-ADP/vehicle_control_lon) | Longitudinal vehicle control: accelerating and braking based on the speed information in the trajectory. |
| [local_tf_publisher](https://github.com/FSW-ADP/local_tf_publisher) | ROS 2 transform publisher that provides the transformation into the local coordinate system. |
| [lanelet2maps](https://github.com/FSW-ADP/lanelet2maps) | The `.osm` Lanelet2 maps used by the route planner. |
| [messages](https://github.com/FSW-ADP/messages) | ROS 2 message definitions required by the other modules and nodes. |
| [gui_car](https://github.com/FSW-ADP/gui_car) | User interface to set the desired speed and goal, and to view selected vehicle parameters while driving. |
| [webot_simulation](https://github.com/FSW-ADP/webot_simulation) | Base for simulation applications using Webots. |

### ADP Applications

| Repository | Description |
|---|---|
| [simCar_adpDemo](https://github.com/FSW-ADP/simCar_adpDemo) | Example application: the AD Stack driving a simulated car in Webots. |

---

## License

All repositories are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Each repository contains its own `LICENSE` file. Third-party components keep their own licenses.

## Safety notice

This software is provided for research and development purposes. It is **not** a certified or approved safety product and comes **without any warranty**. Anyone who uses it in a real vehicle or on public roads is solely responsible for validation, safety assessment and compliance with applicable laws and regulations.

## Contact

[contact e-mail or link]
