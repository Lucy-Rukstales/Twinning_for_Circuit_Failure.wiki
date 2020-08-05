## Purpose & Design Requirements
In the capacitance health-monitoring system, there is value in being able to measure the current from the capacitors. This current would typically be measured using an oscilloscope, but could be made more efficient by having it "built in". To model an oscilloscope, an ADC will translate the data from the current sensor, then sending it to an FPGA. In the initial phases of this project, this ADC should be selected to be at least 100kHz, translating 12-bits using SPI Protocols.

## Research
Several ADC options were explored. These options included ADC's with sampling rates from kHz to GHz range, in both board and IC format. Some of the options explored include [THESE](https://docs.google.com/spreadsheets/d/1TMQojTCO37KI_jD_iJLNMQaBT711Mx73lutQQZgQCMY/edit?usp=sharing).

The ADC selected was the MIKROE-340, a 100kHz, 12-bit, board (datasheet linked [HERE](https://download.mikroe.com/documents/add-on-boards/other/mixed-signal/easyadc/easyadc-manual-v100.pdf)). This ADC demo board uses the MCP3204 ADC IC (datasheet linked [HERE](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf))

## Design Proposition
### Wiring Schematic
On the DE1-115 FPGA, the arrangement of the GPIO pins allows for the MIKROE-340 ADC board to easily be plugged in. This board can be connected to allow for either 50kHz or 100kHz sampling speeds. Note: Default FPGA GPIO pin voltage is 3.3V when set high.

5V, 100kHz Setup:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Control_100.JPG)
### ADC Clock Cycle Definition
When working with this ADC, all processing will occur on the falling edge of the 50kHz/100kHz clock. The diagram below shows the data transfer control stream. This control stream was modeled after the one noted on page 20 of the MCP3204 ADC IC datasheet (linked [HERE](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf)). Using the ADC's PIC notation, P3 is the clock (50kHz/100kHz), P4 is for MISO (MSB First), and P5 is for MOSI. The four phases in this diagram run in a loop, with the phases as follows: 1. Initialization; 2. Start Bit; 3. Control; 4. Data Transfer. Once enough data has been collected from the ADC, the loop will end by bringing CS high.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Timing_Digram.JPG)

### Control Code
Using the ADC Clock Cycle Definition, [Slow_ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Slow_ADC_Read_12bit.v) was created.

### Testing
(7/9) Testing is for 12 bits read through FPGA LEDs. This data has been stored in [ADC Testing](https://docs.google.com/spreadsheets/d/1kDp_yL9jpq3xRsFZvFfP8utniKVtEvwdp6AVEaiKPGw/edit#gid=0)

From ADC chip datasheet: digital output = Vin*4096/Vref

Function generator notes: setting the output impedance adjusts the magnitude of the signal's output to match the load and adjust for the function generator's internal impedance, in 50 Ohm mode the output is twice what is displayed on the f. gen's screen (ie. says output = 1V, actually outputting 2V).

From 304 Lab 1: The function generator has an internal resistance of 50 Ohms (per industry standard) to limit inadvertent overloads and protect the equipment. There are two options for the output impedance, High Z and 50ohms, that each affect the output functions differently. The output impedance should be set to “high z” mode during 304 lab exercises. As the function generator is not an ideal source, the output voltage is dependent on the load connected, and the manufacturer assumes we will be working with a 50 Ohm load. For this reason, the voltage displayed on the function                  generator when operating in 50 Ohm mode is doubled to correct for the voltage division created by the combination of the internal and assumed-to-be-50-Ohms output impedance. To combat this, we set the function generator to “high z” mode, which will not adjust the function generator’s output voltage when we are working with high impedance loads, such as the oscilloscope. 

Timing Diagram from Model Sim for ADC_Control.v as of 7/9/20 at 3pm and Timing Diagram from Above for Easy Reference:
Timing Diagram from ADC IC Datasheet is also shown below:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Timing_Digram.JPG)
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC%20timing%20diagram%207.9.20.JPG)
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC%20timing%20diagram%20from%20IC%20datasheet.JPG)