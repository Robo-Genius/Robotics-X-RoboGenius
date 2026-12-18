# Self-Balancing Robot

A two-wheel inverted-pendulum robotics project by Marwane Haddane, contributed to the RoboGenius robotics collection.

## Hardware and control

Arduino Uno, MPU6050 DMP, L298N, geared DC motors and custom SolidWorks chassis.

| PID parameter | Value |
|---|---:|
| Kp | 60 |
| Ki | 270 |
| Kd | 2.2 |
| Software setpoint | 180° |
| Configured sample interval | 10 ms |

```mermaid
flowchart LR
 A[Pitch target] --> B[PID controller] --> C[Motor driver] --> D[Robot]
 D --> E[MPU6050 DMP] --> B
```

[Standalone project repository](https://github.com/Marwane-Haddane/self-balancing-robot) — firmware, CAD and documentation publication pending verification.
