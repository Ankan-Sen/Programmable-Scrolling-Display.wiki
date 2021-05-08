Welcome to the Programmable-Scrolling-Display wiki!
This project is based around an ESP8266 microcontroller and WS2812 LED Matrix. The text shown on the matrix can be sent wirelessly through the Blynk app.

Step 1 : Upload the given code to the esp8266 board. The required libraries can be downloaded from Libraries manager of Arduino IDE. (Put the auth token 
         and wifi credentials in the proper place.
Step 2 : Make the necessary connections as mentioned in the code.
Step 3 : In the Blynk app create a new project. You will receive an Auth token through email which is to be put in the required section of the code.
         In the app, from the widget box, add a Text Input box.
         Tap the text input box and configure its output pin to Virtual Pin V0. (Max length of the text string can also be changed as per need.)

That's it. The project is now ready to run !!
Put the desired message in the text box and it should show up on the matrix.

         