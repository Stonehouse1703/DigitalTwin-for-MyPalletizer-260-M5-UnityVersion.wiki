# Communication (UDP)

This page explains how communication between Python and Unity works.

The system uses UDP (User Datagram Protocol) for fast and simple data exchange.

---

## Overview

Communication is based on a client-server model:

- Python → sends commands  
- Unity → receives and executes them  

There are two main communication channels:

- Robot communication (port 5005)
- World communication (port 5006)

---

## Why UDP

UDP is used because:

- low latency  
- simple implementation  
- no connection setup required  

However:

- no delivery guarantee  
- no ordering guarantee  

---

## Data Flow

### Robot Control

Python sends commands to Unity:

- joint movements  
- LED control  
- end effector commands  

Unity receives and applies them to the robot.

---

### World Control

Python sends commands to Unity:

- spawn objects  
- delete objects  
- clear world  

Unity updates the simulation accordingly.

---

## Message Format

All messages are sent as JSON.

Each message contains:

- version (v)
- type (type)
- additional parameters depending on command  

### Example (Robot Move)

{
  "v": 1,
  "type": "move_joints",
  "j1": 0,
  "j2": 30,
  "j3": -20,
  "j4": 0,
  "speed": 50
}

---

### Example (Set End Effector)

{
  "v": 1,
  "type": "set_end_effector",
  "tool": "gripper"
}

---

### Example (Spawn Object)

{
  "v": 1,
  "type": "spawn",
  "object_type": "box",
  "name": "box_1",
  "position": { "x": 0.2, "y": 0.1, "z": 0.1 },
  "scale": { "x": 0.05, "y": 0.05, "z": 0.05 },
  "color": { "r": 255, "g": 0, "b": 0 }
}

---

## Unity Side

Unity runs UDP listeners:

- UnityUdpBridge → robot commands  
- WorldUdpBridge → world commands  

These components:

- receive messages  
- parse JSON  
- forward actions to controllers  

---

## Python Side

Python sends messages using UDP sockets.

This is handled internally by the library:

- Robot → robot commands  
- World → world commands  

The user does not need to handle networking manually.

---

## Limitations

Due to UDP:

- messages can be lost  
- no confirmation of execution  
- no synchronization guarantee  

In practice, this is acceptable for:

- simulation  
- rapid prototyping  

---

## Summary

- Communication uses UDP  
- Messages are JSON-based  
- Python sends commands, Unity executes them  
- Simple, fast, but not guaranteed delivery