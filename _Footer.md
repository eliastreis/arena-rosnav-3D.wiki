_Collection of Information acquired during the IAS-Project_
Refer to the side bar for further information

- Large collection of further gazebo worlds: https://github.com/mlherd/Dataset-of-Gazebo-Worlds-Models-and-Maps

- For `stepworld` function
    
     [http://osrf-distributions.s3.amazonaws.com/gazebo/api/1.3.0/classgazebo_1_1physics_1_1World.html](http://osrf-distributions.s3.amazonaws.com/gazebo/api/1.3.0/classgazebo_1_1physics_1_1World.html)

- For various actor plugins
    
    [https://github.com/BruceChanJianLe/gazebo-actor](https://github.com/BruceChanJianLe/gazebo-actor)
    
- To extend to `bashrc`
    
    ```bash
    echo 'source ~/home/elias/test-project/devel/setup.bash' >>~/.bashrc
    ```
    
- Websites to rl with gazebo
    - [ ]  [https://github.com/erlerobot/gym-gazebo/](https://github.com/erlerobot/gym-gazebo/)
    - [ ]  [https://github.com/JdeRobot/RL-Studio/tree/main/rl_studio](https://github.com/JdeRobot/RL-Studio/tree/main/rl_studio)
    - [ ]  look here for implementation: [http://wiki.ros.org/openai_ros](http://wiki.ros.org/openai_ros)
    - [ ]  and here [http://wiki.ros.org/reinforcement_learning](http://wiki.ros.org/reinforcement_learning)

- Recover USB after Dualboot
    
    [https://www.pendrivelinux.com/restoring-your-usb-key-partition/](https://www.pendrivelinux.com/restoring-your-usb-key-partition/)
- Resources for ackerman steering
    - [http://wiki.ros.org/teb_local_planner/Tutorials/Planning for car-like robots](http://wiki.ros.org/teb_local_planner/Tutorials/Planning%20for%20car-like%20robots)
    - [http://wiki.ros.org/teb_local_planner/Tutorials/Obstacle Avoidance and Robot Footprint Model](http://wiki.ros.org/teb_local_planner/Tutorials/Obstacle%20Avoidance%20and%20Robot%20Footprint%20Model) - for teb
        - [http://wiki.ros.org/teb_local_planner/Tutorials/Setup and test Optimization](http://wiki.ros.org/teb_local_planner/Tutorials/Setup%20and%20test%20Optimization) - to optimize teb parameters
    - [http://www.iri.upc.edu/files/scidoc/1658-Autonomous-navigation-framework-for-a-car-like-robot.pdf](http://www.iri.upc.edu/files/scidoc/1658-Autonomous-navigation-framework-for-a-car-like-robot.pdf) - general explanitory paper insb teb
    - [https://upcommons.upc.edu/bitstream/handle/2117/83916/1658-Autonomous-navigation-framework-for-a-car-like-robot.pdf](https://upcommons.upc.edu/bitstream/handle/2117/83916/1658-Autonomous-navigation-framework-for-a-car-like-robot.pdf) - check this out for navigation
- Good information about the costmap parameters
    - [http://wiki.ros.org/navigation/Tutorials/RobotSetup](http://wiki.ros.org/navigation/Tutorials/RobotSetup)
- How to find out information about your robots actionsspace
    - base_local_planner_params
- Repos of the included robots
    - [ ]  Jackal [https://www.clearpathrobotics.com/assets/guides/melodic/jackal/simulation.html](https://www.clearpathrobotics.com/assets/guides/melodic/jackal/simulation.html) see [https://github.com/jackal](https://github.com/jackal)
        - [ ]  [https://github.com/jackal/jackal/tree/noetic-devel](https://github.com/jackal/jackal/tree/noetic-devel)
    - [ ]  Husky [https://www.clearpathrobotics.com/assets/guides/melodic/husky/DrivingHusky.html](https://www.clearpathrobotics.com/assets/guides/melodic/husky/DrivingHusky.html)
        - [ ]  [http://wiki.ros.org/Robots/Husky](http://wiki.ros.org/Robots/Husky)
        - [ ]  [https://github.com/husky](https://github.com/husky)
    - [ ]  Ridge [https://www.clearpathrobotics.com/assets/guides/melodic/ridgeback/simulation.html](https://www.clearpathrobotics.com/assets/guides/melodic/ridgeback/simulation.html)
        - [ ]  [https://github.com/ridgeback](https://github.com/ridgeback)
    - [ ]  Maybe also: [https://hackaday.io/project/21885-rosbot-autonomous-robot-platform](https://hackaday.io/project/21885-rosbot-autonomous-robot-platform) or [https://husarion.com/tutorials/ros-tutorials/1-ros-introduction/](https://husarion.com/tutorials/ros-tutorials/1-ros-introduction/)

- Build single package:
1. `catkin_make --only-pkg-with-deps <target_package>`
2. `catkin_make -DCATKIN_WHITELIST_PACKAGES=""` - to reset single package build afterwards

- Helpful links for the multi threading discussion with gazebo:
-> https://github.com/robotology/gym-ignition/discussions/363
-> https://github.com/erlerobot/gym-gazebo/#display-the-simulation Here it is already implemented

Catkin make for neotic
catkin_make -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python3 -DCMAKE_CXX_STANDARD=14