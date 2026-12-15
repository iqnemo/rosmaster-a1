# Bringing up the ROSMASTER A1

[Project overview](../README.md) · [Experiment plan](roadmap.md)

## Test setup

The A1 uses a Raspberry Pi 5 running the vendor’s ROS 2 Humble environment in Docker. On the development machine I verified ROS 2 Jazzy in Ubuntu 24.04 under WSL2 with turtlesim and RViz. I inspected the hardware topics inside the robot’s Humble environment.

## November 12–13 · Finding the control path and sensors

| Symptom | Check | Finding |
|---|---|---|
| The control board appeared but the sensors and gamepad were missing. | Compared the Pi’s USB inventory before and after enabling the hub. | The hub had its own switch. The LiDAR adapter, camera and gamepad receiver appeared once the hub was enabled. |
| The ROS graph looked empty while driver processes were running. | Compared the shell’s ROS domain with the running nodes’ domain. | Matching the domain made the nodes visible. |
| The host could see the LiDAR but the initial container could not. | Checked the container device mappings and the vendor launch script. | On November 13, the full sensor container exposed the LiDAR. |

I traced the joystick message from `/joy` through the controller to `/cmd_vel`. The chassis driver communicates with the control board over serial. I observed steering and rear-wheel motion on a stand. The graph also exposed `/vel_raw` for velocity feedback. Pose estimation and floor tracking remain unverified.

## November 13 · Getting a scan

The T-mini launch configuration connected to a serial port, then failed the health query and scan startup. The installed sensor was labeled RPLIDAR C1. I switched to the matching launch file. The numbered USB port changed between sessions, so I checked the device alias before launching.

### Verification procedure

These checks assume a C1, an already configured Humble environment with the vendor device mappings and the `sllidar_ros2` package. The commands inspect the sensor stream and send no drive commands.

1. Check the USB inventory on the Pi and confirm which serial device is exposed to the sensor container.

   ```sh
   lsusb
   ls -l /dev/serial/by-id/
   ```

2. In the sensor container, confirm the device alias and start the C1 driver if it is idle.

   ```sh
   ls -l /dev/rplidar
   ros2 launch sllidar_ros2 sllidar_c1_launch.py
   ```

3. From another shell in the same ROS environment and domain, inspect a message and measure the receive rate.

   ```sh
   ros2 topic echo /scan --once --no-arr
   ros2 topic hz /scan
   ```

### Observations

| Measurement | Recorded result |
|---|---|
| Message | `sensor_msgs/msg/LaserScan` on `/scan` |
| Receive rate | Approximately 10 Hz during the check |
| Reported sample count | 720 ranges per scan in this configuration |
| Angular coverage | Approximately −π to +π radians |

For a zero-based sample index *i*, the beam angle is `angle_min + i * angle_increment`. I initially left out the starting angle. On this scan that would put a return about half a turn away from its actual bearing.

The rate is a short observation. A longer recording is needed to measure jitter and dropped messages. The scan geometry comes from the [ROS 2 LaserScan fields](https://github.com/ros2/common_interfaces/blob/humble/sensor_msgs/msg/LaserScan.msg) and depends on configuration.

## Open checks

The Windows viewer was installed, but the bridge was missing in the sensor container at the last check. The next test is to confirm a live scan in its sensor frame. Camera detection over USB and discovery of an IMU topic still need follow-up checks on the messages themselves.
