# Aditya Mourya Tatineni

I’m an M.S. student in Mechatronics and Robotics at **NYU Tandon**. I build sensor rigs and write controllers. My current research interest is how a flexible robot can estimate its own shape and use that information when it makes contact.

## Selected engineering projects

### Franka Panda in MuJoCo

I connected a seven-joint arm and gripper to ROS 2 controllers in simulation. The MoveIt examples show how to specify a target pose and add an obstacle to the planning scene before requesting a motion.

[Simulation launch](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_interface/launch/sim.launch.py) · [Reach a target](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_moveit_config/scripts/reach_object.py) · [Obstacle avoidance](https://github.com/adityamourya6/one_hand_manipulation/blob/main/src/one_hand_moveit_config/scripts/obstacle_avoidance.py)

### Parametric design in SOLIDWORKS

I used Python to vary the geometry of helical turbine blades and regenerate the supports. Ten rotor designs passed the geometry checks, including 501 checks for overlap between solid bodies. An eleventh blade exceeded the allowed radius. The report covers geometry only.

[Design generator](https://github.com/adityamourya6/vawt-parametric-design) · [Compare the ten rotors and inspect the CAD files](https://github.com/adityamourya6/vawt-parametric-design/blob/348fb249f294dbb8b5c69b3d98762f9957f39a9d/output/supported_direct_study/summary1109/VERIFICATION.md)

### Model predictive control for vehicle tracking

The Python controller updates every 20 ms. It predicts ten steps ahead using a six-state vehicle model and limits how quickly steering and acceleration can change.

[Control loop](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-Parameter-Variance-/blob/main/MAIN_MPC_car_general.py) · [Model and constraints](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-Parameter-Variance-/blob/main/support_files_car_general.py)

## Hardware and experiments

At the Automotive Research Association of India, I co-developed hands-on training kits for the ADAS lab in Chakan and used 3D printing to make components for them. I built two test rigs to measure how fog affects distance sensing. I also trained a parking policy in Unity and deployed it on a 1:5 scale car. At Sandvik, I programmed KUKA and ABB arms on a production line.

[Find me on LinkedIn](https://www.linkedin.com/in/adityamouryatatineni/)
