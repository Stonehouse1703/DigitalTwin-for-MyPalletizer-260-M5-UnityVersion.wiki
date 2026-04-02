# World Creation (Objects & Environment)

This page explains how to create and manage objects in the simulation environment.

The world can be controlled via the `World` class using UDP communication.

---

## Initialization

Create a world instance:

```python
from mypalletizer import World

world = World()
```

Optional parameters:

```python
world = World(ip="127.0.0.1", udp_port=5006)
```

---

## Spawn Objects

You can spawn objects such as boxes, spheres, and cylinders.

### Example: Spawn a Box

```python
from mypalletizer import World, Box

world = World()

box = Box(
    name="box_1",
    position=(0.2, 0.1, 0.1),
    scale=(0.05, 0.05, 0.05),
    color=(255, 0, 0)
)

world.spawn(box)
```

---

## Object Types

Available object types:

- Box
- Sphere
- Cylinder

### Example

```python
from mypalletizer import Sphere

sphere = Sphere(
    name="sphere_1",
    position=(0.3, 0.0, 0.1),
    scale=(0.05, 0.05, 0.05),
    color=(0, 0, 255)
)

world.spawn(sphere)
```

---

## Delete Objects

Remove a specific object:

```python
world.delete("box_1")
```

---

## Clear World

Remove all objects:

```python
world.clear()
```

---

## Presets

You can load predefined scenes.

### Load preset

```python
world.load_preset("three_blocks")
```

Available presets include:

- three_blocks
- pick_and_place_basic
- sorting_task

---

## Full Example

```python
from mypalletizer import World, Box

world = World()

world.clear()

box = Box(
    name="pickup_box",
    position=(0.22, 0.08, 0.10),
    scale=(0.04, 0.04, 0.04),
    color=(255, 140, 0),
)

world.spawn(box)
```

---

## Notes

- Object names must be unique
- Position, rotation, scale must have exactly 3 values
- Scale values must be greater than 0
- Communication is done via UDP

