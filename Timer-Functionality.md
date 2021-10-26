### The game timer presented several technical challenges and its functionality will be explained here

At a fundamental level, all the timer needs to do is count down from the allotted play time (15 minutes) and when time runs out, redirect the player to the "you lose" screen. However, we quickly realized that there were a number of edge cases that required programming logic to handle.

***

Here is the foundational code for the timer

![Code for timer display](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FTimer.png?alt=media&token=4b722dbe-ef1a-4a94-82e3-cadd05a8d51c)

This function creates an interval that runs every second in which the DOM timer element is updated using a "00:00" minute-second format as the timer decrements. Once the timer reaches zero, the interval is cleared/reset and the player is directed to the "/youdied" screen. 

The edge cases that required conditionals in the code were as follows: 
* the timer should be displaying only on scenes
* if the player beats the game before the timer runs out, the timer must disappear and the interval must be cleared/reset
* if the player returns to the tutorial screen, the timer must be paused and it must restart when the player starts the game again
* the timer must handle if the player beats the game with not enough time remaining for the victory narration to play

The last note of importance in regards to the timer is that for the Timer React component to have access to history, it must be nested within the React Router component in App.js