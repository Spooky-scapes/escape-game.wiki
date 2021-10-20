# Welcome to the escape-game wiki!

When creating our site we tried to be as inclusive as possible and as such, we've implemented voice commands! 
In order to adjust the voice command functionality you'll need to familiarize yourself with the [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API/Using_the_Web_Speech_API) and [Speech Recognition ](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition). We'd also advise you to read [React Speech Recognition ](https://github.com/JamesBrill/react-speech-recognition#readme). 

Speech recognition plays a major role in our app, you'll find multiple instances of voice commands the first that a user may find useful, and one that'd help you get acclimated to the api quickly is the "play" command in the lobby. Inside of lobby.js you'll find  
![Voice command snippet](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FScreen%20Shot%202021-10-19%20at%205.22.41%20PM.png?alt=media&token=061c58ab-c1b4-401a-9291-2fdc2971fa13)

To begin using SpeechRecognition, and the useSpeechRecognition hook, first install both using:
 `npm i react-speech-recognition` 

Then import SpeechRecognition and the useSpeechRegonition hook into your file as follows: 
 `import SpeechRecognition , {useSpeechRecognition } from "react-speech-recognition";`

In the snippet above you'll find that we've created an array "commands" that contains one object with two keys. The command key has a value of "Play" we'll revisit this object and that key value pair later. Moving towards the middle of the snippet you'll see that we've created an event listener, inside of that event listener note that we're using the startListening() SpeechRecognition method,`SpeechRecognition.startListening()` allows us to start listening for user voice commands, or any other user audio inputs. Toward the end of the snippet you'll see a similar method stopListening() which will stop SpeechRecognition from listening `SpeechRecognition.stopListening()`. Returning to that object we created in the commands array, as discussed before we've passed in a command called "Play", upon listening, our app will only react to the word "Play" while on this page. After receiving the word play via voice input we then get into the second key value pair in our object. This second key is always a callback, and the callback function is then used to handle the reception of the command its associated with. 