[Back to home](Home.md)

## Running

The network infrastructure is set to run on localhost. Make sure you're connected to a network anyway, even if not connected to the internet (required by SimRobot).

NOTICE: source the aliases.sh file with:
```
source aliases.sh
```
 for some useful one-word aliases (look for comments in the file)


### Running experiments

To run an experiment in the SimRobot simulator:
1) Run SimRobot
2) Run the Python server providing the plan

#### Run SimRobot
Move to `Develop/` folder
```
cd Build/Linux/SimRobot/<Develop/Debug/Release>/
```

Run SimRobot
```
./SimRobot
```

Click on File->Open and then move to the `Config/Scenes` folder and open the required scene, which is a `.ros2`. 

(NOTICE: you can specify the full path to the `.ros2` file to avoid navigating to it in SimRobot) 

##### Available scenes
* `fond_striker_no_obstacle.ros2` scene. This scene features one robot, in idle mode, waiting for plan commands. Used for the  `basic_striker`, `striker_with_battery_power_conditioning` and `striker_with_conditioning` experiments.
* `fond_striker_with_obstacle.ros2` scene. This scene features one robot, in idle mode, waiting for plan commands. Used for the multi-robot `striker_with_pass` experiment (opponent present, no jolly available case).
* `fond_striker_jolly_no_obstacle.ros2` scene. This scene features one striker and one jolly, in idle mode, waiting for plan commands. Used for the multi-robot `striker_with_pass` experiment (opponent not present, jolly available case).
* `fond_striker_jolly_with_obstacle.ros2` scene. This scene features one striker and one jolly, in idle mode, waiting for plan commands. Used for the multi-robot `striker_with_pass` experiment (opponent present, jolly available case).
* `GameFast1vs1.ros2` scene. This scene features two strikers of opposing teams, used in the qualitative experiments section of the paper to perform benchmarks (see below for the section about the adversarial example).


If the experiment is being run on a physical robot, contact <suriani@diag.uniroma1.it> for the necessary instructions.

#### Run the Python server with a specific experiment

  To run an experiment execute the following command on a terminal:

  ```
  python run_experiment.py <EXPERIMENT_SUBFOLDER.EXPERIMENT_NAME> --localhost
  ```

  where:
  * The module run_experiment.py is located in the repo root
  * `EXPERIMENT_SUBFOLDER` is a subfolder of the "experiments" folder
  * `EXPERIMENT_NAME` is the name of the file containing the necessary methods to run the experiment

In order to be able to insert conditioning commands (which in the current version have to be inserted when the experiment is run, right before the plan is created), the `--ask_constraints` command-line argument has to be used.

##### Runnable experiments
Experiments can be found in the directory `robocup_spl_temporal_goals/experiments/`. The available experiments are:
* `classical_planning.basic_striker`, providing the simple single-agent scenario
* `fond_planning_with_conditioning.striker_with_battery_power_conditioning`, providing the simple single-agent scenario with conditioning over battery power consumption using the `highBatteryConsumption` conditionable predicate, as well as the `isat` conditionable predicate
* `fond_planning_with_conditioning.striker_with_conditioning`, providing the simple single-agent scenario with a `isat` conditionable predicate
* `fond_planning.striker_with_pass`, providing the multi-agent scenario. (NOTICE: in this case, fluents depend on the selected SimRobot scene).

#### Running the adversarial experiment
We need to first run the `GameFast1vs1.ros2` scene in SimRobot, following the guide above.


Then, run the following commands in two different terminals:
First terminal:
```
python run_experiment.py adversarial_experiment.adversarial_striker_A --localhost
```
to run the first player.

Second terminal:
```
python run_experiment.py adversarial_experiment.adversarial_striker_B --localhost --opponent_team
```
to run the second player.

#### Running the vocal interface

To run the vocal interface, move to the `robocup_spl_temporal_goals` subdirectory and execute the following command on a terminal:

  ```
  python run_vocal_interface.py --connect_to_IP <PYTHON_SERVER_IP_ADDRESS>
  ```

where the `PYTHON_SERVER_IP_ADDRESS` is the IP address of the communication manager. If no `--connect_to_IP` argument is specified, then localhost will be used as a target address.

### Running benchmarks

  To run a benchmark, move to the `robocup_spl_temporal_goals` subdirectory and execute the following command on a terminal:

  ```
  python run_benchmark.py <BENCHMARK_SUBFOLDER> --perform_benchmarks
  ```

  where:
  * `BENCHMARK_SUBFOLDER` is a subfolder of the "experiments" folder

  Use the `--ask_constraints` command-line argument in the scenarios with constrainable predicates to add constraints.

  Just run:

  ```
  python run_benchmark.py
  ```
  to have a full list of possible command-line arguments.

##### Runnable benchmarks
The only benchmark available is the one featured in the paper: `striker_with_waypoint_conditioning_with_increasing_size`, featuring a planning problems with a domain where the goal is to bring the ball to the goal and a grid of adjacent waypoints is modeled (in a case where adjacency is also diagonal and a case where it is not). This will automatically perform benchmarks for all scenarios described.

<!--
### How to add low-level behaviors
TODO
  Link to Skills&Cards introduction

### How to create a new experiment
TODO
  #### How to initialize the environment (small guide about registries)


-->