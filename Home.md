This is a catkin workspace containing several programs to communicate with the Teensy on the Scarab hexapod.

serial_coms handles all the reading to and writing from the Teensy over serial. When it receives positions from the Teensy it publishes them on the "publish_positions" topic. 
It also subscribes to the topic "dynamixel_control" which other scripts publish commands for the hexapod on. Then those commands are written to serial.

both "publish_positions" and "dynamixel_control" use ROS custom messages. "publish_positions" uses positionArray which is an array of motorPosition custom messages. motorPosition's contain an id and a position. 
"dynamixel_control" uses controlTable messages which contain a motor id, command id and a value.

send_control and motiontest are scripts that publish to dynamixel_control and can be used to move motors and turn the torque on.

