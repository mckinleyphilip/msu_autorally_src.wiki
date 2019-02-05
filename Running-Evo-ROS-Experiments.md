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

## Starting the front end, EA or Enki ##
To start the front end algorithm, whether using an EA or Enki, you must activate the virtual environment. On the SENS desktop these environments are pre-configured. Use the following commands to activate the virtual environment:

For a DEAP EA:
```source activate front-end```

For Enki:
```source activate enki```


