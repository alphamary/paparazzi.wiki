## Message type


topic - /copters/<copter_id>/name

1) /copters/1/velocity - ### geometry_msgs/Twist

			geometry_msgs/Twist
				geometry_msgs/Vector3 linear
				  float64 x
  				  float64 y
				  float64 z
				geometry_msgs/Vector3 angular
				  float64 x
				  float64 y
 				  float64 z
2) /copters/1/position - ### geometry_msgs/Pose

                         geometry_msgs/Pose     
				geometry_msgs/Point position
 			 	  float64 x
				  float64 y
			          float64 z
				geometry_msgs/Quaternion orientation
				  float64 x
				  float64 y
				  float64 z
				  float64 w
###  geometry_msgs/PoseStamped

std_msgs/Header header
  uint32 seq
  time stamp
  string frame_id
geometry_msgs/Pose pose
  geometry_msgs/Point position
    float64 x
    float64 y
    float64 z
  geometry_msgs/Quaternion orientation
    float64 x
    float64 y
    float64 z
    float64 w

### geometry_msgs/PointStamped

std_msgs/Header header
  uint32 seq
  time stamp
  string frame_id
geometry_msgs/Point point
  float64 x
  float64 y
  float64 z


3) Altitude
		
4) Attitude :            geometry_msgs/Quaternion quaternion

  				float64 x
  				float64 y
  				float64 z
  				float64 w

5) acceleration:
			### geometry_msgs/Accel

				geometry_msgs/Vector3 linear
  					float64 x
  					float64 y
  					float64 z
				geometry_msgs/Vector3 angular
  					float64 x
  					float64 y
  					float64 z

6) Rate, Air Pressure, Motor Speeds, Sonar Values, Arbitrary Sensors : 
			 sensor_msgs/sensor_device
				
				std_msgs/Header header
  					uint32 seq
  					time stamp
  					string frame_id
				float64 sensor_device1
				float64 variance

ROS -> copter 
1) Position : 
 			geometry_msgs/Pose
2) velocity :
			geometry_msgs/Twist

				geometry_msgs/Vector3 linear
				  float64 x
  				  float64 y
				  float64 z
				geometry_msgs/Vector3 angular
				  float64 x
				  float64 y
 				  float64 z
3) Trajectory  (Waypoints (position)) 

		- target poin
	 	- direction : roll, pitch and yaw (with respect to a point)
 
 			 geometry_msgs/Quaternion
 			 geometry_msgs/QuaternionStamped
4) leds (8bit)

			 std_msgs/Byte

					byte data
			
                          std_msgs/ByteMultiArray

		          std_msgs/MultiArrayDimension[] dim
    				string label
    				uint32 size
    				uint32 stride
  				uint32 data_offset
				byte[] data


