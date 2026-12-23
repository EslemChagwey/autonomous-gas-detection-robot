# Autonomous Gas Detection Robot

A 4-wheel mobile robot for industrial gas-leak inspection. An ESP32 drives the robot, reads its sensors and triggers alarms. An ESP32-CAM provides images, and a web dashboard shows live status, a gas heatmap and the most likely danger zone.

Academic project (CDIO), ESPRIT, 2025/2026.

> **Status:** design and documentation published. Source code is being cleaned up and will be added here.

![Robot prototype](docs/images/prototype.jpg)

## Features

- **Gas monitoring:** MQ-series sensor, with a buzzer and warning beacon
- **Obstacle sensing:** ultrasonic sensor
- **Live dashboard:** robot state, alerts, history, map and gas heatmap
- **Danger-zone prediction:** estimates the zone most at risk from the recorded alert history
- **Camera:** ESP32-CAM on a motorised lift with adjustable height
- **Custom mechanics:** SolidWorks design, laser-cut MDF chassis, 3D-printed PLA parts

## Camera lift

A NEMA 17 stepper motor drives a 3D-printed pinion and rack to raise and lower the camera.

| Pinion and rack | Motor bracket and camera plate |
|---|---|
| ![Pinion and rack](docs/images/camera-lift-rack.jpg) | ![Motor bracket](docs/images/camera-lift-bracket.jpg) |

| Lift sizing | Value |
|---|---|
| Moving mass | 0.3 kg |
| Pinion diameter | 30 mm |
| Torque required | 0.044 N·m |
| Motor torque | 0.44 N·m |

## Mechanical design

| Specification | Value |
|---|---|
| Mass | 2.5 kg |
| Wheel diameter | 65 mm |
| Speed | about 1.2 m/s (calculated at 350 rpm) |
| Chassis | Laser-cut MDF |
| Brackets, gears, camera mount | PLA, FDM 3D printing |

![CAD assembly](docs/images/cad-assembly.png)

## Electronics

| Part | Role |
|---|---|
| ESP32 dev board | Main controller, Wi-Fi |
| ESP32-CAM (AI-Thinker) | Images and video |
| MQ-series gas sensor |
