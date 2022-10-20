# Pre-Phase A: Concept Studies

Swarming robotic systems provide a robust solution to many problems that a mapping robot might encounter. These systems have demonstrated the ability to work cooperatively to traverse difficult terrain and attempt to intervene if a single unit gets stuck. This leads to a robustness in the system, and lowers the stakes for any individual subsystem failure in the field by adding redundancy. Another reason why this decreases the risk, is that a homogenous swarm is considered to be composed of many of the same units. If one unit is deemed irretrievable by the rest of the swarm, it doesn’t necessarily halt the progress of the mission like it would with an irretrievable single, all-purpose rover.

Some robotics research cites that more research and testing needs to be done with application-specific work, so we will be trying to bridge the gap between GPR mapping, and swarming robotic systems. 

## Initial Concept
We propose a novel protocol for controlling a homogenous swarm for the purpose of mapping an area as a robust alternative to a single rover mapping. In order to prove this concept, we will design a Swarm Agent Protocol that controls each agent to work cooperatively to spread the work evenly over all agents, and maximize the area that can be covered in one sweep. 

In order to measure the effectiveness of the swarm, the protocol will be implemented on ARGoS swarming robotic simulation software, and then on novel prototype hardware that will be designed over the course of the project. 

## Swarm Agent Protocol 

### Systems Roles 

The Swarm Agent Protocol is protocol made to be deployed on each agent in a homogenous swarming robotic system, or in swarming robotic simulation software. Humans can deploy this protocol onboard the computing system of each agent once implemented in a programming language. The implementation of the Swarm Agent Protocol interfaces with the Embedded System and controls the behavior of the agent. The collective behavior of the agents through the Swarm Agent Protocol results in the agents gathering data over an area with an even distribution of work.  

### Functional Boundaries

The Swarm Agent Protocol itself is not a programming implementation, and thus cannot be used directly. It must be implemented in a programming language.
The Swarm Agent Protocol does not concern itself with the technique of high resolution map generation or advanced mapping techniques. 

### High Level Requirements

* A Swarm Agent Protocol is designed to control each agent in a homogenous robotic swarm system. 
* Has defined Agent states. 
* Each Agent state has a defined sub-protocol
* Can communicate with other Agents 
* Dynamically assesses its task based on other Agent states.
* An Agent can attempt to rescue another agent in the event of individual failure

### Design Iteration

## Novel Robotic Rover 

### Systems Roles 

### Functional Boundaries

### High Level Requirements

### Design Iteration



# Phase A: Concept and Technology Development

This is when we start developing technology design iterations, and concept of operations. 

# Phase B: Preliminary Design and Concept

# Phase C: Final Design and Fabrication

# Phase D: System Integration, Test, and Launch

# Phase E: Operations and Sustainment

# Phase F: Closeout


