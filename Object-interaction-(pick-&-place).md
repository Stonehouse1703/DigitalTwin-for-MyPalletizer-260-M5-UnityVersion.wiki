# Object Interaction (Pick & Place)

This page explains how object interaction works internally in the simulation.

The system uses a simplified interaction model based on logical attachment instead of real physics.

---

## Core Principle

Object interaction is not based on physical forces.

Instead, objects are:

- detected near the end effector  
- attached programmatically  
- moved together with the robot  
- detached when released  

---

## Picking Objects

When the robot performs a "pick" action:

1. The system checks if an object is near the tool center  
2. If an object is detected, it is attached to the robot  
3. The object becomes a child of the tool (or attach point)  
4. From this point, it moves together with the robot  

---

## Moving Objects

Once attached:

- The object follows the robot automatically  
- No physics or forces are applied  
- Movement is purely transform-based  

---

## Placing Objects

When the robot releases the object:

1. The object is detached from the robot  
2. It remains at its current position in the world  
3. No physical drop or gravity is simulated  

---

## Gripper Behavior

- The gripper does not simulate real finger movement  
- It does not apply forces or pressure  
- It only triggers the attach / detach logic  

There is no verification whether the object is actually grasped correctly.

---

## Suction Pump Behavior

- The suction pump is simulated logically  
- No vacuum or pressure is calculated  

Additionally:

- There is no check whether suction would physically work  
- Objects can be attached even if it would not be possible in reality  

---

## Object Detection

- Detection is typically based on proximity (distance to tool)  
- No vision or sensor data is used  
- No collision-based validation is performed  

---

## Limitations

The interaction model has several limitations:

- No real physics simulation  
- No force-based gripping  
- No slipping or failure cases  
- No validation of successful grasp  

This means the system prioritizes simplicity over realism.

---

## Code Examples

For practical usage and examples, see:

[Gripper and suction pump](https://github.com/Stonehouse1703/DigitalTwin-for-MyPalletizer-260-M5-UnityVersion/wiki/Gripper-and-suction-pump)