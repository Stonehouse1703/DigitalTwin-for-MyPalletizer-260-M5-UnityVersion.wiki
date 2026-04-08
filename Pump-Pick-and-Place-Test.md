# Objective
Verify that the robot can move to the correct positions, pick up a component using the suction pump, transport it, and place it at the target location.  
The test also verifies that the simulation and the real robot behave consistently during the pick-and-place process.

[Video](https://youtu.be/NSgXPqluuLs)

# Test Setup
- Simulation environment running
- Real robot connected and controllable via Python interface
- Pump attached and operational
- Test component suitable for suction placed at a predefined pickup position
- Predefined target position for placement
- Same commands sent to both simulation and real robot

# Test Procedure
1. Move the robot to the predefined pickup position
2. Check whether the robot reaches the correct position above or at the component
3. Activate the pump to pick up the component
4. Verify that the component is securely attached via suction
5. Move the robot to the predefined target position
6. Deactivate the pump to release the component
7. Verify that the component is placed at the correct target location
8. Repeat the test multiple times with the same component
9. Repeat the test with different component positions if required

# Expected Results
- The robot reaches the correct pickup position
- The component is successfully picked up using suction
- The component remains attached during movement
- The robot reaches the correct target position
- The component is released correctly at the target location
- No unexpected movement, slipping, or dropping occurs
- The simulation and the real robot show similar behavior during the complete process

# Acceptance Criteria
- Pickup via suction is completed successfully
- Transport is completed without losing the component
- Placement is completed successfully
- No visible incorrect behavior occurs
- The overall behavior is consistent in simulation and on the real robot

# Result
- [x] Pass
- [ ] Fail

# Notes
- Evaluation is based on visual observation only (no quantitative measurements performed)