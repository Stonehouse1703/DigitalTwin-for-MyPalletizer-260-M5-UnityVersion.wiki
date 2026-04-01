# Unity Components

This page gives an overview of the main Unity components used in the simulation.

The simulation is structured into several components, each responsible for a specific part of the system.

---

## Robot

The robot model represents the MyPalletizer inside the Unity scene.

It is responsible for:

- visualizing the robot
- receiving motion commands
- updating the robot joints
- interacting with the selected end effector  

---

## Robot Tool Manager

The `RobotToolManager` is responsible for handling the active tool of the robot.

It allows switching between:

- Gripper
- Suction Pump

Its main purpose is to ensure that only the currently selected end effector is active.

---

## Gripper Controller

The gripper controller handles the logic for the gripper tool.

It is responsible for:

- receiving gripper commands
- triggering pick actions
- triggering release actions

The gripper interaction is simplified and does not simulate real finger mechanics.

---

## Suction Pump Controller

The suction pump controller handles the pump tool.

It is responsible for:

- activating suction
- releasing objects
- attaching nearby objects to the robot

The suction behavior is logical only and does not simulate real vacuum physics.

---

## Grabbable Object

A `GrabbableObject` marks an object as interactable.

Objects with this component can:

- be picked up
- be attached to the robot
- be released again

This component is used for pick-and-place interactions in the scene.

---

## World UDP Bridge

The `WorldUdpBridge` receives UDP messages for the simulation world.

It is responsible for:

- listening for incoming world commands
- receiving spawn, delete, and clear messages
- forwarding these commands to the world manager

---

## World Spawn Manager

The `WorldSpawnManager` manages dynamic objects in the Unity scene.

It is responsible for:

- spawning objects
- deleting objects
- clearing the scene
- keeping track of spawned objects

---

## Unity UDP Bridge

The `UnityUdpBridge` receives robot-related UDP commands.

It is responsible for:

- receiving robot commands from Python
- forwarding joint commands to the robot
- forwarding gripper and pump commands to the tool manager
- handling LED commands

---

## Camera View Manager

The `CameraViewManager` manages predefined camera views in the scene.

It can be used to:

- switch between camera positions
- provide different perspectives of the robot and environment

---

## Interaction Model

Object interaction in the simulation is based on simple logical attachment.

This means:

- objects are detected near the tool
- objects are attached programmatically
- no full physical grasping is simulated

---

## Summary

The Unity side of the simulation is divided into:

- robot control
- tool handling
- world management
- object interaction
- communication via UDP

This modular structure makes the system easier to extend and maintain.