cd ~/ros_ws/src/aac_2026

git switch sim
git pull origin sim

cd planning
git clone https://github.com/choihojung/aac_race.git

aac_enter



cd /ros_ws/src/aac_2026
./build.sh
source /ros_ws/install/setup.bash
