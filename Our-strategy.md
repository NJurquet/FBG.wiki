## SIMA

For the superstar and groupies, we were targeting the maximum number of points we could get with SIMA, which is `40 points`.

All SIMA must be started by pulling a reed switch rope so it knows when the match starts.

**Obstacle avoidance**

To homologate each SIMA, they must not enter in contact with other robots, so made sure to stop when detecting an obstacle.
It always check if there is an obstacle with 2 ultrasonic sensors, if it does, it enters an obstacle avoidance state that stop the motors and check again for obstacle.
If there is no (or no more) obstacle, it continues where the robot was previously.

Note that the left or right US sensor, depending on if it starts on yellow or blue side, should be temporarily disabled at the beginning, as the private cans near the stage are completely in the range of those sensors.

**The superstar is valid on stage at the end of the match `5 points`**

We decided to adopt a line following strategy for the movement of our SIMA.
The lines drawn on the playing field and their optimal position made this option viable to test.

All of our SIMA have 2 IR sensors, each one placed on one side.
The general behaviour is to turn right if the right sensor detects white, turn left if the left sensor detects white and move forward if both detects either black or white.

**The superstar is close to the stage edge at the end of the match `15 points`**

To ensure the superstar stop at a position from the stage that is as close as possible to the edge, a timer was used to statically stop based on a specific time value. This value is hardcoded.
To ensure more robust results, the turning "power" was used dynamically, so in the initial straight line it does not turn much (reducing time uncertainty), but in the 90° turn it does it with more power.

**Areas of the pit are occupied by at least one team groupie at the end of the match `10 points`**

By having 2 groupies, we targeted the 2 areas on our side to get `2 * 5 points`.
The idea was to follow the line until detecting the first perpendicular line (on the first area).

The groupie placed on the nearest line (bottom) from the front of the playing table has less distance to travel to reach the perpendicular line, so it was assigned to enter the second area.
The groupie placed on the furthest line (top) from the front of the playing table has more distance to travel to reach the perpendicular line, so it was assigned to enter the first area.

The way we managed entering the different areas was simple. If it should go to the first one it turns heavily, and if it should go to the second one it turns slowly.

**Note:** In order to pass that initial line reunion, the top groupie should just go forward when detecting both white as the line is almost straight, and the bottom groupie turn left or right depending on if we are on blue or yellow side.

**All SIMA make the party `10 points`**

Those points were obtained by placing a servo motor with a LED on all the SIMA so they all have a rotating and toggling LED simulating a party environment.
After reaching their goal or the time limit of 100 seconds, all SIMA enter a celebration state runing indefinitely.

## Big Bot
Our overall strategy was pretty simple, because our movement precision didn't allow us to do multiple rotations in a row, we minimized the number of rotations and decided to go directly to the end after the banner deployment.
`The target score on the LCD is set on 30`

### Init

The Init phase is needed to fit into the limit of the competition:
- Firstly the front servos will go into an Init state to then be easily retractable.
- Then, the back servo will go into its 1st state, after that we can put the banner into place in its slope.
- Finally, we must turn off the 5V power to retract the front claws to fit into the un-deployed perimeter limits.

### Action phase

- After having everything setup we can pull the reedswitch when the match begins, the servos will pass in deployed state and the claws will fall into place.
- The robot can then move forward and deploy the weight of the banner (2nd state of the back servo), then it goes back nearly against the terrain limit to push the weight and the back servo (3rd state) deploys the banner itself, if the deployement is good we gain `20 points`.
- The robot goes then into phase 2, its objective is to go into the end zone, but it will have to wait that the SIMAs are out of the way.  
We used a custom timer to tell the robot to wait for the 95th second before going into the final zone after that is has 5 seconds to enter it and to stop (largely enough), if it succeeds it will give us `10 points`.

The total points given by the Big Bot if everything goes to plan is the addition of the real points + the LCD prediction bonus : 
`20 + 10 + (30 - 30 + 20) = 50`.

## Total

Our maximum if everything goes right is : `90 points`.