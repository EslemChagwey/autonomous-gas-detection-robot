# Autonomous Gas Detection Robot

A 4-wheel mobile robot for industrial gas-leak inspection. An ESP32 drives the robot, reads its sensors and triggers alarms. An ESP32-CAM provides images, and a web dashboard shows live status, a gas heatmap and the most likely danger zone.

Academic project (CDIO), ESPRIT, 2025/2026.

> **Status:** design and documentation published. Source code is being cleaned up and will be added here.

![Robot prototype](docs/images/prototype.jpg)

## Features

- **Gas monitoring:** MQ-2 / MQ-135 sensor, with a buzzer and warning beacon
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
| MQ-2 / MQ-135 | Gas detection |
| HC-SR04 / SRF05 | Obstacle distance |
| Temperature sensor | Ambient temperature |
| GPS module | Positioning |
| 4 x JGA25 DC gear motors (12 V) | Drive |
| 2 x L298N | DC motor drivers |
| NEMA 17 + stepper driver | Camera lift |
| Buzzer, warning beacon | Local alarm |
| Rechargeable battery + buck converter | Power |

![Wiring diagram](docs/images/wiring.jpg)

Main pins in the standalone firmware:

| Signal | ESP32 pin | Note |
|---|---|---|
| Ultrasonic TRIG | GPIO 5 | |
| Ultrasonic ECHO | GPIO 35 | Through a 5 V to 3.3 V divider |
| MQ analog output | GPIO 34 | ADC1 |
| Buzzer | GPIO 13 | Through a transistor |
| Beacon | GPIO 12 | Through a MOSFET |

## Software

The project has two software configurations.

### Standalone: no router or server

The robot creates its own Wi-Fi network and talks to the dashboard over WebSocket.

```mermaid
flowchart LR
    S[Sensors] --> R[ESP32 robot: Wi-Fi access point]
    R --> M[Motors, buzzer, beacon]
    C[ESP32-CAM] -->|HTTP /capture| R
    R <-->|WebSocket| D[Web dashboard]
```

### Connected: FastAPI backend

The robot and camera join a local network and use HTTP only (REST and MJPEG).

```mermaid
flowchart LR
    R[ESP32 robot] <-->|REST| B[FastAPI backend]
    C[ESP32-CAM] -->|POST /upload-frame| B
    B -->|GET /video-stream| D[Web dashboard]
    B <-->|REST| D
```

![Dashboard in simulation mode](docs/images/dashboard-simulation.jpg)

*Dashboard in simulation mode, showing sample data.*

## Tools

SolidWorks, Cirkit Designer, Arduino IDE, Visual Studio Code, Cursor

**Languages and libraries:** C++ (Arduino), Python (FastAPI), HTML, CSS, JavaScript

## Limitations

- Educational prototype. It is **not** certified for explosive atmospheres and must not be used as a safety device.
- MQ sensors need warm-up and calibration, so ppm values are indicative.
- The network interfaces are meant for a trusted local network only.

## Roadmap

- Publish the cleaned source code
- Greater navigation autonomy
- More advanced prediction from real measurement data

## Contact

Chagwey Eslem, electromechanical engineering student at ESPRIT, Tunisia

[github.com/EslemChagwey](https://github.com/EslemChagwey)
