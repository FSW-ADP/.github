# Automated Driving Project (ADP)

**Open-source building blocks for automated driving, built on ROS 2.**

The ADP modules together form the **AD Stack** (Automated Driving Stack): route planning, maneuver and motion planning, and lateral and longitudinal vehicle control. Each module lives in its own repository and can be used on its own or combined into an application, in simulation or in a real vehicle.

Everything is released under the **Apache License 2.0**.

---

## Start here: run the stack in simulation

The fastest way to see the AD Stack working is the demo application **[simCar_adpDemo](https://github.com/Test-FSW/simCar_adpDemo)**. It clones the matching module versions, builds the stack and runs it in a [Webots](https://cyberbotics.com) simulation with a small GUI.

```bash
git clone https://github.com/Test-FSW/simCar_adpDemo.git
cd simCar_adpDemo/deploy
./clone_repos.sh          # clones all modules listed in repos.txt into colcon_ws/src
cd ../colcon_ws
colcon build
```

Then, in two terminals from the `simCar_adpDemo` folder:

```bash
# Terminal 1: simulation
source colcon_ws/install/setup.bash
ros2 launch colcon_ws/src/webot_simulation/launch/webots_simulation_launch.py
```

```bash
# Terminal 2: AD Stack with GUI and rviz
source colcon_ws/install/setup.bash
ros2 launch launch/simCar_adpDemo.launch.py
```

In the GUI, pick a goal, set a speed and press **Start**. See the [simCar_adpDemo README](https://github.com/Test-FSW/simCar_adpDemo#readme) for details and options.

### Tested environment

| Component | Version |
|---|---|
| OS | Ubuntu 22.04 |
| ROS 2 | Humble (`desktop`, Lanelet2, `gps_msgs`, `webots_ros2_driver`) |
| Simulator | Webots 2025a |
| Build | `colcon`, `rosdep` |
| Extra Python package | `pygeodesy` |

The demo was verified in a Docker container based on `nvidia/cuda:12.2.2-devel-ubuntu22.04`.

---

## How the project is organized

| Type | Meaning |
|---|---|
| **ADP Module** | A reusable function of the AD Stack, one repository per module. |
| **ADP Application** | A concrete use of the stack, for example in simulation or in a real vehicle. An application repository collects everything needed to reproduce that use: version-pinned module list, clone scripts, launch files and configuration. |

### ADP Modules

| Repository | Description |
|---|---|
| [route_planner](https://github.com/Test-FSW/route_planner) | Route planning on the map. |
| [maneuver_planner](https://github.com/Test-FSW/maneuver_planner) | Maneuver planning. |
| [motion_planner](https://github.com/Test-FSW/motion_planner) | Motion planning, provides the trajectory with speed information. |
| [mpcPathControl](https://github.com/Test-FSW/mpcPathControl) | Lateral vehicle control along a given path, using model predictive control. |
| [vehicle_control_lon](https://github.com/Test-FSW/vehicle_control_lon) | Longitudinal vehicle control: accelerating and braking based on the speed information in the trajectory. |
| [local_tf_publisher](https://github.com/Test-FSW/local_tf_publisher) | Publishes local coordinate frames (TF). |
| [lanelet2maps](https://github.com/Test-FSW/lanelet2maps) | Maps in Lanelet2 format. |
| [messages](https://github.com/Test-FSW/messages) | Shared ROS 2 message definitions. |
| [gui_car](https://github.com/Test-FSW/gui_car) | GUI to select a goal, set a speed and start the vehicle. |
| [webot_simulation](https://github.com/Test-FSW/webot_simulation) | Base for simulation applications using Webots. |

### ADP Applications

| Repository | Description |
|---|---|
| [simCar_adpDemo](https://github.com/Test-FSW/simCar_adpDemo) | Example application: the AD Stack driving a simulated car in Webots. |

---

## License

All repositories are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Each repository contains its own `LICENSE` file. Third-party components keep their own licenses.

## Safety notice

This software is provided for research and development purposes. It is **not** a certified or approved safety product and comes **without any warranty**. Anyone who uses it in a real vehicle or on public roads is solely responsible for validation, safety assessment and compliance with applicable laws and regulations.

## Contact

[contact e-mail or link]
