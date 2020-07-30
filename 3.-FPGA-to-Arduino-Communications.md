## Purpose & Design Requirements
Once the data from the current sensors has been logged to the FPGA, the data needs to be processed to determine the health of the DC-link capacitors using a genetic algorithm, neural network, differential evolution model, or some other algorithm. This data/signal processing is likely not feasible/realistically implemented on the FPGA in Verilog hardware description language, so the data must be transferred to a microprocessor; for the purposes of this project, the microprocessor selected was an Arduino. In order for the FPGA to communicate with the Arduino, communication protocols must be researched and implemented.

## Research
### Summary of Data Transfer Techniques in Digital Communications
* Parallel Communication: multiple bits of data are transmitted at the same time over a single communication bus
* Serial Communication: data bits are transmitted one at a time over a communication bus

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Serial_Comm_Comparison.JPG)

See Resources:
* [Serial Communication](https://learn.sparkfun.com/tutorials/serial-communication/all)
* [Serial Communication Protocols: The Basics](https://www.totalphase.com/blog/2017/08/serial-communication-protocols-the-basics/)
* [Serial Peripheral Interface (SPI)](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)
* [I2C](https://learn.sparkfun.com/tutorials/i2c)
* [Understanding the Difference Between UART and SPI](https://www.totalphase.com/blog/2016/06/spi-vs-uart-similarities-differences/)

## Design Proposition
To develop communication abilities between the FPGA and the Arduino, the SPI Serial Communication Protocol will be utilized. This communication technique was selected because it was recommended and upon investigation, it was found to be the simplest (minimal hardware usage) and fastest (highest throughput) technique to meet the design requirements. 

With this technique, the FPGA will be designated as the "parent" and the Arduino will be designated as the "child," where the defining feature of the parent is that it generates the serial clock that the communication system runs off of. Between these two devices, three signal lines will be connected, those being: MOSI (master out slave in), SCK (serial clock), and CS (chip select). In a traditional SPI setup, there is also a "MISO" (master in slave out) line, however for our implementation this extra line was not necessary. This standard connection is depicted by the block diagram below:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Comm_Block_Diagram.JPG)

According to the [Arduino SPI Library](https://www.arduino.cc/en/Reference/SPI), the wiring of this system must be such that the Arduino SCK is pin 13, MOSI is pin 11, and CS is pin 10, as depicted in the schematic below. The GPIO pins of the FPGA for SCK, MOSI, and CS were selected at random. The FPGA and Arduino are also connected with a common ground and the Arduino is powered by the 3.3V GPIO pin. Because all the signal lines go from the FPGA to the Arduino, we did not have to worry about stepping down the voltage, as the GPIO FPGA pins are rated at 3.3V and the Arduino can accept up to 5V. If we had included a MISO line, we would have had to implement a voltage divider circuit or other system to ensure that the GPIO pins on the FPGA wouldn't be damaged.


### Arduino-to-Arduino 8 bits
We first tested our SPI protocl by communicating between two Arduinos. We used the Arduino child code we plan on using for the final FPGA-to-Arduino system, and a parent code from Nick Gammon's forum. The parent Arduino code successfully sent data to the child Arduino, and the timing diagram for this parent code is shown below, sending, 8'b01000110 in this example.

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/NickGammon_SPI_Timing.png)

### FPGA-to-Arduino 8 bits

After ensuring that the Arduino-to-Arduino protocol worked, we then set to develop a parent code to be implemented on the FPGA in Verilog to send 8 bits of data. The image below shows the waveform logic analysis of this SPI Verilog module from ModelSim, with the reset manually driven high at 100 picoseconds and the clk manually set to the FPGA on-board 50MHz clk (period = 20ns).

ModelSim Timing Diagram for Test Data = 10101011:
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/FPGA%20Master%20SPI%20ModelSim%20Timing%20Diagram2.JPG)

As shown by the waveform diagram, the FPGA drives the chip select line (CS/SS) low to initiate communication. We are using data mode 0, where CPOL = 0 (SCL starts and is idle when low) and CPHA = 0 (MOSI is sampled on the rising edge of SCL). An interpretation of the standard SPI data modes in the context of Arduino communication that we refrenced can be found [here](http://www.gammon.com.au/spi). This data mode was chosen because it was most compatible with the child code we tested in the Arduino-to-Arduino test, which is described in further detail in the following paragraph. The state of the CS and MOSI lines are determined by a counter and are run directly off the FPGA on-board clock in sequential logic blocks.

For the Arduino child code, we primarily referenced the Arduino SPI library documentation, the example on [this Arduino forum](https://forum.arduino.cc/index.php?topic=66998.0) and the [microcontroller datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf), Section 18 SPI. The module utilizes the SPI.h library and the hardware based interrupt service routine to sample the data coming from the MOSI line (denoted SPDR or Serial Peripheral Data Register). 

TO test this system, the Arduino module reads in the data from the FPGA and displays it on the serial monitor in binary, which is how the test data is declared in the FPGA parent module.

### FPGA-to-Arduino 12 bits

After successfully sending 8 bits from the FPGA to the Arduino, we then proceeded to send 12 bits (because the ADC samples 12 bits) in two 8 bit samples, zero-padded for the first four bits. The resultant timing diagram for the Arduino parent code is shown below, with test data = 12'b100100100101.

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/12%20Bit%20Timing%20Diagram.JPG)

The Arduino code was also adapted to read in two bits at a time in the ISR, and the combine the two samples into one two bit integer. The collected data is then stored in a final storage array and displayed after all samples have been collected. The final Arduino code was later adapted to be compatable with the user-defined number of samples, and is further described in that section of the Wiki.