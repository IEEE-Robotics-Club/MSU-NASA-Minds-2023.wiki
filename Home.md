# Welcome to the MSU-NASA-Minds-2023 wiki!

This year, we are demonstrating the feasibility and efficiency of different cooperative information gathering strategies via simulation and robotic demonstration. This project seeks to explore the optimization of cooperative information gathering among a homogeneous swarm of robots to minimize individual energy cost by distributing the work as evenly as possible among the agents.

To be more specific, we are exploring how theses information gathering strategies can be directly applied to mapping an area with LIDAR sensors in an effort to create a cooperative mapping protocol that can be implemented on any hardware. After design and implementation in ARGoS simulation software, we will implement this protocol on novel robotic hardware that we will create ourselves. 

Effectively, this project is broken up into two smaller projects, which each contain a system that needs to be designed. This means we will be using a Systems Engineering approach to this project.

## Pre-Phase A: Concept Studies

## Phase A: Concept and Technology Development

## Phase B: Preliminary Design and Concept

## Phase C: Final Design and Fabrication

## Phase D: System Integration, Test, and Launch

## Phase E: Operations and Sustainment

## Phase F: Closeout




## 1. Design of the cooperative mapping protocol for a homogeneous robotic swarm.  

**Mapping Protocol Requirements:**

* Agent state status recognition
* Swarm state status recognition
* Redistribution of labor upon agent failure
* Even Distribution of load over agents
* Cooperation between agents
* Data Reporting 


## 2. Design of novel robotic rover to implement the swarming protocol on. 

This rover will be broken down into 3 sub-systems, all with the following requirements:

**Mechanical System Requirements:**

* Payload Area
* Motors x6
* Wheels x6
* Body Enclosure
* Suspension
* Attach Point
* Hatch

**Electrical System Requirements:**

* Battery Charging/Discharging
* Motor Power Delivery
* Peripheral Power System
* Microcontroller
* Accelerometer/Gyro
* LEDs
* Bluetooth
* Safety Power Off
* Lidar/Infrared Circuit


**Embedded System Requirements:**

* Bluetooth Transceiver 
* Microcontroller (Teensy)
* Accelerometer/Gyro
* Light dependant resistors
* Lidar/IR detection (Check our KNaCK! - [Very expensive!])
* Memory Storage (SD Card)
* LEDs
* Motor Interface

