---
sidebar_position: 3
title: 'RCLPY Python to ROS Bridge'
---

# RCLPY: The Python to ROS 2 Controller Bridge

`rclpy` is the official Python client library for ROS 2. It allows you to write ROS 2 nodes in Python, giving you a powerful and easy-to-use interface for controlling robots.

## Why Use Python for Robot Control?

- **Rapid Prototyping**: Python's simple syntax allows for quick development and iteration.
- **Rich Ecosystem**: Leverage powerful libraries like NumPy, SciPy, and TensorFlow for complex tasks like perception and planning.
- **Ease of Use**: `rclpy` abstracts away many of the complexities of ROS 2 communication.

## Building a Simple Controller

Let's build a simple controller that subscribes to a "goal position" topic and publishes motor commands. This is a common pattern in robotics.

Imagine we have a simple robot with a single joint. We want to send it a goal position, and the controller will generate the necessary commands to move the joint.

**1. The Goal Publisher (Operator's Console)**

This node sends the desired joint position.

```python
# goal_publisher.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float64

class GoalPublisher(Node):
    def __init__(self):
        super().__init__('goal_publisher')
        self.publisher_ = self.create_publisher(Float64, 'joint_goal', 10)
        # For this example, we'll just publish one goal and exit.
        # A real application might read this from a GUI or joystick.
        self.publish_goal(1.57) # Send a goal of 1.57 radians (90 degrees)

    def publish_goal(self, goal):
        msg = Float64()
        msg.data = goal
        self.publisher_.publish(msg)
        self.get_logger().info(f'Published goal: {msg.data}')
        rclpy.shutdown() # Shutdown after publishing

def main(args=None):
    rclpy.init(args=args)
    goal_publisher = GoalPublisher()
    # No spin needed as it shuts down after publishing
    goal_publisher.destroy_node()

if __name__ == '__main__':
    main()
```

**2. The Joint Controller (Robot's Brain)**

This node receives the goal and would, in a real robot, command the motor. Here, we'll just print the command.

```python
# joint_controller.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float64

class JointController(Node):
    def __init__(self):
        super().__init__('joint_controller')
        self.subscription = self.create_subscription(
            Float64,
            'joint_goal',
            self.goal_callback,
            10)
        # This publisher would send commands to the actual motor driver
        self.command_publisher_ = self.create_publisher(Float64, 'joint_command', 10)

    def goal_callback(self, msg):
        goal_position = msg.data
        self.get_logger().info(f'Received goal: {goal_position}')
        
        # --- Simple P-Controller Logic ---
        # In a real robot, you would have a control loop.
        # For simplicity, we'll just generate a proportional command.
        current_position = 0.0 # Assume we get this from a sensor
        error = goal_position - current_position
        k_p = 2.5 # Proportional gain
        
        command_msg = Float64()
        command_msg.data = k_p * error
        
        self.command_publisher_.publish(command_msg)
        self.get_logger().info(f'Publishing command: {command_msg.data}')

def main(args=None):
    rclpy.init(args=args)
    joint_controller = JointController()
    rclpy.spin(joint_controller)
    joint_controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## How It Works

1.  Run the `joint_controller.py` node first. It will start and wait for messages on the `joint_goal` topic.
2.  Run the `goal_publisher.py` node. It will publish a single message to `joint_goal` and then exit.
3.  The `joint_controller` receives the message, calculates a simple control command, and publishes it to the `joint_command` topic.

This simple example demonstrates the power of `rclpy` for bridging high-level Python logic with the real-time communication needs of a robot.
