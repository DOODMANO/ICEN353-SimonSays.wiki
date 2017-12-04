Introduction

In this game play, the game will light up its LEDs on its own, then the user needs to press the LEDs according to the lighted LEDs to win. In order to make this happens, we need to design the circuit for this game, then we need prepare the kit by acquiring the necessary hardware, apply the circuit we wrote on paper with the Arduino kit, and after the kit’s set up is finished, we tested it to see whether it works, if it failed to work due to any reasons, we will fix it to make sure it works fine in the end.

Technical view 

As shown in picture, a sample of Simon Says Game is expressed with a circuit with all necessary components, includes: 
-	1 Arduino board, 1 Breadboard
-	a few sets of wires (colored in green, orange, yellow, blue, white, (black and red for ground and power))
-	Power (battery)
-	LEDs: 1x Green, 1x Blue, 1x Yellow, 1x Red
-	Push buttons
-	Buzzer
-	Capacitors, 4 resistors, each is 330 ohm
-	Codes that control the gameplay

  

How it works?

A wire is connected to the Arduino kit and every pin on Breadboard, as there is no specific pin we must choose to use, we have selected 8 pins for circuit, 2 pins for each color of light (one for Led, and one for its button) 
Pin 2 to red button, Pin 8 to red LED, Pin 3 to yellow button, Pin 9 for yellow led, and so on. The number of pin in Breadboard is random and placed to fit with the circuit design.

The Arduino kit is also connected to the power source (battery), there are both positive and negative ends on the Breadboard, and they are connected to Arduino kit and the circuit to control the flow of power.

There are a few LEDs on the board with push button and capacitor on each of them, each LED is linked with capacitor on one wire in the left, and is linked with its button with wire in the right, this measure allows the user to control the electric flows from battery to LED light, when the push button is pressed, the LED will light up and one unique sound will be make up using the buzzer that is on Breadboard, and is connected by wire on the circuit that is able to make a sound of each LED, when the button of the LED is pressed. The capacitor in every LED is to prevent the happening of short circuit problem.

In this gameplay, there are four LEDs, so there are 4 different sounds with each LED.

As mentioned, the game starts by itself, what the player does is to press the button in which the LEDs have lighted up, every button needs to be pressed according to the order, one wrong button means a fail to the game.

Another important of how the circuit works is the code, it controls how the circuit functions. In here, we have the code to allow the circuit light lights up when the power is ON, and there is no light when there is no power. And we also set the time that allows the light to light up after the specific push button is pressed. As the game starts with the random lights the LEDs light up on its own, it repeats with when the user/ player pressed buttons that accords to the random lights, and every time the numbers of lights light up will increase until the player unable to follow with the gameplay and lose.



Conclusion

In this project, I realized creating a circuit design could be challenging, one small mistake in the placement of pins, or the misuse of codes can leads to a fail designed circuit, it may not works, or the results it worked is not correct. From the step- by- step process I had with my fellow groupmate and circuit master Bill Fung, I learned and mastered the concepts of how this circuit works, and is able to form this work.


