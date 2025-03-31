# What is our project

We are a team of students at ECAM in Brussels. 
We study electronics and i.t. and we are taking part to the [Eurobot](https://www.eurobot.org) contest in Belgium.
For the contest we need to create 3 kinds of autonomous robots:
### The groupie (PAMI)

We have 2 of them. Their goal is to reach an area of the playground after a certain amount of time.
They are controlled by an Arduino Uno and are equipped with infrared sensors to follow lines and Ultrasonic sensors to avoid obstacles.

[Image of the groupie]

### The superstar (PAMI)

We have 1 of this kind. It is meant to follow lines too and to climb up a hill to the stage of the playground. 
The closer to the edge of the stage it gets, the more points we earn.
This PAMI is controlled by an Arduino Uno and is also equipped with ultrasonic and infrared sensors.

[Image of the superstar]


### The Big Bot

This robot is the main one. It is allowed to be bigger and is meant to create tribunes with planks and cans.
We equipped it with electronical "grabbers" controlled by servo motors. It is controlled by a rabserryPi 4.

[Image of the Big Bot]

The robots will move on the playground shown on the below picture

![Capture d'écran 2025-03-31 203701](https://github.com/user-attachments/assets/f8035fce-03d8-47a4-b7d5-9f1140674d38)


# How to recreate our robots

The references of the components used for our robots are provided in the "3D design" folders of each robots.
#### [3D design folder of the SIMA](https://github.com/NJurquet/FBG/tree/Documentation/SIMA/3D_design)
#### [3D design folder of the big bot](https://github.com/NJurquet/FBG/tree/Documentation/BIG_BOT/3D_design)

Most of the components are available on Amazon, Makerbeam, Pololu Robotics and DFR robots.
We also 3D printed some components. Please find in the described "3D design" folders the designs of the robots (.STEP) and the parts we 3D printed (.STL) 


# What is our strategy 

Our strategy is to use 2 groupies, this should give us 10 points: 
* 2 x 5 points for area of the pit occupied

With the superstar we should earn 5 points at least:
* 5 points if the superstar is valid on stage
* 0 - 15 points in function of the position of the superstar on stage

We should also additionally earn 10 points for the "party" our PAMIs will throw at the end of the game

The goal of our Big Bot is to create tribunes of at least 2 floors.
If we create 2 tribunes of 2 floors each, it should give us 2 x (8 + 4) = 24 points.

For the deplacements of the Big Bot we plan to use a camera to locate tribunes and give the Big Bot instructions about the directions and the state it should take. If we don't manage to setup this with the equipment we have, we might hardcode the behaviour of the robot.