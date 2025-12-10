--- 
sidebar_position: 2
title: 'ROS 2 Basics'
---

# ROS 2 Basics: Nodes, Topics, and Services

ROS 2 is a graph of processes (nodes) that communicate with each other. This communication is handled through three primary mechanisms: topics, services, and actions.

## 1. ROS 2 Nodes

A node is the smallest unit of computation in ROS 2. Think of it as a small, single-purpose program. For a humanoid robot, you might have separate nodes for:
- Reading sensor data from an IMU.
- Controlling the motors in the left leg.
- Processing camera images.
- Planning footsteps.

**Example: Creating a "Hello World" Node**

Here’s a simple Python node using `rclpy` that prints a message.

```python
# my_first_node.py
import rclpy
from rclpy.node import Node

class MyFirstNode(Node):
    def __init__(self):
        super().__init__('my_first_node')
        self.get_logger().info('Hello from my first ROS 2 node!')

def main(args=None):
    rclpy.init(args=args)
    node = MyFirstNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

To run this, you would execute `python3 my_first_node.py` in a terminal where ROS 2 has been sourced.

## 2. ROS 2 Topics

Topics are the primary way nodes communicate. They are buses over which nodes send and receive messages.

- **Publishers** send messages to a topic.
- **Subscribers** receive messages from a topic.

Many nodes can publish or subscribe to the same topic. This creates a decoupled, many-to-many communication system.

**Example: Publisher and Subscriber**

**Publisher Node:**
```python
# publisher_node.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}" ')
        self.i += 1
```

**Subscriber Node:**
```python
# subscriber_node.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')
```

## 3. ROS 2 Services

Services are used for request-response communication. This is a two-way communication where one node (the client) sends a request and waits for a response from another node (the server).

**Example: A Simple "Add Two Ints" Service**

**Service Server:**
```python
# service_server.py
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalService(Node):
    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Incoming request\na: {request.a} b: {request.b}')
        return response
```

**Service Client:**
```python
# service_client.py
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalClientAsync(Node):
    def __init__(self):
        super().__init__('minimal_client_async')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.future = self.cli.call_async(self.req)
```

This covers the fundamental communication patterns in ROS 2. In the next section, we'll see how to use Python to create a simple controller.
