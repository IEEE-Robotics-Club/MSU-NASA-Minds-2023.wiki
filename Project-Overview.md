# Pre-Phase A: Concept Studies

The full Gantt chart can be found [here](https://whimsical.com/nasa-minds-2023-gantt-chart-2JeBPC7TJ8KS6nxN5b1Y7j)

![image](https://user-images.githubusercontent.com/43118015/197920462-0602e3ef-43cb-417f-bab4-429af14eeb66.png)

Swarming robotic systems provide a robust solution to many problems that a mapping robot might encounter. These systems have demonstrated the ability to work cooperatively to traverse difficult terrain and attempt to intervene if a single unit gets stuck. This leads to a robustness in the system, and lowers the stakes for any individual subsystem failure in the field by adding redundancy. Another reason why this decreases the risk, is that a homogenous swarm is considered to be composed of many of the same units. If one unit is deemed irretrievable by the rest of the swarm, it doesn’t necessarily halt the progress of the mission like it would with an irretrievable single, all-purpose rover.

Some robotics research cites that more research and testing needs to be done with application-specific work, so we will be trying to bridge the gap between GPR mapping, and swarming robotic systems. 

# Phase A: Concept and Technology Development

![image](https://user-images.githubusercontent.com/43118015/197920492-09f6fe4c-ed56-49b5-b1a5-28a0b395ea34.png)


We are applying established robotic swarm control methods to the context of autonomous mapping to create a novel protocol that can be applied directly to resource location and mapping. This project is broken up into 2 portions that work together to accomplish our goals. The first portion consists of using researched cooperative swarming techniques to create a protocol for cooperative mapping, and test it through simulations. We will create this protocol by performing trade studies and simulations of different control methods within the constraints of mapping requirements for Ground Penetrating Radar systems. We will then measure the efficiency of each technique with the following metrics through simulation:

* Total energy consumed per agent vs. average agent energy consumed.
* Time elapsed to map area

These metrics will serve as a fitness score, by which each method can be compared to each other. The highest scoring techniques will be chosen for the novel mapping protocol. Once this mapping protocol is decided upon, it will be implemented on novel hardware.

The second portion consists of the physical design of the swarming unit and manufacturing three of them. This portion will happen in tandem with the design of the mapping protocol, so that when the protocol is completed, the team can devote their time to implementing the protocol on the novel hardware. An important aspect to address about this portion is that our physical design is not meant to be an actual prototype of a rover capable of traversing the lunar surface. Rather, it serves as a cost-effective physical prototype to host the cooperative protocols.

Here you can find the design iterations for the [Novel Swarm Agent](https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/wiki/Novel-Swarm-Agent) and the [Swarm Agent Protocol](https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/wiki/Swarm-Agent-Protocol).

# Phase B: Preliminary Design and Concept

![image](https://user-images.githubusercontent.com/43118015/197920531-a4297d9a-7194-4838-8cfd-35309a4b5939.png)

In Phase-B we will continue to use the Systems Engineering engine to refine the system requirements and create MVP simulations of all of the subsystems. This will include PCB, ARGoS robotic swarm simulator, and Solidworks file creation. 

# Phase C: Final Design and Fabrication

![image](https://user-images.githubusercontent.com/43118015/197920549-fe68e179-ba4c-4790-81fa-23073be7ec0e.png)


# Phase D: System Integration, Test, and Launch

![image](https://user-images.githubusercontent.com/43118015/197920570-8b3f51e2-c94c-46dc-bfec-577b7ce7fc1d.png)


# Phase E: Operations and Sustainment

![image](https://user-images.githubusercontent.com/43118015/197920605-3fb18c36-d592-404c-903c-1c0de7f5edee.png)


# Phase F: Closeout

![image](https://user-images.githubusercontent.com/43118015/197920642-4d5e8305-cbea-4b61-9196-5752d723779d.png)



