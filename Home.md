# Welcome to the MyPalletizer Simulation Wiki

This Wiki provides documentation and guidance for the **MyPalletizer 260 M5 Simulation Environment**.

---

## The Simulation Environment

The MyPalletizer Simulation Environment is a **Unity-based framework** designed to support the development, testing, and execution of robotic applications.

It allows users to run the same Python-based control code:

* in simulation
* on the real robot
* or both simultaneously

The goal is to provide a **simple and consistent workflow** between simulation and real-world execution.

---

## ⚠️ Robot-Specific Notes & Known Issues

The following points describe important real-world behavior of the MyPalletizer 260 M5 that must be considered when working with the system:

- **Positioning Accuracy**  
  The robot is not perfectly precise and has a positioning tolerance of approximately **±1 mm**.  
  This should be considered when performing precise pick-and-place operations.

- **Manual Activation Requirement**  
  In some cases, the robot does not respond to commands immediately.  
  Pressing the **display on the robot** may be required to activate or wake up the system.

- **Idle Movement Behavior**  
  When the robot is idle, it may exhibit slight unintended movements (e.g., small vertical drifting).  
  This behavior is hardware-related and does not originate from the simulation.

- **Command Execution Delay**  
  It is necessary to wait approximately **1 second after each command execution**.  
  Sending commands too quickly can result in unexpected or incorrect behavior.

  This issue is likely caused by a **known manufacturer-side limitation/bug**, which has also been reported by other users and was not resolved within this project.

---

## Tutorials

Guides on how to use the simulation environment.

* [Setup and installation](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Setup-and-installation)
* Running the simulation
* Connecting Python control


---

## Usage

How to control and interact with the robot.

* [Basic robot commands](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-UnityVersion/wiki/Basic-robot-commands)
* [Gripper and suction pump](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-UnityVersion/wiki/Gripper-and-suction-pump)

---

## Simulation

Details about the simulation environment.

* [Object interaction (pick & place)](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Object-interaction-(pick-&-place))
* [World setup](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/World-setup)
* [Limitations of the simulation](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Limitations-of-the-simulation)

---

## Development

Information about extending and modifying the system.

* [Unity components](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Unity-components)
* [Communication (UDP)](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Communication-(UDP))

---
## Tests

This simulation includes both unit tests and manual system tests.

* [System tests](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/system-tests)
---

## Research & Applications

This simulation environment can be used for:

* Testing robotic manipulation workflows
* Developing control algorithms
* Rapid prototyping without hardware risk

---

## Notes

The simulation uses a **simplified interaction model** and is not intended to provide full physical accuracy.

---