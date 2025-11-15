# Launch Helpers

This page documents the Python launch utilities in `lxros.launch`.  
They simplify the creation of ROS 2 launch files using concise helper functions and predictable conventions.

For the rest of LxROS, see:
- [[LxROS Overview|Home]]
- [[Python API]]
- [[C++ API|Cpp API]]
- [[Design Notes]]

---

# 1. Goals

The LxROS launch helpers reduce boilerplate in ROS 2 launch files by providing:

- simple wrappers around common launch patterns  
- consistent parameter and remapping handling  
- shortcuts for RViz, xacro-based robot descriptions, and package-relative paths  
- clean grouping of nodes under namespaces  

These helpers do *not* replace `launch` or `launch_ros`, but provide thin, predictable shortcuts.

---

# 2. Overview of Module

Import:

```python
from lxros.launch import (
    launch,
    node,
    group,
    include,
    params,
    robot_description,
    rviz,
)
```

Each helper returns the appropriate `launch` or `launch_ros` action.

---

# 3. Creating Launch Files

A typical launch file using LxROS helpers:

```python
from lxros.launch import launch, node

def generate_launch_description():
    return launch(
        node(
            name="talker",
            package="my_pkg",
            executable="talker_node",
            params={"rate": 10},
        ),
        node(
            name="listener",
            package="my_pkg",
            executable="listener_node",
        )
    )
```

`launch(...)` returns a `LaunchDescription`.

---

# 4. `launch(...)`

```python
launch(*actions, description=None) -> LaunchDescription
```

- Wraps a list of launch actions into a `LaunchDescription`.
- Optional textual description field.

Example:

```python
return launch(
    node(...),
    node(...),
    description="Two-node demo"
)
```

---

# 5. Nodes: `node(...)`

Primary helper for creating ROS 2 nodes.

```python
node(
    name,
    package,
    executable,
    *,
    namespace=None,
    remap=None,
    params=None,
    args=None,
    output="screen",
    respawn=False,
    env=None,
    **kwargs,
) -> launch_ros.actions.Node
```

## 5.1 Remapping

`remap` may be:

- a dict: `{"from": "to"}`
- a list of `(from, to)` tuples  

Examples:

```python
node(..., remap={"scan": "robot1/scan"})
node(..., remap=[("cmd_vel", "robot1/cmd_vel")])
```

## 5.2 Parameters

`params` may be:

- a Python dict  
- a YAML path or substitution  
- a list mixing dicts and paths  

Examples:

```python
node(..., params={"use_sim_time": True})
node(..., params="config/params.yaml")
node(..., params=[{"gain": 5}, "robot.yaml"])
```

Internally normalized to a list of parameter sources.

## 5.3 CLI Arguments

`args` may be a string or a list of strings:

```python
node(..., args="--verbose")
node(..., args=["--mode", "fast"])
```

---

# 6. Grouping: `group(namespace, *actions)`

```python
group(namespace, *actions) -> GroupAction
```

Groups multiple launch actions together, optionally pushing a namespace.

Example:

```python
group(
    "robot1",
    node(...),
    node(...),
)
```

Equivalent to inserting a `PushRosNamespace("robot1")` followed by the actions.

Used for multi-robot launch files.

---

# 7. Including Other Launch Files: `include(...)`

```python
include(
    pkg: str,
    launch_file: str,
    *,
    args: Optional[Mapping[str, Any]] = None,
) -> IncludeLaunchDescription
```

Include a launch file from another package.

Example:

```python
include(
    "franka_fr3_moveit_config",
    "moveit.launch.py",
    args={"robot_ip": "192.168.1.1", "use_fake_hardware": "false"},
)
```

Resolves the file via:

```python
FindPackageShare(pkg) / launch_file
```

---

# 8. Parameter File Helper: `params(...)`

```python
params(source, *, pkg=None) -> ParamLike
```

- If `source` is a dict, return it unchanged.
- If `source` is a string:
  - if `pkg` is provided → resolve inside the package share
  - else → resolve relative to this launch file’s directory

Examples:

```python
params("config.yaml")
params("config.yaml", pkg="my_robot_bringup")
params({"gain": 0.3})
```

Used inside a `node` call:

```python
node(..., params=params("my_params.yaml"))
```

---

# 9. Robot Description Helper: `robot_description(...)`

Convenience wrapper for building a `robot_description` parameter from xacro.

```python
robot_description(
    xacro_path: str,
    *,
    pkg=None,
    mappings=None,
    param="robot_description",
) -> dict
```

Example:

```python
node(
    "robot_state_publisher",
    "robot_state_publisher",
    "robot_state_publisher",
    params=robot_description(
        "urdf/robot.urdf.xacro",
        pkg="my_robot_description",
        mappings={"prefix": "arm_"},
    ),
)
```

Builds:

```python
{"robot_description": Command(["xacro", resolved_path, "prefix:=arm_"])}
```

---

# 10. RViz Helper: `rviz(...)`

```python
rviz(
    config=None,
    *,
    pkg=None,
    name=None,
    namespace=None,
) -> Node
```

Creates a ROS 2 node:

```python
package="rviz2"
executable="rviz2"
arguments=["-d", config_path]   # if config provided
```

Examples:

```python
rviz()  # plain rviz

rviz("config/view.rviz", pkg="my_robot_bringup")

rviz("robot.rviz", pkg="my_pkg", name="my_rviz")
```

---

# 11. Path Helpers (Internal)

Two internal utilities simplify path handling:

```python
_pkg_path(pkg, relpath)     # path inside package share
_here_path(relpath)         # path relative to this launch file directory
```

Used by `include`, `params`, `robot_description`, and `rviz`.

---

# 12. Summary

The launch helpers provide:

- concise node declarations  
- uniform remap + parameter handling  
- grouping under namespaces  
- ROS package-relative include utilities  
- simple robot description + RViz helpers  

They aim to make launch files readable and uniform, reducing repetitive patterns that students often struggle with.

Next recommended page: [[Examples]].