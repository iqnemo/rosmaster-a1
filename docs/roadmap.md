# Experiments and milestones

[Project overview](../README.md) · [Hardware evidence](bring-up.md)

## Verified

- [x] Bring up the development environment and access the Pi.
- [x] Diagnose USB visibility, container device access and ROS discovery.
- [x] Trace the gamepad command path and check actuator response on a stand.
- [x] Identify the installed C1 LiDAR, inspect scan geometry and measure the receive rate.

## Next checks

- [ ] Visualize a stationary scan in Foxglove and verify the direction of a moving target.
- [ ] Verify fresh IMU, RGB and depth data. Identify the source and frame of odometry.
- [ ] Record and replay a short sensor sequence. Confirm the same messages are available offline.
- [ ] Build a status-only ROS 2 monitor and test it on normal, invalid and missing readings.

## Planned experiments

| Question | Comparison | What to report |
|---|---|---|
| How accurately does the bicycle model predict a turn? | Predicted and measured turning radii | Error by steering setting and trial-to-trial spread |
| When does an IMU improve the pose estimate? | Wheel odometry and fused estimates on repeated routes | Final position and heading error against independent reference marks |
| What causes scan matching to fail? | Consecutive scans in distinctive and repetitive spaces | Alignment error, failures and examples of ambiguous geometry |
| How do tracking controllers handle tight turns? | Pure Pursuit and Stanley on the same feasible paths | Cross-track error, route completion and speed |

Later work may explore imitation learning and vision-language-action policies in simulation. The first goal is a repeatable baseline for sensing and control on the A1.
