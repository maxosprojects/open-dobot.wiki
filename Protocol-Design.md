#Protocol Design

##Requirements
Protocol must:
- acknowledgement of receipt of command
- command cancellation
- emergency actions
- command bufferring and buffer dropping
- provide both low-level (step) and mid-level (step tuples, sequences, etc.) commands for different kinds of applications
- be simple enough for applications to implement
- have reference application implementation in C++, Python, Java and other languages, as well as ROS node (implementing geometry messages http://wiki.ros.org/geometry_msgs)
