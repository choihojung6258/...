cd ~/ros_ws/src/aac_2026

git switch sim
git pull origin sim

cd planning
git clone https://github.com/choihojung/aac_race.git

aac_enter



cd /ros_ws/src/aac_2026
./build.sh
source /ros_ws/install/setup.bash

#컨테이너 A
cd /ros_ws/src/aac_2026
source /ros_ws/install/setup.bash
export ROS_DOMAIN_ID=20
./race.sh --obstacles --controller-path /avoidance/local_path/body --team team01

#컨테이너 B
cd /ros_ws/src/aac_2026
source /ros_ws/install/setup.bash
export ROS_DOMAIN_ID=20
ros2 launch aac_race aac_race.launch.py use_sim_time:=true
