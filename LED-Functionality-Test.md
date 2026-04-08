# Objective
Verify that the LED behavior is consistent between the real robot and the simulation.  
The test ensures that LED states are correctly triggered and synchronized.

[Video](https://youtu.be/MXGK0brN5OY)

# Test Setup
- Simulation environment running
- Real robot connected and controllable via Python interface
- Same commands sent to both simulation and real robot

# Test Procedure
1. Trigger different LED states (colors)
2. Execute identical commands in the simulation
3. Observe and compare the LED behavior on both systems
4. Repeat the test multiple times with different LED states

# Expected Results
- The LED reacts correctly to commands
- The LED states match between simulation and real robot
- Changes occur without noticeable delay
- No incorrect or unexpected LED behavior occurs

# Acceptance Criteria
- All LED states are displayed correctly
- No visible difference between simulation and real robot behavior
- No delays or incorrect states observed
- Consistent behavior across multiple executions

# Result
- [x] Pass
- [ ] Fail

# Notes
- Evaluation is based on visual observation only (no quantitative measurements performed)