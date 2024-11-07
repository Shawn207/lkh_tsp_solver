# LKH solver ros package for autonomous robot exploration task
This package is a ROS wrapper for the LKH solver, which is used for solving the TSP problem in the autonomous robot exploration task. The LKH solver is a heuristic algorithm for solving the traveling salesman problem (TSP) and the vehicle routing problem (VRP). The LKH solver is used in the autonomous robot exploration task to find an optimal path for the robot to explore an unknown environment. Thanks to the contribution from[Boyu Zhou](https://github.com/SYSU-STAR/RACER).

## Installation
1. Install LKH pakcage
    ```
    wget http://akira.ruc.dk/~keld/research/LKH-3/LKH-3.0.6.tgz
    tar xvfz LKH-3.0.6.tgz
    cd LKH-3.0.6
    make
    sudo cp LKH /usr/local/bin
    ```
2. Build the ros-lkh package
    ```
    cd ~/catkin_ws/src
    git clone https://github.com/Shawn207/lkh_tsp_solver
    cd ~/catkin_ws
    catkin_make
    ```