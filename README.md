# ROSMASTER A1 · Mobile robotics

I’m building an indoor navigation stack for a small Ackermann-steered vehicle. My first milestone was getting the physical sensors and ROS 2 drivers to agree on what hardware was connected.

**Latest hardware result** · On November 13, 2026, I measured roughly **10 Hz** on the Slamtec RPLIDAR C1’s `/scan` topic and inspected a scan with **720 range samples**. The vendor image had selected a different LiDAR driver.

[Bring-up notes and checks](docs/bring-up.md) · [Experiments and milestones](docs/roadmap.md)

## What works on the robot

| Component | Evidence |
|---|---|
| Raspberry Pi 5 and ROS 2 Humble | Verified the vendor containers, USB devices and ROS graph over SSH. |
| Gamepad and chassis | Observed joystick messages, rear-wheel rotation and front steering with the chassis on a stand. |
| LiDAR | Identified a driver mismatch, launched the C1 driver and verified the scan stream in the terminal. |

The first experiments use the vendor drivers. This repository currently documents hardware integration. The first custom ROS node and autonomous driving experiments are upcoming.

## Two paths through the system

The gamepad path and LiDAR path were checked separately. The diagram shows the interfaces observed during those sessions.

```mermaid
flowchart LR
    G[Gamepad] --> J[joy_node]
    J -->|/joy| C[joy_ctrl]
    C -->|/cmd_vel| D[driver_node]
    D -->|serial| B[Control board]
    B --> M[Drive and steering]
    D --> V["/vel_raw"]
    L[RPLIDAR C1] --> S[sllidar_ros2]
    S --> R["/scan · LaserScan"]
```

## What I learned from debugging

The ROS graph first appeared empty even though the driver processes were running. Checking the discovery domain explained the discrepancy. The LiDAR problem had a different cause. The driver opened the serial port but failed its device health check. Matching the launch file to the sensor label restored the stream.

The [diagnostic notes](docs/bring-up.md) describe how I separated USB visibility, container access, ROS discovery and sensor output.

## Next experiment

Visualize the scan in Foxglove on Windows. With the robot stationary, move a target and check that its measured direction agrees with the display. Then use a recorded scan to test a Python ROS 2 status monitor before comparing it with a C++ implementation.
