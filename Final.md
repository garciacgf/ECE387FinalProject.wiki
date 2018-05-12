For this project, there were two main components in the system. A transmitter and a receiver.
## In a Nutshell:

The transmitter was an Adafruit Flora gathering Accelerometer (MPU 6050) values and wirelessly (using NRF24l01) sending them to the receiver. Besides the accelerometer values, I also used a flex sensor with the Flora to transmit an order to honk at the receiver.

The receiver portion was an Adafruit chassis with 2 DC motors attached to each wheel (left and right). To drive these motors, I used the Adafruit MotorShield v2. Another aspect to this project was the ultrasonic sensor (HC-SR04), which was used to detect obstacles and cease all motor functions when one was encountered. For the "honking" aspect, I used an active buzzer.
* I was torn between using transistors or the Adafruit MotorShield to drive the motors, but subsequently I chose the Adafruit MotorShield for reliability and it's ability to reverse polarity, thus providing the option to move backwards.

## How to do it?

The Transmitter schematic can be found below. The small number of available pins in the Flora posed a threat due to all the facets used in the project. However, because the sensors all used different communication, only one power pin overlapped.
* The accelerometer used I2C communication, which the Flora is built to handle.
* The Flex sensor used voltage division with a 10K Ohm resistor and with flex sensor voltage read by analog input to determine how bent it was.
* The wireless communication chip used SPI communication. Although subtle and small, the Flora does support Hardware SPI in the subtle ICSP pins.
* The Neopixel is onboard and included with the Flora, so no connections are necessary.
![Transmitter Schematic](https://raw.githubusercontent.com/garciacgf/ECE387FinalProject/master/Flora.png)




The Receiver Schematic can be found below. There is no image of the Arduino Uno, because the Adafruit Motor Shield will sit on top of the Arduino and leaves access to all the pins.
* The MotorShield uses I2C communication
* The wireless communication chip again uses SPI communication.
* The ultrasonic sensor and the active buzzer simply make use of some digital pins
![Receiver Schematic](https://raw.githubusercontent.com/garciacgf/ECE387FinalProject/master/Receiver.png)


## Important Notes

* The polarity of the DC motors is hard to determine until testing so trial and error by switching the connection polarities of your motors will be the best way to determine what is "forwards" and "backwards" for each wheel.
* Although I call one a transmitter and the other a receiver, in reality **they are both acting as both transmitters and receivers**. The Flora does receive information from the RC car (besides Acknowledgement packets). When the car encounters and obstacle, it not only stops all motor functions, but it also transmits that information to the Flora glove, which in turn turns on the on-board Neopixel until the obstacle is gone.
* Because of the minumum transmission role the RC car receiver plays, I set up interrupts in the Flora transmitter to simply detect when a message was ready to be read (instead of constantly polling), which made the transmitter more efficient.
* 3 things were encoded simply by the transmitter and decoded by the receiver. First, the general direction (x = left right or y = forward backward). Second, the specific direction (if x, is it left or right. If y, is it forward or backward), and finally the order to honk was also encoded.
* How and why was it encoded? To increase efficiency of the NRF+ chips, the packet transmission and receipt size was set to 
 2 bytes instead of the standard 32 bytes. In those two bytes, all 3 pieces of information had to be embedded, so I simply made use of an integer and the powers of 10 to clearly and safely separate all 3 pieces of information into 1 single number. Refer to both pieces of code to see exactly how.
