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

_[Schematic image]_

### Circuit diagram

_[Circuit image]_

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

## Software

_Explanation of code structure and how it was designed. Class diagram, Sequence diagram, libraries, tools/software used...
The setup is already written in [README.md](https://github.com/NJurquet/FBG/blob/main/README.md)_