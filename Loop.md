The Loop it used to decouple the progression of game time from user input and processor speed. Almost every type of game needs one. A game loop runs continuously during gameplay. Each turn of the loop, it processes user input without blocking, updates the game state, and renders the game. It tracks the passage of time to control the rate of gameplay. This part of the program is really important as it will be the running code about 90% of the time the game is active.

In the first approximation after loading the resources, the loop will start running through 4 defined stages: process, update, render and postRender. Each of the stages will contain a bucket of functions to execute, the user will ad or remove functions from these buckets to add or delete functionality.

##Process
The initial stage, its purpose is to take care of actions such as input management.

##update 
Physics

##render
Update the display

##postRender
filtering
 