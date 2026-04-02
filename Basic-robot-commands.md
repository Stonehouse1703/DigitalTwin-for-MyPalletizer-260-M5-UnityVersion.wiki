# Basic Robot Commands

This page describes the basic robot commands available in the Python interface for the MyPalletizer Simulation Environment.

When using the following functions, please first import the library and create a robot instance.

```python
from mypalletizer import Robot, RobotMode

robot = Robot(mode=RobotMode.VIRTUAL)
```

---

## Robot Initialization

### `Robot(mode, port=None, ip="127.0.0.1", udp_port=5005, baudrate=115200)`

- **function:** create a robot instance
- **Parameters:**
  - `mode`: robot mode
    - `RobotMode.VIRTUAL` → simulation only
    - `RobotMode.REAL` → real robot only
    - `RobotMode.BOTH` → simulation and real robot
  - `port`: serial port for the real robot
  - `ip`: UDP target IP for simulation
  - `udp_port`: UDP target port for simulation
  - `baudrate`: serial baudrate for the real robot

### Example

```python
from mypalletizer import Robot, RobotMode

robot = Robot(mode=RobotMode.VIRTUAL)
```

```python
from mypalletizer import Robot, RobotMode

robot = Robot(
    mode=RobotMode.BOTH,
    port="/dev/ttyUSB0",
    ip="127.0.0.1",
    udp_port=5005
)
```

---
## Joint Limits

The following table shows the valid angle ranges for each joint:

| Joint ID | Min (°) | Max (°) |
|----------|--------|--------|
| 1        | -162   | 162    |
| 2        | -2     | 90     |
| 3        | -92    | 60     |
| 4        | -180   | 180    |

## Joint Movement

### `send_angles(j1, j2, j3, j4, speed=40)`

- **function:** move all joints to the given angles
- **Parameters:**
  - `j1`: joint 1 angle
  - `j2`: joint 2 angle
  - `j3`: joint 3 angle
  - `j4`: joint 4 angle
  - `speed`: movement speed, range `1 ~ 100`

### Example

```python
robot.send_angles(0, 30, -20, 0, speed=50)
```

---

### `send_angle(id, degree, speed=40)`

- **function:** move one joint to the given angle
- **Parameters:**
  - `id`: joint id, range `1 ~ 4`
  - `degree`: target angle
  - `speed`: movement speed, range `1 ~ 100`

### Example

```python
robot.send_angle(1, 45, speed=30)
```

---

### `sync_move_joints(j1, j2, j3, j4, speed=40)`

- **function:** move all joints synchronously
- **Parameters:**
  - `j1`: joint 1 angle
  - `j2`: joint 2 angle
  - `j3`: joint 3 angle
  - `j4`: joint 4 angle
  - `speed`: movement speed, range `1 ~ 100`

### Example

```python
robot.sync_move_joints(-90, 35, 0, 0, 20)
```

---

## Robot State

### `get_angles()`

- **function:** get the current joint angles
- **Return value:** current joint values as a string

### Example

```python
angles = robot.get_angles()
print(angles)
```

---

## LED Control

### `set_color(r, g, b)`

- **function:** set the robot LED color
- **Parameters:**
  - `r`: red value, range `0 ~ 255`
  - `g`: green value, range `0 ~ 255`
  - `b`: blue value, range `0 ~ 255`

### Example

```python
robot.set_color(255, 0, 0)
```

---

## Timing

### `sleep(seconds)`

- **function:** pause the program for a given number of seconds
- **Parameters:**
  - `seconds`: pause duration

### Example

```python
robot.sleep(2)
```

---

## End Effector Selection

### `set_end_effector(tool)`

- **function:** select the active end effector
- **Parameters:**
  - `tool`:
    - `"gripper"`
    - `"pump"`

### Example

```python
robot.set_end_effector("gripper")
```

```python
robot.set_end_effector("pump")
```

---

## Gripper Control

### `set_gripper_state(flag, speed, _type_1=1)`

- **function:** control the gripper state
- **Parameters:**
  - `flag`:
    - `0` → open
    - `1` → close
  - `speed`: movement speed, range `1 ~ 100`
  - `_type_1`: gripper type, default `1`

### Example

```python
robot.set_end_effector("gripper")
robot.set_gripper_state(1, 50)   # close
robot.set_gripper_state(0, 50)   # open
```

---

## Suction Pump Control

### `pump_on()`

- **function:** enable the suction pump

### Example

```python
robot.set_end_effector("pump")
robot.pump_on()
```

---

### `pump_off()`

- **function:** disable the suction pump

### Example

```python
robot.set_end_effector("pump")
robot.pump_off()
```

---

## Close Connection

### `close()`

- **function:** close the robot connection

### Example

```python
robot.close()
```

---

## Full Example

```python
from mypalletizer import Robot, RobotMode

robot = Robot(mode=RobotMode.VIRTUAL)

robot.set_color(0, 255, 0)

robot.send_angles(0, 30, -20, 0, speed=50)
robot.sleep(1)

robot.set_end_effector("gripper")
robot.set_gripper_state(1, 50)
robot.sleep(1)
robot.set_gripper_state(0, 50)

robot.set_end_effector("pump")
robot.pump_on()
robot.sleep(1)
robot.pump_off()

print(robot.get_angles())

robot.close()
```
