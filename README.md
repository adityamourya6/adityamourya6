# Aditya Mourya Tatineni

I’m an M.S. student in Mechatronics and Robotics at **NYU Tandon**. I build sensor rigs and write controllers. My current research interest is how a flexible robot can estimate its own shape and use that information when it makes contact.

## Perception and control

| Project | What I measured |
|---|---|
| [Lane perception in CARLA](https://github.com/adityamourya6/carla-lane-assist/blob/main/RESULTS.md) | 8,407 paired detections in 9,770 logged observations. Mean absolute cross-track discrepancy was 0.219 m on paired rows. |
| [Lane keeping and PID](https://github.com/adityamourya6/carla-lkas/blob/main/RESULTS.md) | 208 of 251 replay frames passed the lane geometry checks. I also tested steering bounds over 2,880 updates. |
| [Predictive vehicle control](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-Parameter-Variance-) | 1.010 m position RMSE across 154 seconds of simulated driving. |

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
