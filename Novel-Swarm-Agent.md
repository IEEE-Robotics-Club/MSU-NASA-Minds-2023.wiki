# Initial Concept
The design of a novel swarm agent serves the purpose of real-world prototyping and testing so that the team can document any differences between a theoretical implementation in a simulator, and real world information gathering.  

# Systems Roles 
The role of the novel swarm agent is to act as a deployment vessel for the Swarm Agent Protocol to provide a real world test of protocol robustness. 

# Functional Boundaries
An important aspect to address about the novel robotic swarm design is that it is not meant to be an actual prototype of a rover capable of traversing the lunar surface. Rather, it serves as a cost-effective physical prototype to host the cooperative protocols. Another thing to consider is that this novel agent will not be able to carry a real GPR module, as the budget required to do so exceeds the funding available. 

# High Level Requirements
The swarm agent is a robotic system that is capable of: 
* Moving around
* Communicating with other agents
* Avoiding obstacles


# Iteration 1 Design

## Mechanical System

Our first design choice for the mechanical system that holds the electrical and computer system is the Rocker Bogie design. This will allow our robot more flexibility on uneven terrain.

![image](https://user-images.githubusercontent.com/43118015/197350275-32bec8eb-65ca-47fc-b6bb-10640cfc6c91.png)

### Mechanical System Requirements
* Payload Area
* Motors x6
* Wheels x6
* Body Enclosure
* Suspension
* Attach Point
* Hatch

![image](https://user-images.githubusercontent.com/43118015/199842894-a830560d-f10d-4bed-85b2-33812edacc5a.png)

![image](https://user-images.githubusercontent.com/43118015/199842946-ea21fb2a-a738-47a3-9729-44850cc278de.png)

## Electrical System
The electrical system primarily deals with the power delivery to all of the active components on the system as well as the charging and discharging of the onboard batteries. 

![image](https://user-images.githubusercontent.com/43118015/199843103-bf582bf2-5699-48a9-8494-c6856f7e5d3d.png)

### Electrical System Requirements 

* Battery Charging/Discharging
* Motor Power Delivery
* Peripheral Power Delivery
* Safety Power Off

## Computer System
The computer system primarily deals with reading the inputs from the sensors on the system and reacting with its actuators. 

![image](https://user-images.githubusercontent.com/43118015/199843133-fc25a9f5-54f8-4043-a2c9-f1a8cecdba29.png)

### Computer System Requirements 

* Bluetooth Transceiver 
* Microcontroller (Teensy)
* Accelerometer/Gyro
* Light Dependent resistors
* Lidar/IR detection 
* Memory Storage (SD Card)
* LEDs
* Motor Interface