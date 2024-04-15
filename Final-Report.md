# Liam Fronk - ECE484
# Microphone Sensor (Sound Sensor) Interfacing Project

## Background:
This project contains three files:
microphoneSensor.c - C file that first takes in the inputs of two digital sound sensors, and then produces digital outputs that are either high or low based on the reading. 
compile_script.py - Python compile script, allowing the user to compile the c program using avr-gcc.
README.txt - Basic outline of the project
The following link is a demonstration of the file microphoneSensor.c: https://youtube.com/shorts/024X6dgaURs 
In the demonstration, the two sound sensors were set to different decibel thresholds using the potentiometer on the chip. The sensors were then connected to an Arduino Uno as inputs for microphoneSensor.c, and the program sent out two outputs to LEDs that turn on and off depending on whether the decibel threshold is met. As you can see in the video, the sensor on the left requires a louder sound to turn on the LED.

## Programming Notes: 
The compile script was fit to the specific computer that was used during the demonstration, and may need to be modified to fit the proper paths and com port.

## Interfacing Notes: 
The microphone sensor used in the demonstration can be found at the following link: https://www.amazon.com/DEVMO-Microphone-Sensitivity-Detection-Arduino/dp/B07R452F6J/ref=sr_1_1_sspa?dib=eyJ2IjoiMSJ9.A31fuHshVvjbNw0JX893ZaUsKl3MrsRXQQEvPFvpBhkZMsa4pY0MveLit2a1UbW6ZuF-8bvFpqOzKBAgclrbwLqkyx23Wkrwudew2AzdItl0lQHzy4fGxS-paQa1mby_sIeS31MLlf6Rk2kv61yAFzPJwlQqdNHFhwDOBOson3Ip5Ox0gbRIcZH98QopoLo2nMVL2FDyF4iIFuC_uM25VeJ5bxPNXnnkZ88zmvd32Pk.7pysA6_2phMLADvgZ5D2WEy8CHs7vXZ-rzoZqcPC_dg&dib_tag=se&keywords=Arduino%2BSound%2BSensor&qid=1713159345&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1 
The datasheet used to gather information on the peripheral can be found at the following link: https://pdf1.alldatasheet.com/datasheet-pdf/view/1284505/JOY-IT/KY-037.html
The sound sensor on this datasheet has an additional pin for an analog output, but is otherwise the same as the chip used for the demonstration.
The sound sensors used in this project are relatively easy to interface with. The only pins are VCC, GND, and OUT, which are all very easy to connect to. The potentiometer can easily be turned up and down using a fingernail or pen.