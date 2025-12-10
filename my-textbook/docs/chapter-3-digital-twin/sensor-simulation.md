---
sidebar_position: 4
title: 'Sensor Simulation'
---

# Sensor Simulation: LiDAR, Depth Cameras, and IMUs

For a robot to perceive the world, it needs sensors. Simulators like Gazebo and Unity allow you to create virtual sensors that produce data just like their real-world counterparts. This is essential for developing perception and navigation algorithms.

## Simulating Sensors in Gazebo

Gazebo has built-in support for a wide variety of sensors, which you can add to your robot's URDF as plugins.

### 1. IMU (Inertial Measurement Unit)

An IMU measures orientation, angular velocity, and linear acceleration. It's crucial for balance and stabilization.

**URDF Snippet for an IMU:**

You attach the IMU sensor to a link on your robot.

```xml
<gazebo reference="imu_link">
  <sensor name="my_imu" type="imu">
    <always_on>true</always_on>
    <update_rate>100</update_rate>
    <visualize>true</visualize>
    <plugin name="imu_plugin" filename="libgazebo_ros_imu_sensor.so">
      <ros>
        <namespace>/my_robot</namespace>
        <remapping>~/out:=imu/data</remapping>
      </ros>
    </plugin>
  </sensor>
</gazebo>
```

This plugin will publish `sensor_msgs/msg/Imu` messages to the `/my_robot/imu/data` topic.

### 2. LiDAR (Light Detection and Ranging)

A LiDAR sensor scans the environment with lasers to create a 2D or 3D point cloud.

**URDF Snippet for a 2D LiDAR:**

```xml
<gazebo reference="lidar_link">
  <sensor type="ray" name="my_lidar">
    <update_rate>10</update_rate>
    <visualize>true</visualize>
    <ray>
      <scan>
        <horizontal>
          <samples>360</samples>
          <resolution>1</resolution>
          <min_angle>-3.14</min_angle>
          <max_angle>3.14</max_angle>
        </horizontal>
      </scan>
      <range>
        <min>0.1</min>
        <max>12.0</max>
      </range>
    </ray>
    <plugin name="lidar_plugin" filename="libgazebo_ros_ray_sensor.so">
      <ros>
        <namespace>/my_robot</namespace>
        <remapping>~/out:=scan</remapping>
      </ros>
    </plugin>
  </sensor>
</gazebo>
```

This plugin publishes `sensor_msgs/msg/LaserScan` messages containing the distance readings.

### 3. Depth Camera

A depth camera provides an image where each pixel's value represents the distance to the object at that point.

**URDF Snippet for a Depth Camera:**

```xml
<gazebo reference="camera_link">
  <sensor type="depth" name="my_depth_camera">
    <update_rate>20.0</update_rate>
    <camera>
      <horizontal_fov>1.047</horizontal_fov>
      <image>
        <width>640</width>
        <height>480</height>
        <format>R8G8B8</format>
      </image>
      <clip>
        <near>0.1</near>
        <far>100</far>
      </clip>
    </camera>
    <plugin name="camera_plugin" filename="libgazebo_ros_camera.so">
      <ros>
        <namespace>/my_robot</namespace>
        <remapping>~/image_raw:=camera/image_raw</remapping>
        <remapping>~/depth/image_raw:=camera/depth/image_raw</remapping>
        <remapping>~/camera_info:=camera/camera_info</remapping>
      </ros>
    </plugin>
  </sensor>
</gazebo>
```

This plugin provides multiple outputs, including a standard RGB image and a depth image (as `sensor_msgs/msg/Image`).

By simulating these sensors, you can develop and test your robot's "brain" (its control and perception algorithms) long before you have to worry about hardware.
