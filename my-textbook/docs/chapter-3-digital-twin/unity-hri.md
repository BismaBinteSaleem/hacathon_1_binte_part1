---
sidebar_position: 3
title: 'Unity for High-Fidelity HRI'
---

# Unity for High-Fidelity Human-Robot Interaction

While Gazebo is excellent for physics simulation, Unity is a world-class game engine that excels at creating high-fidelity graphics, realistic environments, and immersive user experiences. This makes it a great choice for Human-Robot Interaction (HRI) research and applications.

## Why Unity for Robotics?

-   **Stunning Visuals**: Create photorealistic simulations, which are essential for training vision-based AI and for creating engaging user interfaces.
-   **VR/AR Integration**: Unity is a leader in the VR/AR space. You can build applications where users interact with a digital twin of your robot in virtual or augmented reality.
-   **ROS 2 Integration**: The [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) provides tools to connect your Unity simulation with your ROS 2 ecosystem.

## Setting Up the ROS-Unity Connection

The Unity Robotics Hub includes a package that lets you send and receive ROS 2 messages within a Unity C# script.

**Key Steps:**

1.  **Install the Unity Robotics Hub package** into your Unity project.
2.  **Create a ROS Connection prefab** in your scene. This object manages the connection to the ROS 2 network.
3.  **Write C# scripts** that can publish and subscribe to ROS 2 topics.

**Example: A C# Script to Subscribe to a Topic**

This script would be attached to an object in your Unity scene. It listens for `std_msgs/msg/String` messages on the "chatter" topic and logs them to the Unity console.

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Std;

public class MySubscriber : MonoBehaviour
{
    void Start()
    {
        // Get the ROS connection instance
        ROSConnection.GetOrCreateInstance().Subscribe<StringMsg>("chatter", ChatterCallback);
    }

    void ChatterCallback(StringMsg msg)
    {
        Debug.Log("Heard: " + msg.data);
    }
}
```

## Creating an Immersive HRI Scenario

Imagine you want to test how a person might react to your humanoid robot.

1.  **Import your Robot Model**: Import the visual mesh of your robot (e.g., from a `.fbx` or `.obj` file) into Unity.
2.  **Animate the Robot**: Use the ROS 2 connection to subscribe to the robot's joint states. In your C# script, update the robot model's joint rotations based on the messages you receive.
3.  **Build a Virtual Environment**: Create a realistic virtual world around the robot—a living room, a factory floor, etc.
4.  **Add a User**: If using VR, you can place a VR avatar in the scene that the user controls. The user can then walk around and interact with the virtual robot.

This setup allows you to test and develop your robot's interactive behaviors in a safe, repeatable, and visually rich environment before you need to test with a physical prototype. Unity opens the door to a new level of simulation focused on the user experience.
