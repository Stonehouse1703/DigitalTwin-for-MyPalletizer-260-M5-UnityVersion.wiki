# End Effector Control (Gripper & Suction Pump)

This page explains how to select and control the end effector of the robot.

The MyPalletizer supports two tools:

- Gripper  
<img src="https://static.elephantrobotics.com/wp-content/uploads/2024/01/1.-myArmAdaptive-Gripper_1-300x200.png" width="300">

- Suction Pump  
<img src="https://static.elephantrobotics.com/wp-content/uploads/2024/01/4.-myArmSuction-Pump-2.0_1-1536x1024.png" width="300">


---

## Selecting the Tool

Before using a tool, you must select it:

```python
robot.set_end_effector(EndEffector.GRIPPER)
```

or

```python
robot.set_end_effector(EndEffector.PUMP)
```

Valid options are:

- "gripper"
- "pump"

---

## Gripper Control

After selecting the gripper, you can open and close it:

```python
robot.set_end_effector("gripper")

robot.set_gripper_state(1, 50)  # close
robot.set_gripper_state(0, 50)  # open
```

### Parameters

- `flag`
  - `1` → close  
  - `0` → open  

- `speed`
  - range: `1 – 100`

---

## Suction Pump Control

After selecting the pump, you can enable or disable it:

```python
robot.set_end_effector("pump")

robot.pump_on()
robot.pump_off()
```

---

## Important Notes

- You must select the correct tool before sending commands  
- Gripper commands only work when the gripper is active  
- Pump commands only work when the pump is active  

---

## Example

```python
from mypalletizer import Robot, RobotMode
from mypalletizer.robot import EndEffector


robot = Robot(mode=RobotMode.VIRTUAL)

# Use gripper
robot.set_end_effector("gripper")
robot.set_gripper_state(1, 50)

# Switch to pump
robot.set_end_effector("pump")
robot.pump_on()
```


## How It Works (Simulation Model)

In the simulation, the gripper and suction pump do not use real physics.

Instead, a simplified interaction model is used.

---

### Gripper

The gripper uses a **single interaction point** (attach point).

- This point is located between the gripper fingers  
- When an object enters this area, it can be "picked up"  
- The object is then attached to the robot  

There is:

- no real force simulation  
- no finger collision  
- no grip strength calculation  

---

### Suction Pump

The suction pump uses a similar approach:

- A **suction point** is defined  
- If an object is within this point, it is attached  

The pump does not simulate:

- vacuum physics  
- air pressure  
- surface conditions  

---

### Interaction Logic

For both tools:

- The system checks if an object is inside a defined area  
- If yes → the object is attached to the robot  
- If no → nothing happens  

This makes the interaction:

- simple  
- fast  
- predictable  

---

### Important Limitation

There is **no validation** whether a grasp would work in reality.

This means:

- objects will not slip  
- no failed grasps  
- no force-based interaction  

The simulation only checks:

> "Is an object at the interaction point?"

