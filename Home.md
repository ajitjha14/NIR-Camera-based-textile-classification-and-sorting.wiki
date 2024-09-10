# Goal of the project: Classify and sort the textile based on material (and) colour

- **Robot**: ViperX-300
- **Link**: https://docs.trossenrobotics.com/interbotix_xsarms_docs/specifications/vx300.html

- Robot: Tiago
 
* Tiago - ROS tutorials: https://wiki.ros.org/Robots/TIAGo/Tutorials
* Tiago ROS2 https://github.com/pal-robotics/tiago_robot/tree/humble-devel?tab=readme-ov-file 
* Webots ROS 2: https://github.com/cyberbotics/webots_ros2 
* Tiago SLAM: https://github.com/cyberbotics/webots_ros2/wiki/Example-TIAGo
* Tiago ROS2 simulation: https://github.com/pal-robotics/tiago_simulation 

* Important link, additional :
 
https://pal-robotics.com/blog/ros-2-developments-with-our-tiago-mobile-manipulator-and-ros-events/

https://pal-robotics.com/blog/tiago-base-with-ros-noetic-ready-for-your-robotic-applications/

ROS distributions: https://docs.ros.org/en/iron/Releases.html

## Work breakdown

- Step 1: Take NIR scan of textiles, and label them based on material e.g. polyester, cotton, wool

- Step 2: Train a ML model that classifies the textile

- Step 3: When the textile reaches the prefefined position in conveyor belt, activate the robot

- Step 4: The robot picks the textile from this position and  places in the specific bins (depending upon the material) 

### Previous work:
- Git: https://github.com/T-BonesLek/ur5_and_sim 




