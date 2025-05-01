### SIMA

_Explain which actions/points are we targeting and how did we manage to perform those actions._

### Big Bot
Our overall strategy was pretty simple, because our movement precision didn't allow us to do mutliple rotations in a row, we minimized the number of rotation and decided to go directly to the end after the banner deployment.
```The target score on the LCD is set on 30```
## Init
The Init phase is needed to fit into the limit of the competition:
- Firstly the front servos will go into an Init state to then be easily retractable.
- Then, the back servo will go into its 1st state, after that we can put the banner into place in its slope.
- Finally, we must turn off the 5V power to retract the front claws to fit into the un-deployed perimeter limits.
## Action phase
- After having everything setup we can pull the reedswitch when the match begins, the servos will pass in deployed state and the claws will fall into place.
- The robot can then move forward and deploy the weight of the banner (2nd state of the back servo), then it goes back nearly against the terrain limit to push the weight and the back servo (3rd state) deploys the banner itself, if the deployement is good we gain ```20 points```.
- The robot goes then into phase 2, its objective is to go into the end zone, but it will have to wait that the SIMAs are out of the way.  
We used a custom timer to tell the robot to wait for the 95th second before going into the final zone after that is has 5 seconds to enter it and to stop (largely enough), if it succeeds it will give us ```10 points```.

The total points given by the Big Bot if everything goes to plan is the addition of the real points + the LCD prediction bonus : 
```20 + 10 + (30 - 30 + 20) = 50```.

### Total
Our maximum if everything goes right is : ```90 points```.