## Robot & actions

_Describe how the Big Bot work in terms of actions to earn points._

## Mechanical

_Everything related to the mechanical part of the robot: body (materials, dimensions), mechanisms (cans grabbers, stepper belt, wheels, tribune builder plate), 3D prints, tools/software used..._
- **Chassis**: MakerBeam 15mm profile set  
- **Wheels**: 2 × 65mm rubber wheels  
- **Caster Wheels**: 3 × 155mm caster wheels [🔗Product link](https://www.amazon.com.be/-/en/Bearings-Bearing-Transfer-Conveyor-Capacity/dp/B0CCXHRM29)
- **3D Printed Parts**: Custom mounts and supports [3D files .STL and .STEP](https://github.com/NJurquet/FBG/tree/main/BIG_BOT/3D_design)

## Hardware

### PCB schematic

The custom PCB used for our project was designed using [KiCad](https://www.kicad.org/).

[<img width="1217" alt="Schematic" src="https://github.com/user-attachments/assets/c6055871-ff3f-4e0d-9128-ae26e2decbf0" />](https://github.com/user-attachments/assets/c6055871-ff3f-4e0d-9128-ae26e2decbf0)

[<img width="919" alt="PCB Design" src="https://github.com/user-attachments/assets/16c9a974-e922-4ba3-9a7f-1badec9adfe9" />](https://github.com/user-attachments/assets/16c9a974-e922-4ba3-9a7f-1badec9adfe9)

### Circuit diagram

[![FBG-Big Bot Circuit](https://github.com/user-attachments/assets/93b75025-3866-4125-9513-51205375ecca)](https://github.com/user-attachments/assets/93b75025-3866-4125-9513-51205375ecca)


### 🔌 Power Supply

- **Main Batteries**:  
  - 1 × 12V 3S LiPo Battery [🔗Product link](https://www.amazon.fr/gp/product/B016ZP6SR2)
  - 1 × 17V 4S LiPo Battery [🔗Product link](https://www.amazon.fr/stores/page/822F2F34...)

- **Powerbank**: UGREEN 20000mAh [🔗Product link](https://www.amazon.fr/UGREEN-Batterie-20000mAh-Affichage-Compatible/dp/B0CSSRD4NT)

- **Voltage Regulation**: 1 × XL4016E1 DC-DC Step Down Buck Converter

---

### 🔁 Mobility

- **Motors**:  
  - 2 × 12V DC motors with wheels [🔗Product link](https://www.amazon.fr/gp/product/B07WP3XDLC)

- **Motor Driver**:  
  - 1 × L298N Dual H-Bridge Motor Driver

- **Stepper Motor**:  
  - 1 × Nema 17 Bipolar Stepper Motor (59Ncm, 2A) [🔗Product link](https://www.amazon.com.be/-/en/STEPPERONLINE-Bipolar-Stepper-42x48mm-Connector/dp/B00PNEQKC0)

---

### 🎮 Control & Logic

- **Controller**:  
  - 1 × Raspberry Pi 4

- **Servo Control**:  
  - 7 × MG995 Digital Servo Motors  
  - 1 × DollaTek PCA9685 (16-Channel 12-bit PWM over I2C) [🔗Product link](https://www.amazon.com.be/-/en/DollaTek-PCA9685-Channel-12-Bit-Driver/dp/B0BKZC1XWR)

- **Limit Switches**:  
  - 2 × Momentary switches [🔗Product link](https://www.amazon.com.be/-/en/InduSKY-Switch-Momentary-Instant-Switches/dp/B08734MSDD)

- **Ultrasonic sensors**:
  - 7 x HC-SR04 [🔗Product link](https://www.amazon.com.be/-/en/Ultrasonic-Compatible-HC-SR04-Distance-Supports/dp/B0DRXYF81G)

- **PCB**: Custom-designed PCB (details TBD)

---

### Display

- **I2C LCD 4x20 characters**:  
  - 1 × HD44780 2004 Ecran LCD 4x20 [🔗Product link](https://www.amazon.fr/gp/product/B0822Q96CX/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&th=1)

---

### Remote access

- **USB dongle**: TP-Link TL-WN823N [🔗Product link](https://www.amazon.com.be/-/en/TP-Link-TL-WN823N-Miniature-Installation-Compatible/dp/B0088TKTY2)

## Software

### Code design

The code structure is based on a command & sequences pattern, it can be broken down into different parts :
- A series of interfaces with the hardware elements designed for an ease of use in the code
- Multiple commands calling the hardware interfaces and representing the actions needed of the robot (they obviously take arguments into parameters to tune the commands themselves), the commands are themselves separated into 2 types : 
  - A first one that is executed one time and then considered finished
  - A second one that gives a time needed for its execution (the majority of the commands, because the hardware needs some delays with the I2C for example)
- A series of sequences (in sequences creator) that represent the order of the needed actions
- A sequence manager that calls the commands and then the sequences one after the other
- A FSM that represents the continuous call of the sequence manager and permits interruption by the ultrasonic sensors
- Finally, a robot class that takes all the previous elements into one cohesive object

### Class diagram

[![FBG-Final Class Diagram_part1 drawio](https://github.com/user-attachments/assets/6140cb17-5a9b-4201-ab2c-a007727648f6)](https://github.com/user-attachments/assets/6140cb17-5a9b-4201-ab2c-a007727648f6)
[![FBG-Final Class Diagram_part2 drawio](https://github.com/user-attachments/assets/adf7513c-9b1c-40cb-9d83-16dc88c9bbf4)](https://github.com/user-attachments/assets/adf7513c-9b1c-40cb-9d83-16dc88c9bbf4)

### Flow Diagram
![Flow Diagram of the Big Bot ](https://i.imgur.com/ljCic9N.png)


### Libraries

Such as shown in the `requirements.txt`, here are the libraries used for gpio & hardware interfaces:
- `gpiozero`: version 2.0.1
- `adafruit-circuitpython-servokit`: version 1.3.19
- `RPLCD`: version 1.4.0
- `smbus2`: version 0.5.0

There is also some dev depedencices for unit tests:
- `pytest`: version 8.3.5
- `coverage`: version 7.6.12
- `pytest-cov`: version 6.0.0

### Software used

- To ease the work with the RPI we gave it a second WI-FI interface (it can create its own WI-FI while connecting to another one with access to internet).
- The first way to connect to the RPI was through a SSH connection (while being connected to its WI-FI). We primarly used [VSCode](https://code.visualstudio.com/) and its extention [Remote - SSH](https://marketplace.visualstudio.com/items/?itemName=ms-vscode-remote.remote-ssh). Being connected to the RPi network, we could easily access it without the need to know the IP address by using the local hostname `raspberryfbg.local`.
- The other way to connect to the RPI is by using [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/?lai_vid=dPM4M1eBlinV&lai_sr=10-14&lai_sl=l), it enable an access to the UI of the RPI (even if it leads to a delay in the actions).
→ More info in [README.md](https://github.com/NJurquet/FBG/blob/main/README.md)
