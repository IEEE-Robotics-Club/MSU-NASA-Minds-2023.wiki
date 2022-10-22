# Initial Concept
We propose a novel protocol for controlling a homogenous swarm for the purpose of mapping an area as a robust alternative to a single rover mapping. In order to prove this concept, we will design a Swarm Agent Protocol that controls each agent to work cooperatively to spread the work evenly over all agents, and maximize the area that can be covered in one sweep. 

In order to measure the effectiveness of the swarm, the protocol will be implemented on ARGoS swarming robotic simulation software, and then on novel prototype hardware that will be designed over the course of the project. 

# Systems Roles 

The Swarm Agent Protocol is protocol made to be deployed on each agent in a homogenous swarming robotic system, or in swarming robotic simulation software. Humans can deploy this protocol onboard the computing system of each agent once implemented in a programming language. The implementation of the Swarm Agent Protocol interfaces with the Embedded System and controls the behavior of the agent. The collective behavior of each agent dictated by the Swarm Agent Protocol results in the agents gathering data over an area with an even distribution of work.  

# Functional Boundaries

The Swarm Agent Protocol itself is not a programming implementation, and thus cannot be used directly. It must be implemented in a programming language.
The Swarm Agent Protocol does not concern itself with the technique of high resolution map generation or advanced mapping techniques. 

# High Level Requirements

A Swarm Agent Protocol is designed to control each agent in a homogenous robotic swarm system. 

* Has defined Agent states. 
* Each Agent state has a defined sub-protocol
* Can communicate with other Agents 
* Dynamically assesses its task based on other Agent states.
* An Agent can attempt to rescue another agent in the event of individual failure
* Redistribution of labor upon agent failure
* Even Distribution of load over agents
* Cooperation between agents
* Data Reporting 

# Design Iteration 1

## High Level Swarm Agent Protocol
The Swarm Agent Protocol is responsible for governing the actions of each agent collectively. 
[[https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/blob/main/Docs/iteration1/Protocol%20Flowchart%20Iteration%201.png]]

## Swarm State Detection Protocol
The swarm state detection helps the agents come to a consensus about the state of the swarm.
[[https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/blob/main/Docs/iteration1/Swarm%20State%20Detection%20Flowchart.jpg]]

## Fault Detection Protocol
[[https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/blob/main/Docs/iteration1/Fault%20Detection%20Protocol.jpg]]

## Rescue Protocol
[[https://github.com/IEEE-Robotics-Club/MSU-NASA-Minds-2023/blob/main/Docs/iteration1/Rescue%20Protocol.png]]
