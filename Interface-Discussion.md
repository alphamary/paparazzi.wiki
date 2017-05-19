
# Discussions on the Specification of the Copter <-> ROS Interface

### Copter -> ROS

* Position (Outdoors -> GPS) (Indoors -> Reference Frame of Measurement System)
* Velocity (Ground)
* Altitude (Ground)
* Attitude (Angles against Ground)
* Acceleration ( Ground)
* Rate (Ground)
* Air Pressure (Normal Pressure)
* Motor Speeds <Thrusts>
* Sonar Values 
* Arbitrary  Sensors (Position, Time, Value Entity)

### ROS -> Copter

* Position, Heading (!Reference) (North)
* Velocity, Heading (Ground)
* Trajectory (Waypoints(Positon))
* Leds


### Interface Configuration

* Position Reference
* Limits for Actuation
* Limits for Position