## Mechanical

_Everything related to the mechanical part of the robots: body (materials, dimensions), 3D prints, tools/software used..._
- **3D Printed Parts**: Custom mounts and supports [3D files .STL and .STEP](https://github.com/NJurquet/FBG/tree/main/SIMA/3D_design)

## Hardware

_Circuit diagram, components, BOM, power supply..._

## Software

The SIMA code was written and used with [Arduino IDE](https://www.arduino.cc/).

Code was developped using **OOP** (Object Oriented Programming) by creating classes for each of the FSM and hardware.
Classes are created by using a `.h` header file for definitions and a `.cpp` C++ file for implementation.

SIMA are using a **FSM** by always being in a `State`.
It then use each of the interfaced hardware classes to perform actions.

![SIMA Class Diagram](https://github.com/user-attachments/assets/2c630e6e-45ed-45e3-b297-d77f604b6bc3)

### Superstar

_Explain superstar specific code/behaviour: managing stage edge stop._

![Superstar FSM](https://github.com/user-attachments/assets/79b4ea46-c917-4794-a2f4-00d928d1a08e)

### Groupies

_Explain groupies specific code/behaviour: managing zone entering, switch for left/right start._

![Groupies FSM](https://github.com/user-attachments/assets/f3674b4c-3a5c-4fbd-88e5-a5802aa9b898)
