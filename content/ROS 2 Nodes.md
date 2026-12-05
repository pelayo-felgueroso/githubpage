## Explanation

A **Node** is a program that performs a specific task within a ROS 2 application. A node should have a single responsibility.

A ROS 2 application usually consists of multiple nodes organised into [[ROS 2 Packages]]. Each node can be started independently and communicates with other nodes through ROS 2 mechanisms.

For example, a robot application could have a camera driver node that retrieves images from a camera and an image processing node that analyses them. A motion planning node could then use this information to calculate the robot's movement, while a hardware control node sends commands to the motors.

Each node handles a specific part of the application, making the overall system easier to develop, test and maintain.

Nodes also make the application more robust. When nodes run in separate processes, a failure in one node does not normally cause the others to crash. This allows you to test new functionality without directly affecting critical parts of the system.

Another important feature is that ROS 2 is language-independent. For example, one node can be written in Python and another in C++, and they can still communicate with each other.
## Resources

_Learn more from external sources._
- [ROS 2 for Beginners (ROS Jazzy - 2026)](https://www.udemy.com/course/ros2-for-beginners)
## Related concepts

_Explore the knowledge network._

- [[ROS 2]]
    
- [[ROS 2 Packages]]