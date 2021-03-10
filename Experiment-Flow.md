This section will explain the user flow of the experiment, not including the pre-experiment part.

# Main Stages
1. Loading screen - this stage consists of creating a new session for this user.
2. Press To Start - this stage requires the user to press the start button in order to start the driving simulation.
3. Driving Simualtor - this stage is the main part of the experiment, where the user needs to choose a direction, in each turn.
4. Calculator - the user can also answer math questions in order to gain more points.

# Driving Console
![Driving Simulator GIF](https://firebasestorage.googleapis.com/v0/b/driving-simulator-tau-test.appspot.com/o/info-1%2Farrows-gif.gif?alt=media&token=2995f673-3447-40db-b96f-4222be14011b)

The driving console is where the user decides on which direction to go, when encoutering an obstacle.
Each direction button has an arrow pointing at the direction, and 2 badges - a red badge and a green badge. These badges display the points this user will gain in case of success (green) or failure (red).
The Rescue button gives the user an opportunity to skip this obstacle all together. The black badge inside the button displays the price of a rescue.
Above each direction button there's a box, which displays two pieces of information: 
* The number (under AutoAssist) represents the chance of **failing to pass**, calculated by the algorithm (this chance is calculated using the **computer error** variable - see Parameters for more information). 
* The blue area in the gauge (Under Human) represents the chance of **failing to pass**, as percieved by the user (this chance is calculated using the **human error** variable - see Parameters for more information).

# Calculator

This part of the screen is designated for the user to solve math problems, to gain more points. The problems consists of one 3-digits number (+) or (-) a 2-digits number. To submit an answer, the user needs to press the submit button. A correct answer will gain the user some amount of points, which can be seen inside the green badge. An incorrect answer will cause the math problem to change, without any change to the points.

# Mode toggle
The mode toggle controls the current driving mode, with 2 options:
* Manual - the user needs to decide which direction to take. The computer will only assist the user with a single number that represents the chance of failure (under AutoAssist). On top of that, the user has a simulated perception of the obstacle, which is represented by the guage. The fuller the guage, the bigger the chance to fail.
* AutoAssist - this mode enables the computer to take charge of the direction decision making. This means the user cannot influence the direction taken. The computer will choose based on EV, meaning - it will calculate the value it will statistically gain from each direction, and will choose the highest value (For example, sometimes, when the obstacle is hard enough, the computer will choose a rescue).

# Danger sign and Road GIF
At the top console there are two graphic elements:
* Danger Sign / Go Sign - the danger sign will be displayed when an obstacle was encountered. The go sign will be displayed when the vehicle is on the go.
* Road GIF - on the right, theres a GIF that displays an ilustration of the road. Whenever the user encounters an obstacle, the gif will display a rock on the road. Whenever the vehicle is on the go, the GIF will represent the look of the road from a moving vehicle. 