---
sidebar_position: 4
title: 'Introduction to URDF'
---

# Introduction to URDF for Humanoid Robots

URDF (Unified Robot Description Format) is an XML format used in ROS to describe all elements of a robot. Think of it as a blueprint for your robot's physical structure.

## Core Components of a URDF

A URDF file describes the robot in terms of **links** and **joints**.

-   **`<link>`**: A link is a rigid part of the robot, like a limb or a sensor casing. It has physical properties like mass, inertia, and a visual representation.
-   **`<joint>`**: A joint connects two links and defines how they can move relative to each other.

### Key Joint Types

-   **`revolute`**: A hinge joint that rotates around a single axis (e.g., an elbow or knee).
-   **`continuous`**: Similar to revolute, but without limits (e.g., a wheel).
-   **`prismatic`**: A sliding joint that moves along an axis (e.g., a piston).
-   **`fixed`**: A joint that doesn't allow any motion. It rigidly connects two links.

## Simple Example: A Two-Link Arm

Let's model a simple arm with two links connected by a revolute joint.

```xml
<!-- my_robot.urdf -->
<robot name="simple_arm">

  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <cylinder length="0.6" radius="0.2"/>
      </geometry>
    </visual>
  </link>

  <!-- Arm Link -->
  <link name="arm_link">
    <visual>
      <geometry>
        <box size="0.8 0.1 0.1"/>
      </geometry>
      <origin xyz="0.4 0 0" rpy="0 0 0"/>
    </visual>
  </link>

  <!-- Shoulder Joint -->
  <joint name="shoulder_joint" type="revolute">
    <parent link="base_link"/>
    <child link="arm_link"/>
    <origin xyz="0 0 0.3"/>
    <axis xyz="0 1 0"/>
    <limit lower="-1.57" upper="1.57" effort="10" velocity="1.0"/>
  </joint>

</robot>
```

### Breakdown of the Example

1.  **`<robot name="simple_arm">`**: The root element of the URDF.
2.  **`base_link`**: The first link. We give it a simple cylindrical shape for its visual representation.
3.  **`arm_link`**: The second link, represented by a box. The `<origin>` tag within `<visual>` shifts the box's geometry relative to the link's origin.
4.  **`shoulder_joint`**: This connects `base_link` (the `parent`) to `arm_link` (the `child`).
    -   `type="revolute"`: It's a hinge joint.
    -   `<origin xyz="0 0 0.3"/>`: The joint is located 0.3 meters up from the `base_link`'s origin.
    -   `<axis xyz="0 1 0"/>`: The joint rotates around the Y-axis.
    -   `<limit>`: Defines the joint's motion limits (in radians).

## Visualizing the URDF

You can use tools like RViz in ROS 2 to visualize your URDF file. This helps you verify that your robot's structure is defined correctly.

To do this, you would typically create a small ROS 2 package that launches `robot_state_publisher` and `joint_state_publisher`, which are nodes that read the URDF and publish the robot's state to be visualized.

URDF is a fundamental tool for both simulation and real-world robot operation. It provides a common language for a wide range of robotics software to understand your robot's physical form.
