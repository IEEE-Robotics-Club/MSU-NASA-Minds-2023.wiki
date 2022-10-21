# Swarm Agent Protocol 

## Systems Roles 

The Swarm Agent Protocol is protocol made to be deployed on each agent in a homogenous swarming robotic system, or in swarming robotic simulation software. Humans can deploy this protocol onboard the computing system of each agent once implemented in a programming language. The implementation of the Swarm Agent Protocol interfaces with the Embedded System and controls the behavior of the agent. The collective behavior of the agents through the Swarm Agent Protocol results in the agents gathering data over an area with an even distribution of work.  

## Functional Boundaries

The Swarm Agent Protocol itself is not a programming implementation, and thus cannot be used directly. It must be implemented in a programming language.
The Swarm Agent Protocol does not concern itself with the technique of high resolution map generation or advanced mapping techniques. 

## High Level Requirements

* A Swarm Agent Protocol is designed to control each agent in a homogenous robotic swarm system. 
* Has defined Agent states. 
* Each Agent state has a defined sub-protocol
* Can communicate with other Agents 
* Dynamically assesses its task based on other Agent states.
* An Agent can attempt to rescue another agent in the event of individual failure

## Design Iterations