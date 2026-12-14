# Aditya Mourya Tatineni

I study **Mechatronics and Robotics at NYU Tandon**. I build sensing rigs, write motion controllers and test how robots move through clutter. My research interest is how flexible robots can sense their own shape during contact.

## [RoomRunner](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner) · NYU robotics team project

Our three-person team built a mobile manipulator that takes a request such as “bring the red block to the tray.” I worked across the system, from translating a request into a task and planning an A* route to controlling the LeKiwi base and the SO-101 arm for pickup and delivery.

I used four ArUco markers to map overhead camera pixels to floor coordinates. That gave the robot a common frame for locating objects, mapping obstacles and following waypoints. I also worked on localization and the MuJoCo room simulation.

[Perception](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_perception) · [Localization](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_localization) · [Planning](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_planning) · [Control](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_control) · [Manipulation](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_manipulation) · [Simulation](https://github.com/ahmadssadiq/ROB-6003-Team1/tree/main/roomrunner/roomrunner_sim)

## Perception and control

[![CARLA lane detection coverage across 12 runs. Nine runs yielded detections and three had none.](lane-coverage.svg)](https://github.com/adityamourya6/carla-lane-assist/blob/main/RESULTS.md)

**[Lane perception](https://github.com/adityamourya6/carla-lane-assist/blob/main/RESULTS.md)** · I kept all 12 runs in the coverage calculation, including three with no detections. Where both a lane estimate and a reference were available, the mean absolute cross-track discrepancy was **0.219 m**.

**[Lane keeping](https://github.com/adityamourya6/carla-lkas/blob/main/RESULTS.md)** · Lane pairs passed geometry checks in 208 of 251 replay frames. I checked steering magnitude and rate limits over 2,880 PID updates.

**[Predictive control](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-Parameter-Variance-)** · A six-state controller tracked a simulated trajectory for 154 seconds with a position RMSE of 1.01 m.

## Manipulation and mechanical design

### Franka Panda in MuJoCo

I connected a seven-joint arm and gripper to ROS 2 controllers in simulation. The MoveIt examples show how to specify a target pose and add an obstacle to the planning scene before requesting a motion.

[Simulation launch](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_interface/launch/sim.launch.py) · [Reach a target](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_moveit_config/scripts/reach_object.py) · [Obstacle avoidance](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_moveit_config/scripts/obstacle_avoidance.py)

### Parametric design in SOLIDWORKS

I used Python to vary the geometry of helical turbine blades and regenerate the supports. Ten rotor designs passed the geometry checks, including 501 checks for overlap between solid bodies. An eleventh blade exceeded the allowed radius. The report covers geometry only.

[Design generator](https://github.com/adityamourya6/vawt-parametric-design) · [Compare the ten rotors and inspect the CAD files](https://github.com/adityamourya6/vawt-parametric-design/blob/348fb249f294dbb8b5c69b3d98762f9957f39a9d/output/supported_direct_study/summary1109/VERIFICATION.md)

## Embedded systems and sensing

- [XY LiDAR scanner](https://github.com/adityamourya6/esp32-lidar-plotter) · ESP32 motion control, orientation sensing and point-cloud inspection
- [Driver-assistance training bench](https://github.com/adityamourya6/arduino-adas-bench) · Ultrasonic ranging, lead-car scenarios and motor control
- [Driver monitoring](https://github.com/adityamourya6/dms_workspace_face_mesh) · Facial landmark geometry and local alert logic

## More experiments

[Nonlinear vehicle dynamics](https://github.com/adityamourya6/vehicle-nmpc) · [Lateral MPC](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-time-invarient-system-) · [Steering wheel diagnostics](https://github.com/adityamourya6/pxn-wheel-tools)

## Lab and industry experience

At the Automotive Research Association of India, I co-developed hands-on training kits for the ADAS lab in Chakan and used 3D printing to make components for them. I built two test rigs to measure how fog affects distance sensing. I also trained a parking policy in Unity and deployed it on a 1:5 scale car. At Sandvik, I programmed KUKA and ABB arms on a production line.

[Find me on LinkedIn](https://www.linkedin.com/in/adityamouryatatineni/)
