F1TENTH Hardware – Additional Setup Instructions

ECE 517 – Mobile Robotics

This branch contains the modifications made to the original Race Stack repository to run it on our F1TENTH vehicle using a NVIDIA Jetson and ROS 2 Humble.

1. Docker Environment

From the Jetson, navigate to the repository and launch Docker:

cd ~/race_stack
make launch

2. Additional Python Dependencies

The following Python packages were missing from our Docker environment and had to be installed manually inside the container:

python3 -m pip install --index-url https://pypi.org/simple trajectory-planning-helpers
python3 -m pip install --index-url https://pypi.org/simple casadi
python3 -m pip install --index-url https://pypi.org/simple scikit-learn

3. Hardware Configuration

We used the NUC5 vehicle configuration and modified the following files:

* car_model.yaml: adjusted the maximum steering angle.
* joy_teleop.yaml: adjusted joystick axis mappings and speed scaling.
* vesc.yaml: adjusted steering direction, servo offset, and steering limits.
* imu.yaml: added the IMU configuration file.
* mapping.yaml: adjusted the occupancy grid threshold and filter kernel size.

These modifications are included in the f1tenth-hardware branch. The steering parameters still require further calibration and validation.

4. Zenoh Router

Start the Zenoh router in a separate terminal inside the Docker container:

ros2 run rmw_zenoh_cpp rmw_zenohd

5. Mapping

ros2 launch stack_master mapping_launch.xml map_name:=test_map

Drive the vehicle manually around the track. Press y to save the map when mapping is complete.

Use a new map name if a directory with the same name already exists.

6. Global Planner

After saving the map, run:

ros2 launch stack_master planner_launch.xml map_name:=test_map

Use the same map name selected during mapping.

7. Current Status and Known Issues

* Docker environment: operational.
* Manual vehicle control: operational.
* LiDAR and mapping: operational.
* Global planner: operational.
* Autonomous driving: partially operational.

During autonomous driving, the vehicle initially localizes correctly but loses localization after the first turn, as observed in RViz.

Potential causes include steering calibration, wheel alignment, and inaccurate odometry. These hypotheses require further investigation.

An additional issue was encountered with the imu_to_base_node module, which was missing from the source code. Its impact on autonomous driving has not yet been determined.
