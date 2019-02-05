## Environment Details ##
This page is assuming that you are utilizing the MSU SENS desktop to start and manage experiments. They can be easily ran from any environment configured properly. There are 3 main software environments used:
- Evo-ROS
- Enki
- Front-end (supports the DEAP EA used for the throttle PID tuning experiments)

The list of required packages are listed respectively in the following files:
- msu_autorally_src/msu_autorally/ros_environment_details.txt
- msu_autorally_src/msu_autorally/enki_environment_details.txt
- msu_autorally_src/msu_autorally/EA_environment_details.yml

I recommend installing these environments in separate virtual environments, using something like Anaconda.

## Starting the Front-End, EA or Enki ##
### Activating the Virtual Environment ###
To start the front end algorithm, whether using an EA or Enki, you must activate the virtual environment. On the SENS desktop these environments are pre-configured. Use the following commands to activate the virtual environment:

For a DEAP EA:
```source activate front-end```
[[https://github.com/gsimon2/msu_autorally_src/blob/master/diagrams/front_end_active.png|alt=front_end_active]]

For Enki:
```source activate enki```
[[https://github.com/gsimon2/msu_autorally_src/blob/master/diagrams/enki_active.png|alt=enki_active]]

Note that if the environment was activated successfully, you should see the name of the environment preceding your username on the command line.

### Starting a DEAP EA ###
To start a DEAP implemented EA, navigate to the location of the EA. On the SENS desktop it is the following directory:

```~/msu_autorally_src/msu_autorally/evo_ros2/src/EAs/DEAP_EA_Speed_PID_Tuning.py```

Before actually running the script, I advise that you open and check to ensure that it is configured properly. Configurable variables to check at are: 
- experiment name 
- IP address
- genome size
- tournament size
- population size
- number of generations
- number of desired duplicate runs
- socket timeout value
- email address that notifications are being sent to

These are all define in the class DEAP_EA.__init__() function.

There are a number of other EA parameters that can be easily adjusted in the DEAP_EA.__set_up_EA__() function.

The mutation and crossover rate are set in the DEAP_EA.__run__() function.

To start the EA, simply use python to run it:

```python DEAP_EA_Speed_PID_Tuning.py ```
[[https://github.com/gsimon2/msu_autorally_src/blob/master/diagrams/ea_running.png|alt=ea_running]]

The python script will print off the IP address and port numbers being used then pause. This pause is to allow you to check these values and set up the Evo-ROS workers. To do so, follow the instructions in the start Evo-ROS workers section.

### Starting Enki ###

## Starting Evo-ROS Workers ##

### Tmux Commands ###
To start the Evo-ROS instances on the VMs use the following command:

```tmuxp load start_evo_ros.yaml```

To kill the session once finished detach the tmux session (ctrl-b then d) and use the following command:

```tmux kill-session -t evo-ros-workers```

Ensure that no sessions are running with:

```tmux ls```

A Tmux cheatsheet can be found here:
https://gist.github.com/MohamedAlaa/2961058

Note that when working with many instances of Evo-ROS at once, it is often helpful to syncronize keystrokes across all panes. I have this setup on the SENS desktop bound to the ctrl-b then e (for sync on) and ctrl-b then E (for sync off). Please see the following link for more details:
https://stackoverflow.com/questions/27400246/send-a-keyboard-shortcut-to-all-of-the-panes-for-the-current-tmux-session




