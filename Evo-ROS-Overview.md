Evo-ROS provides evolutionary search to ROS-based platforms. ROS is widely used by the general robotics community, and Evo-ROS has been developed to bridge the gap with the narrower community of evolutionary robotics. Specifically, Evo-ROS defines the interface between an external evolutionary algorithm and the simulation environment used by ROS. Evo-ROS allows evolutionary algorithms to distribute evaluation jobs to a set of Evo-ROS instances, each of which automatically spawns the simulation environment, runs the target platform through a pre-determined set of tasks, and returns a detailed log of the simulation results. 

As shown in the diagram below, Evo-ROS comprises three main modules: the transporter, the software manager, and the simulation manager. The transporter is responsible for the interchanging of data between the external EA and the Evo-ROS instance.  The software manager is responsible for spawning all required packages and modules for the evaluation
job. Lastly, the simulation manager is responsible for running and monitoring the platform’s required tasks, during which it frequently logs the characteristics of the simulation.

An important feature of ROS is that code from a simulated system can be directly inserted into a physical robot. Therefore, compared to many evolutionary robotics platforms, Evo-ROS enables evolutionary search to be applied to state-of-the-art robots and full-sized autonomous vehicles. To address the execution time needed for multiple high-fidelity simulations, Evo-ROS provides an interface to parallelize jobs across multiple (physical or virtual) machines.

[[https://github.com/gsimon2/msu_autorally_src/blob/master/diagrams/evo_ros_workflow.PNG|alt=evo_ros_workflow]]

A more detailed timing sequence diagram of the Evo-ROS workflow can be seen below.
[[https://github.com/gsimon2/msu_autorally_src/blob/master/diagrams/evo_ros2_workflow.PNG|alt=evo_ros2_workflow]]