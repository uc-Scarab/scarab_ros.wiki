This is a catkin workspace containing a number of programs to communicate with the Teensy on the Scarab hexapod.

serial_coms handles all the reading to and writing from the Teensy over serial. When it receives positions from the Teensy it publishes them on the "publish_positions" topic. It also subscribes to the topic "dynamixel_control" which other scripts publish commands for the hexapod on. Then those commands are written to serial.
