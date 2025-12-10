---
sidebar_position: 2
title: 'Physics Simulation in Gazebo'
---

# Physics, Gravity, and Collision in Gazebo

Gazebo is a powerful 3D robotics simulator that integrates seamlessly with ROS. It's particularly strong in simulating realistic physics, making it an ideal choice for testing control algorithms before deploying them on a physical robot.

## Setting Up a World

In Gazebo, your robot exists within a "world" file (`.world`). This is an XML file that defines the environment, including lighting, physics properties, and static objects.

A simple world file looks like this:

```xml
<!-- my_world.world -->
<sdf version="1.7">
  <world name="default">
    <!-- Set up the physics engine -->
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
    </physics>

    <!-- Global light source -->
    <include>
      <uri>model://sun</uri>
    </include>

    <!-- A ground plane -->
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <!-- Set gravity -->
    <gravity>0 0 -9.8</gravity>

  </world>
</sdf>
```

### Key Elements:

-   **`<physics>`**: Defines the physics engine (e.g., ODE, Bullet) and its parameters. `max_step_size` and `real_time_update_rate` are important for simulation fidelity.
-   **`<gravity>`**: Sets the gravity vector. `0 0 -9.8` simulates Earth's gravity.
-   **`<include>`**: Lets you add pre-defined models, like a sun and a ground plane.

## Spawning Your Robot

You can add your robot to the world by including its URDF file. Gazebo uses the URDF to generate a simulated version of your robot with corresponding physical properties.

You would typically create a ROS 2 launch file to start Gazebo with your world and spawn the robot model.

**Example Launch File Snippet:**

```python
# my_robot_launch.py
from launch_ros.actions import Node
from launch import LaunchDescription
from launch.actions import ExecuteProcess

def generate_launch_description():
    return LaunchDescription([
        # Start Gazebo with your world
        ExecuteProcess(
            cmd=['gazebo', '--verbose', 'my_world.world', '-s', 'libgazebo_ros_init.so'],
            output='screen'
        ),

        # Spawn the robot from its URDF
        Node(
            package='gazebo_ros',
            executable='spawn_entity.py',
            arguments=['-topic', 'robot_description', '-entity', 'my_robot'],
            output='screen'
        ),
    ])
```

## Collision Modeling

For Gazebo to simulate collisions correctly, you need to add a `<collision>` tag to your URDF links, alongside the `<visual>` tag.

```xml
<link name="arm_link">
  <visual>
    <geometry>
      <box size="0.8 0.1 0.1"/>
    </geometry>
  </visual>
  
  <collision>
    <geometry>
      <box size="0.8 0.1 0.1"/>
    </geometry>
  </collision>

  <inertial>
    <mass value="1.0" />
    <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1" />
  </inertial>
</link>
```

-   The **`<collision>`** geometry is what the physics engine uses to calculate forces and contacts. It's often a simpler shape than the visual geometry to speed up calculations.
-   The **`<inertial>`** tag is also critical. It defines the link's mass and inertia matrix, which are essential for realistic dynamic simulation.

Gazebo provides a safe and effective environment to test how your robot will behave under real-world physical forces.
