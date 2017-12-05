How it works?

(Images of the circuit)

(https://mail.google.com/mail/u/0/?ui=2&ik=d37b6338d4&view=att&th=16022ddb755ace9d&attid=0.3&disp=safe&realattid=8667b2ba7b4e2c91_0.1&zw)
(https://mail.google.com/mail/u/0/?ui=2&ik=d37b6338d4&view=att&th=16022ddb755ace9d&attid=0.2&disp=safe&realattid=e723f5e89f4f677b_0.1&zw)
![](https://mail.google.com/mail/u/0/?ui=2&ik=d37b6338d4&view=att&th=16022ddb755ace9d&attid=0.3&disp=safe&realattid=8667b2ba7b4e2c91_0.1&zw)
![](https://mail.google.com/mail/u/0/?ui=2&ik=d37b6338d4&view=att&th=16022ddb755ace9d&attid=0.2&disp=safe&realattid=e723f5e89f4f677b_0.1&zw)

A wire is connected to the Arduino kit and every pin on Breadboard, as there is no specific pin we must choose to use, we have selected 8 pins for circuit, 2 pins for each color of light (one for Led, and one for its button) Pin 2 to red button, Pin 8 to red LED, Pin 3 to yellow button, Pin 9 for yellow led, and so on. The number of pin in Breadboard is random and placed to fit with the circuit design.


The Arduino kit is also connected to the power source (battery), there are both positive and negative ends on the Breadboard, and they are connected to Arduino kit and the circuit to control the flow of power.



There are a few LEDs on the board with push button and capacitor on each of them, each LED is linked with capacitor on one wire in the left, and is linked with its button with wire in the right, this measure allows the user to control the electric flows from battery to LED light, when the push button is pressed, the LED will light up and one unique sound will be make up using the buzzer that is on Breadboard, and is connected by wire on the circuit that is able to make a unique sound of each LED, when the button of the LED is pressed. The capacitor in every LED is to prevent the happening of short circuit problem.

In this gameplay, there are four LEDs, so there are 4 different sounds with each LED.

As mentioned, the game starts by itself, what the player does is to press the button in which the LEDs have lighted up, every button needs to be pressed according to the order, one wrong button means a fail to the game.

Another important of how the circuit works is the code, it controls how the circuit functions. In here, we have the code to allow the circuit light lights up when the power is ON, and there is no light when there is no power. And we also set the time that allows the light to light up after the specific push button is pressed. 

As the game starts with the random lights the LEDs light up on its own, a random sequence of LEDs will light up to the user, follow up with the proper sound that corresponding to each light, it repeats with when the user/ player pressed buttons that accords to the random lights, the game will become harder and harder to play as the player continue to play the game (speed increases and increases as time goes by), and every time the numbers of lights light up will increase until the player makes a mistake, that he is unable to follow with the gameplay and lose, then all LEDs will be flashing and the buzzer will play a long sound to indicate the player has lost in playing the game.

