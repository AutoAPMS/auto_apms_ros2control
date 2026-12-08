<!-- Banner: generated with tools/make_integration_banner.py from https://github.com/AutoAPMS/auto-apms, run from this repository root:
python3 <auto-apms>/tools/make_integration_banner.py \
  --title 'ros2_control Nodes' --subtitle 'Behavior tree nodes for the controller manager' \
  --chip Controllers --chip 'Hardware components' --chip 'Interface checks' \
  --icon https://raw.githubusercontent.com/ros-controls/control.ros.org/HEAD/images/logo_ros-controls.png -o docs/banner.svg
-->
<p align="center"><img src="docs/banner.svg" alt="AutoAPMS ros2_control Nodes: Behavior tree nodes for the controller manager" width="100%"></p>

This repository holds ROS 2 packages enabling behavior-based ROS 2 applications for the [ros2_control](https://control.ros.org) framework. This implementation adopts the [AutoAPMS](https://github.com/AutoAPMS/auto-apms) framework and provides behavior tree nodes covering all services offered by the controller manager.

## Behavior tree node reference

The reference documentation for all behavior tree node plugins from this repo can be found under [Behavior Tree Nodes > auto_apms_ros2control](https://autoapms.github.io/auto-apms-guide/reference/behavior-tree-nodes#overview-auto-apms-ros2control).

## Usage in downstream packages

All nodes resolve the targeted controller manager from the `controller_manager` input port (default: `controller_manager`, following the standard ROS 2 name expansion rules — relative, private `~/...` and fully qualified `/...` names are all supported). The registrations are installed as the node manifest resource `auto_apms_ros2control::behavior_tree_nodes`, so downstream packages can either

1. reference the manifest directly when registering behavior trees:

   ```cmake
   auto_apms_behavior_tree_register_trees(
       "behavior/my_tree.xml"
       NODE_MANIFEST
       "auto_apms_ros2control::behavior_tree_nodes"
   )
   ```

2. or derive customized registrations in their own node manifest using the `parent` field:

   ```yaml
   ActivateMyController:
     parent: auto_apms_ros2control::behavior_tree_nodes.ActivateController
     topic: /my_robot/controller_manager/switch_controller
     port_default:
       activate_controllers: my_controller
   ```
