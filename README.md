<!-- Banner: generated with tools/make_integration_banner.py from https://github.com/AutoAPMS/auto-apms, run from this repository root:
python3 <auto-apms>/tools/make_integration_banner.py \
  --title 'ros2_control Nodes' --subtitle 'Behavior tree nodes for the controller manager' \
  --chip Controllers --chip 'Hardware components' --chip 'Interface checks' \
  --icon https://raw.githubusercontent.com/ros-controls/control.ros.org/HEAD/images/logo_ros-controls.png -o docs/banner.svg
-->
<p align="center"><img src="docs/banner.svg" alt="AutoAPMS ros2_control Nodes: Behavior tree nodes for the controller manager" width="100%"></p>


<p align="center">
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/jazzy.yaml"><img alt="Jazzy (apt)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/jazzy.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/kilted.yaml"><img alt="Kilted (apt)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/kilted.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/lyrical.yaml"><img alt="Lyrical (apt)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/lyrical.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/rolling.yaml"><img alt="Rolling (apt)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/rolling.yaml/badge.svg?branch=master"></a>
  <br>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/jazzy-source.yaml"><img alt="Jazzy (source)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/jazzy-source.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/kilted-source.yaml"><img alt="Kilted (source)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/kilted-source.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/lyrical-source.yaml"><img alt="Lyrical (source)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/lyrical-source.yaml/badge.svg?branch=master"></a>
  <a href="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/rolling-source.yaml"><img alt="Rolling (source)" src="https://github.com/AutoAPMS/auto_apms_ros2control/actions/workflows/rolling-source.yaml/badge.svg?branch=master"></a>
</p>

This package brings [ros2_control](https://control.ros.org) into [AutoAPMS](https://github.com/AutoAPMS/auto-apms) behavior trees. Its nodes cover the services of the controller manager, so a behavior can load, configure and switch controllers, manage hardware components and check interface values like any other action in the tree.

## How it fits together

```mermaid
flowchart LR
  tree["AutoAPMS behavior tree"] --> nodes["auto_apms_ros2control nodes"]
  nodes -->|"services and<br>introspection topic"| cm["Controller manager"]
  cm --> ctrl["Controllers"]
  cm --> hw["Hardware components"]
```

## What's inside

| Group | Nodes |
| :--- | :--- |
| **Switch controllers** | `SwitchController`, `ActivateController`, `DeactivateController` |
| **Controller lifecycle** | `LoadController`, `ConfigureController`, `CleanupController`, `UnloadController`, `ReloadControllerLibraries` |
| **Hardware** | `SetHardwareComponentState` |
| **Queries** | `ListControllers`, `ListControllerTypes`, `ListHardwareComponents`, `ListHardwareInterfaces` |
| **Conditions** | `CheckControllerState`, `CheckHardwareState`, `CheckInterfaceValue` (value of a state, command or reference interface within a range) |

All nodes are registered under the node manifest `auto_apms_ros2control::behavior_tree_nodes`. The ports of every node are listed in the [node reference](https://autoapms.github.io/auto-apms-guide/reference/behavior-tree-nodes#overview-auto-apms-ros2control).

- **Any controller manager:** the `controller_manager` input port selects it (default `controller_manager`). Relative, private `~/...` and fully qualified `/...` names are resolved like any ROS 2 name.
- **Robust to restarts:** if the controller manager is unreachable or does not answer within `request_timeout`, a node returns FAILURE with a throttled warning instead of stopping the tree. Derive an entry with `allow_unreachable: false` to get an exception instead.

## Usage

Reference the node manifest when registering your behavior trees:

```cmake
auto_apms_behavior_tree_register_trees(
  "behavior/my_tree.xml"
  NODE_MANIFEST
  "auto_apms_ros2control::behavior_tree_nodes"
)
```

Or derive your own entries in a node manifest with the `parent` field, for example with a fixed controller manager and default controller:

```yaml
ActivateMyController:
  parent: auto_apms_ros2control::behavior_tree_nodes.ActivateController
  topic: /my_robot/controller_manager/switch_controller
  port_default:
    activate_controllers: my_controller
```

## Supported distributions

Jazzy, Kilted, Lyrical and Rolling.

- **apt** workflows build against the released AutoAPMS packages.
- **source** workflows build against AutoAPMS `master` to catch incompatibilities before a release.

## License

Apache-2.0, see [LICENSE](LICENSE).
