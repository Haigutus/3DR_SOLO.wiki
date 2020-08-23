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
| [[Compass]] |  |   |   |   |
| [[GPS]] |   |   |   |   |
| [[Gimbal]] |  |   |   |   |
| [[Camera]] | GoPro Hero | Supported: GoPro Hero 3+ Black  |   |   |
| [[Battery]] | LiPo 5.2Ah 16.8V |   |   |   |
| [[Battery Charger]] | 16.8V 3.3A |   |   |   |
| [[Remote Battery]] |  |   |   |   |
| [[Remote Charger]] | 8.3V 1.5A |   |   |   |

## Software

| Name | Description |   |   |
|---|---|---|---|
| [MAVLink](https://mavlink.io/en/) | MAVLink is a very lightweight messaging protocol for communicating with drones (and between onboard drone components). |   |   |
| [ArduPilto](https://ardupilot.org/) | Autopilot software ran on Pixhawk (GPL), [3DR Version](https://github.com/3drobotics/ardupilot-solo) |   |   |
| [PX4](https://px4.io/) | Autopilot software ran on Pixhawk (BSD) |   |   |
| [MAVProxy](https://github.com/ArduPilot/MAVProxy) | Ground satation using MAVLink protocol written in python. |   |   |


