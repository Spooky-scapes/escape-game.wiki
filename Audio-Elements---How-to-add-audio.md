### We wanted to make our game as inclusive as possible, so audio descriptions are a big part of the game. 

## Add audio file to Firebase
To add an audio snippet to an object in the game, first add your audio file to the proper Firebase Storage folder.
![Where to upload your audio file](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FAddingAudio1.png?alt=media&token=8959eff0-3e9c-4aa6-93d7-fd3a7f491a6d)

## Create json file
In your code, if your scene does not have a sounds json file yet (should be titled something like "sceneOneSounds.json"), go ahead and create this file. Otherwise, open the file if it already exists.

In your sounds json file, create an array that holds objects whose keys are the name you want your audio file to have, and whose values are the link to the file as a string.

![Example of proper json file](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FAddingAudio2.png?alt=media&token=bf41d598-68f4-4ee5-9cb5-60b8c4f0d385)

**IMPORTANT**

To get the proper link to your audio file, go to Firebase, click on the specific file you want to link to, and copy the link address on the right side of the page. Paste this link into the proper place in your json file, and **add "allow-cors" to the end of the link.**

Example:

Copied link: 

https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/caw.mp3?alt=media&token=cd4cc366-1a6b-47f6-912b-5b5eb21096f2

Usable link: 

https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/caw.mp3?alt=media&token=cd4cc366-1a6b-47f6-912b-5b5eb21096f2/allow-cors

The "allow-cors" adds a header to your GET request that allows Cross Origin Reference Sharing, which means you can get data from an external source.

## Import your json file into your scene

Once your json file is ready, import it into your scene
**If you have not run "npm i" yet, do so now so that the json importer is installed in your project.**
It is helpful to name the import like so:

![import json file example](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FAddingAudio3.png?alt=media&token=89b1a823-d29a-41ff-9470-976c53c39a59)


In your scene, create an object for your audio files. The object keys should be the titles of your audio files, and the values will be Howl Audio objects.
![example audio files object in scene](https://firebasestorage.googleapis.com/v0/b/spooky-scapes.appspot.com/o/Helpful%2FAddingAudio4.png?alt=media&token=f2af559d-7cba-47f8-a7b1-74e2c5e20603)
When creating your Howl object, make sure to include 
* Your source, which references the json file you made (this is cleaner than putting the massive link here)
* html5: true

## Your Audio Files Are Now Created!

Now all you have to do is invoke them. 

Create the following two functions below your audio object:

`  const audioControl = (specifiedSound) => {
      playingAudio = specifiedSound
      !specifiedSound.playing() ? specifiedSound.play() : specifiedSound.stop() 
  }`


`  const stopAllAudio = () => {
    if(playingAudio !== "none"){
      playingAudio.stop()
    }
  }`

PlayingAudio must be defined globally at the top of your scene, before you start defining your functional component. It should be defined like so:

`let playingAudio = "none"`


Call the "audioControl" function and pass in your desired audio, like in this example:

`<img
          src={cassettePlayer}
          className="cassettePlayer"
          alt="small cassette player"
          onClick={(e) => {
            assetClicked(e);
            invokeCasset();
            let hasCasset = JSON.parse(window.localStorage.getItem("hasCasset"));
            if(hasCasset){
              audioControl(descriptions.riddle)
            } else {
              audioControl(descriptions.cassettePlayerEmpty)
            }
          }}
        />`


Make sure to insert the "stopAllAudio" function into your assetClicked function right before your switch statement, like so: 
` follow the code below

    narrationBox.innerHTML = ""

    stopAllAudio()

    switch (clicked) {
      case "boatPainting":`



