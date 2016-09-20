This is my custom UI code. I made an impossible test/MASH game.

[Link to localhost](http://localhost:8000/SceneSetup-Practice/)

```javascript
//The Impossible Test ///////////////////////////////////
//By Anna Kraemer     //////////////////////////////////
//September 9th 2016  /////////////////////////////////

'use strict';


var floor = Math.floor;
var stage = new Stage();
// variables for scenes
var openingScene,
startScene, pourquoiScene,
twoButtonScene, twoButtonDescScene,
dieButtonScene, fourButtonScene, marryButtonScene, sixButtonScene, labelScene, richScene, romanceScene;

function preload() {
}


function setup() {
  resizeCanvas(windowWidth, windowHeight);

  initMenuVariables();
  var oneButtonName = ["START"];
  var startAction = [startButtonAction];
  startScene = new ButtonsScene("The Impossible Test",
                                      "by Anna Kraemer",
                                      oneButtonName,
                                      startAction,
                                      null,
                                      null);
  stage.addScene('StartScene', startScene);
  
  var buttonNames = ["Oui", "Peut etre"];
  var buttonActions = [ouiButtonAction12, peButtonAction22];
  pourquoiScene = new ButtonsScene("Pourquoi tu gaches ta vie?",
                                          "Qu'est-ce que c'est que ca?",
                                          buttonNames,
                                          buttonActions,
                                          homeAction,
                                          null);
  stage.addScene('PourquoiScene', pourquoiScene);
  
  var buttonActions = [ouiButtonAction12, peButtonAction22];
  
  twoButtonScene = new ButtonsScene("Two Button Scene",
                                      null,
                                      buttonNames,
                                      buttonActions,
                                      homeAction,
                                      nextAction);
  stage.addScene("TwoButtonScene", twoButtonScene);
  
  var buttonDescActions = [twoButtonDescAction1, twoButtonDescAction2];
  twoButtonDescScene = new ButtonsScene("Do you want to play MASH with me?",
                                          ":D",
                                          buttonNames,
                                          buttonDescActions,
                                          null,
                                          nextAction);
  stage.addScene("TwoButtonDescScene", twoButtonDescScene);
  
  var button4Names = ["Mansion", "Apartment", "Shack", "House"];
  var button4Actions = [mansionButtonAction, aptButtonAction, shackButtonAction, houseButtonAction];
  fourButtonScene = new ButtonsScene("MASH?",
                                      null,
                                      button4Names,
                                      button4Actions,
                                      null,
                                      nextAction);
  stage.addScene("FourButtonScene", fourButtonScene);
  
  var wowButtonName = ["WOW MAN"];
  var richAction = [richButtonAction];
  richScene = new ButtonsScene("Have fun in your mansion",
                                      "You're too greedy for this game! \nGo away!",
                                      wowButtonName,
                                      richAction,
                                      null,
                                      null);
  stage.addScene('RichScene', richScene);

  var button3Names = ["Alone", "Young", "I'll never die!"];
  var button3Actions = [aloneButtonAction, youngButtonAction, neverButtonAction];
  dieButtonScene = new ButtonsScene("How will you die?",
                                        null,
                                        button3Names,
                                        button3Actions,
                                        null,
                                        nextAction);
  stage.addScene("DieButtonScene", dieButtonScene);

  var button5Names = ["Someone in DPEA", "Someone NOT in DPEA", "Je ne sais pas", "Nope", "42"];
  var button5Actions = [dpeaButtonAction, notDPEAButtonAction, saisButtonAction, nopeButtonAction, fortyButtonAction];
  marryButtonScene = new ButtonsScene("Who will you marry?",
                                     null,
                                     button5Names,
                                     button5Actions,
                                     null,
                                     nextAction);
  stage.addScene("MarryButtonScene", marryButtonScene);
  
  var romanceAction = [romanceButtonAction];
  romanceScene = new ButtonsScene("Have fun!",
                                      "Ooh Engineering romance!",
                                      wowButtonName,
                                      romanceAction,
                                      null,
                                      null);
  stage.addScene('RomanceScene', romanceScene);
  
  var button6Names = ["Oui", "Peut Etre", "Je ne sais pas", "Nope", "42", "Button 6"];
  var button6Actions = [ouiButtonAction13, peButtonAction23, saisButtonAction33, fourButtonAction, fiveButtonAction, sixButtonAction];
  sixButtonScene = new ButtonsScene("6 Buttons",
                                     null,
                                     button6Names,
                                     button6Actions,
                                     null,
                                     nextAction);
  stage.addScene("SixButtonScene", sixButtonScene);
  
  labelScene = new LabelScene("Try Again!", "Better luck next time", homeAction, nextAction);
  stage.addScene("LabelScene", labelScene);
  
 stage.transitionTo('StartScene');
}

function draw() {
  stage.draw();
}



function homeAction(){
  stage.transitionTo('StartScene');
  //    comm.pause();
}

function nextAction(){
  stage.transitionTo('StartScene');
  //    comm.pause();
}

function startButtonAction()
{
  console.log("Start Button pressed");
  stage.transitionTo('PourquoiScene');
}

function button1DescAction()
{
  console.log("button1DescAction button pressed");
  stage.transitionTo('TwoButtonScene');
}

function ouiButtonAction12()
{
  console.log("Oui Button pressed");
  stage.transitionTo('TwoButtonDescScene');
}

function peButtonAction22()
{
  console.log("Peut Etre Button pressed");
  stage.transitionTo('LabelScene');
}

function twoButtonDescAction1()
{
  console.log("Oui button pressed");
  stage.transitionTo('FourButtonScene');
}

function twoButtonDescAction2()
{
  console.log("Peut Etre Button pressed");
  stage.transitionTo('RichScene');
}

function ouiButtonAction13()
{
  console.log("3 Button Oui  pressed");
  stage.transitionTo('LabelScene');
}

function peButtonAction23()
{
  console.log("3 Button Peut Etre pressed");
  stage.transitionTo('LabelScene');
}

function saisButtonAction33()
{
  console.log("3 Button Je ne sais pas pressed");
  stage.transitionTo('FourButtonScene');
}

function fourButtonAction()
{
  console.log("Nope Button Action pressed");
  stage.transitionTo('MarryButtonScene');
}

function fiveButtonAction()
{
  console.log("42 Button Action pressed");
  stage.transitionTo('SixButtonScene');
}

function sixButtonAction()
{
  console.log("6th Button Action pressed");
}

function richButtonAction()
{
  console.log("rich Button pressed");
  stage.transitionTo('LabelScene');
}

function mansionButtonAction()
{
  console.log("Mansion Button pressed");
  stage.transitionTo('RichScene');
}

function aptButtonAction()
{
  console.log("Apartment Button pressed");
  stage.transitionTo('DieButtonScene');
}

function shackButtonAction()
{
  console.log("Shack Button pressed");
  stage.transitionTo('DieButtonScene');
}

function houseButtonAction()
{
  console.log("House Button pressed");
  stage.transitionTo('DieButtonScene');
}

function aloneButtonAction()
{
  console.log("alone Button pressed");
  stage.transitionTo('MarryButtonScene');
}

function youngButtonAction()
{
  console.log("young Button pressed");
  stage.transitionTo('MarryButtonScene');
}

function neverButtonAction()
{
  console.log("never Button pressed");
  stage.transitionTo('MarryButtonScene');
}

function dpeaButtonAction()
{
  console.log("DPEA Button pressed");
  stage.transitionTo('RomanceScene');
}

function notDPEAButtonAction()
{
  console.log("Not DPEA Button pressed");
  stage.transitionTo('RomanceScene');
}

function saisButtonAction()
{
  console.log("Sais Button pressed");
  stage.transitionTo('LabelScene');
}

function nopeButtonAction()
{
  console.log("Nope Button pressed");
  stage.transitionTo('LabelScene');
}

function fortyButtonAction()
{
  console.log("42 Button pressed");
  stage.transitionTo('LabelScene');
}

function romanceButtonAction()
{
  console.log("romance Button pressed");
  stage.transitionTo('LabelScene');
}

// all these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);
```