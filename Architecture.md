RoboJackets IGVC’s software is built on top of the Robot Operating System (ROS). ROS manages the interactions between all of the components of this system. ROS abstracts the software into modules called nodes that follow object-oriented principles; each one has a single specific responsibility in the context of the whole system. The nodes communicate with each other using topics, which asynchronously publish and advertise data that nodes can subscribe to. This scheme leads to the following workflow for all ROS nodes:

1. Take in data, either directly from devices through serial port reads or from other nodes through topic subscriptions.
1. Apply an algorithm to the data, either to analyze or modify it.
1. Report the new data to another ROS topic. Somes nodes also write their data to a device, e.g. motor controller.

Every ROS node in IGVC’s software follows this pattern. Further, the general architecture of the system can also be described using this outline. The following figure is a simplified visualization of the software architecture.
