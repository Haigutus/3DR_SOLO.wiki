# Wiki for 3D Solo drone hardware and software

## Sources
[Solo Development Guide](https://3drobotics.github.io/solodevguide)

## Hardware

### Original Hardware

[Architecture Overview](https://3drobotics.github.io/solodevguide/concept-architecture.html)

| Name | Hardware | Description |   |   |
|---|---|---|---|---|
| [[Companion Computer]] | [[i.MX6]] | i.MX6 running Yocto Linux. The Linux system controls high-level operation of the copter: smart shots, camera and gimbal control, mobile app communication, and accessory interaction are all implemented in this layer. |   |   |
| [[Controller]] | [[i.MX6]] |   |   |   |
| [[Autopilot]] | Pixhawk 2.0 | The Pixhawk™ controls flight modes, stabilization, and recovery in the case of an RTL event (return-to-launch). Pixhawk™ communicates over the MAVLink telemetry protocol to both the on-board Linux computer and downstream devices like the Controller and mobile phone Solo apps. |   |   |
| [[Compass]] | Honeywell / HMC 5983 |   |   |   |
| [[GPS]] | u-blox / NEO-7N |   |   |   |
| [[Gimbal]] |  |   |   |   |
| [[Camera]] | GoPro Hero | Supported: HERO 3, 3+ or 4  |   |   |
| [[Battery]] | LiPo 5.2Ah 16.8V |   |   |   |
| [[Battery Charger]] | 16.8V 3.3A |   |   |   |
| [[Remote Battery]] |  |   |   |   |
| [[Remote Charger]] | 8.3V 1.5A |   |   |   |

## Software

| Name | Description |
|---|---|
| [MAVLink](https://mavlink.io/en/) | MAVLink is a very lightweight messaging protocol for communicating with drones (and between onboard drone components). Micro Air Vehicle Message Marshalling Library|
| [ArduPilto](https://ardupilot.org/) | Autopilot software ran on Pixhawk (GPL), [3DR Version](https://github.com/3drobotics/ardupilot-solo) |
| [MAVProxy](https://github.com/ArduPilot/MAVProxy) | Ground satation using MAVLink protocol written in python using Pymavlink. [3DR Version](https://github.com/3drobotics/MAVProxy)|
| [Pymavlink](https://github.com/ArduPilot/pymavlink) | Low level and general purpose MAVLink message processing library, written in Python [3DR Version](https://github.com/3drobotics/pymavlink) |
| [DroneKit](https://github.com/ArduPilot/pymavlink) | high level Developers API - implementation of the MAVLink protocol using Pymavlink and supported by ArduPilot, limited support by PX4. [3DR Version](https://github.com/3drobotics/dronekit-python) |
| [STM32 Loader](https://github.com/3drobotics/stm32loader) | Python script which will talk to the STM32 bootloader to upload and download firmware. |
| [PX4](https://px4.io/) | Autopilot software ran on Pixhawk (BSD) - Not supported |
| [ROS](http://wiki.ros.org/) | high level Developers API - (Robot Operating System) is a general purpose robotics library that can be used with PX4 - Not supported |
| [OpenSolo](https://play.google.com/store/apps/details?id=com.o3dr.solo.android&hl=en) | Firmware and Software life after 3DR, developed by community. All open sourced Solo systems including the sololink, shotmanager, Artoo STM32, IMX6, Vagrant VM, and Solo-Builder |
| [Solo App](https://play.google.com/store/apps/details?id=com.o3dr.solo.android&hl=en) | Original 3DR developed Android and IOS app. Development is discontinued, works only with original Solo FW (OpenSolo is not supported) and does not work with newer Android phones |
| [Solex App](https://solex-app.com/) | Third party Android App. Works with original FW and with OpenSolo |
| [SidePilot App](https://sidepilot.net/) | Third party IOS App. Works with original FW and with OpenSolo |


