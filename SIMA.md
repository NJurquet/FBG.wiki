## Mechanical

_Everything related to the mechanical part of the robots: body (materials, dimensions), 3D prints, tools/software used..._
- **3D Printed Parts**: Custom mounts and supports [3D files .STL and .STEP](https://github.com/NJurquet/FBG/tree/main/SIMA/3D_design)

## Hardware

> [!IMPORTANT]
> All hardware is provided for 1 SIMA whether it is a superstar or groupie.
> The few specific components will be specified as such.

### Circuit diagram

[![SIMA Circuit](https://github.com/user-attachments/assets/dbcfc1a5-fc58-482c-8620-0522fe022629)](https://github.com/user-attachments/assets/dbcfc1a5-fc58-482c-8620-0522fe022629)

> [!NOTE]
> The superstar does not need the start left button, removing the usage of `pin 12`

### Power supply

- **9V battery**
- **Emergency button**: 1 × A01ES Twist release emergency stop push button [🔗Product link](https://befr.rs-online.com/web/p/emergency-stop-push-buttons/2195813)

### Control

- **Arduino**: 1 × Arduino UNO
- **ReedSwitch**: 1 × Magnetic reed switch [🔗Product link](https://amzn.eu/d/eelB27h)
- **Left/right side switch [Groupies]**: 1 × ON-ON 3 pins switch [🔗Product link](https://amzn.eu/d/4pn0QiK)

### Mobility

- **DC motors [Groupies]**: 2 × TT gear motor [🔗Product link](https://amzn.eu/d/1oLBnhu)
- **Chassis + motors [Superstar]**: 1 × 2WD miniQ Robot Chassis [🔗Product link](https://www.dfrobot.com/product-367.html)
- **Motor shield**: 1 × Adafruit motor shield v2 [🔗Product link](https://amzn.eu/d/iwLuhT3)

### Sensors

- **Ultrasonic sensor**: 2 × HC-SR04
- **IR sensor**: 2 × FC-51

### Celebration

- **Servo motor**: 1 × Micro servo SG90
- **LED**: 1 × Typical Arduino LED

## Software

The SIMA code was written and used with [Arduino IDE](https://www.arduino.cc/).

Code was developped using **OOP** (Object Oriented Programming) by creating classes for each of the FSM and hardware.
Classes are created by using a `.h` header file for definitions and a `.cpp` C++ file for implementation.

SIMA are using a **FSM** by always being in a `State`.
It then use each of the interfaced hardware classes to perform actions.

[![SIMA Class Diagram](https://github.com/user-attachments/assets/2c630e6e-45ed-45e3-b297-d77f604b6bc3)](https://github.com/user-attachments/assets/2c630e6e-45ed-45e3-b297-d77f604b6bc3)

### Superstar FSM

1. Loop in the `INIT` state until the reed switch is pulled, meaning the match has started.
2. Wait until the 85th second from the start of the match in the `WAIT` state, then move to the `CHECK_OBSTACLE` state.
3. `CHECK_OBSTACLE` will check the distance of each ultrasonic sensor and compare it to the obstacle distance treshold.
    - If the distance is below the treshold, an obstacle is detected, it moves to the `AVOID_OBSTACLE` state.
    - If the distance is above the treshold, no obstacle are detected, it moves to the rest of the logic which is the `FOLLOW_LINE` state.
4. When avoiding in the `AVOID_OBSTACLE` state, it stops the motors and directly return to `CHECK_OBSTACLE`.
5. `FOLLOW_LINE` state will read IR sensors and adapt motors direction to follow the line.
    - If it reaches the time at which the superstar should reach the stage edge, it moves to the `STOP` state.
    - Otherwise, it always go back to the `CHECK_OBSTACLE` state.
6. At anytime in the FSM, if it reaches the match time limit of 100 seconds, it moves to the `STOP` state, which stops the motors and directly moves to the `CELEBRATE` state.
7. Stays in the `CELEBRATE` state indefinitely to make the party (match has ended).

[![FBG-Superstar FSM](https://github.com/user-attachments/assets/30bbbe6c-92f0-4f04-b329-71ea31cf0c64)](https://github.com/user-attachments/assets/30bbbe6c-92f0-4f04-b329-71ea31cf0c64)]

### Groupies FSM

1. Loop in the `INIT` state until the reed switch is pulled, meaning the match has started.
2. Wait until the 85th (bottom groupie) or 87th (top groupie) second from the start of the match in the `WAIT` state, then move to the `CHECK_OBSTACLE` state.
3. `CHECK_OBSTACLE` will check the distance of each ultrasonic sensor and compare it to the obstacle distance treshold.
    - If the distance is below the treshold, an obstacle is detected, it moves to the `AVOID_OBSTACLE` state.
    - If the distance is above the treshold, no obstacle are detected, it moves to the rest of the logic which is the `FOLLOW_LINE` or `ENTER_ZONE` states depending on if the zone entering time is reached.
4. When avoiding in the `AVOID_OBSTACLE` state, it stops the motors and directly return to `CHECK_OBSTACLE`.
5. `FOLLOW_LINE` state will read IR sensors and adapt motors direction to follow the line, then go back to `CHECK_OBSTACLE` state.
6. `ENTER_ZONE` state will make the groupie move in a highly (top groupie) or slightly (bottom groupie) curved trajectory to reach its target area.
    - If it reaches the time at which the groupie has entered the area, it moves to the `STOP` state.
    - Otherwise, it always go back to the `CHECK_OBSTACLE` state.
7. At anytime in the FSM, if it reaches the match time limit of 100 seconds, it moves to the `STOP` state, which stops the motors and directly moves to the `CELEBRATE` state.
8. Stays in the `CELEBRATE` state indefinitely to make the party (match has ended).

[![FBG-Groupie FSM](https://github.com/user-attachments/assets/235582a3-ecf3-4de9-94fb-70042587ec1f)](https://github.com/user-attachments/assets/235582a3-ecf3-4de9-94fb-70042587ec1f)]