# High Frequency ADC
## Purpose & Design Requirements
The high-frequency ADC system is to accomplish the same goals of the low-frequency system at a higher clock speed. This will allow for quick changes from the current sensor to be captured. This ADC should be selected to be at least 1MHz, translating 12-bits using SPI protocols.
## Research
To allow for the low-frequency system to easily be adapted to the high-frequency system, many boards were compared to find the best match. Some of the options explored include [THESE](https://docs.google.com/spreadsheets/d/1TMQojTCO37KI_jD_iJLNMQaBT711Mx73lutQQZgQCMY/edit#gid=510773511).

The ADC selected was the DC1563A-A, a 5Msps, 12-bit, board (datasheed linked [HERE](https://www.analog.com/media/en/dsp-documentation/evaluation-kit-manuals/dc1563af.pdf)). This ADC demo board uses the LTC2315-12 ADC IC (datasheet linked [HERE](https://www.analog.com/media/en/technical-documentation/data-sheets/231512fa.pdf)).

\* Note: The FPGA clock is 50MHz. This means that any ADC selected will be under-performing, running at only ~3.12Msps.

\* Note: The FPGA has two SDRAM ports, each with 512Mbits. This is a total of 1.025Gbits of data, or roughly 85.33 million 12-bit samples. It would take roughly 27.31 seconds to fill memory when sampling at the max rate of 3.12Msps.
## Design Proposition
### Wiring Schematic
TBD
### ADC Clock Cycle Definition
All processing will occur on a 25MHz clock. The diagram below shows the data transfer control stream. This control stream was modeled after the one noted on pages 9 and 10 of the LTC2315-12 ADC IC datasheet (linked [HERE](https://www.analog.com/media/en/technical-documentation/data-sheets/231512fa.pdf)). In this diagram, SCK is the clock (50MHz), CS is for chip select, and SDO is for MISO (MSB First). Since this control stream involves 16 clock ticks at 50MHz, each 12-bit sample is collected at a rate of roughly 3.12Msps, which is less than the ideal 5Msps.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Fast_Timing_Digram.JPG)
### Control Code
Using the ADC Clock Cycle Definition and code from the low-frequency ADC ([Slow_ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Slow_ADC_Read_12bit.v)), [Fast_ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Fast_ADC_Read_12bit.v) was created.

The main differences between the fast and slow codes include:
* Fast code runs the ADC off a 50MHz clock instead of 2MHz.
* Fast code eliminates "counter," the variable that measures out the scaled clock. Instead, the fast code only uses the 50MHz clock itself, "clk."
* Fast code has no control element (no MOSI). As soon as "CS" is pulled low, the data transfer begins. Note that data transfer now has a buffer of 0's.

# Low Frequency ADC
## Purpose & Design Requirements
In the capacitance health-monitoring system, there is value in being able to measure the current from the capacitors. This current would typically be measured using an oscilloscope, but could be made more efficient by having it "built in". To model an oscilloscope, an ADC will translate the data from the current sensor, then sending it to an FPGA. In the initial phases of this project, this ADC should be selected to be at least 100kHz, translating 12-bits using SPI Protocols.
## Research
Several ADC options were explored. These options included ADC's with sampling rates from kHz to GHz range, in both board and IC format. Some of the options explored include [THESE](https://docs.google.com/spreadsheets/d/1TMQojTCO37KI_jD_iJLNMQaBT711Mx73lutQQZgQCMY/edit?usp=sharing).

The ADC selected was the MIKROE-340, a 100kHz, 12-bit, board (datasheet linked [HERE](https://download.mikroe.com/documents/add-on-boards/other/mixed-signal/easyadc/easyadc-manual-v100.pdf)). This ADC demo board uses the MCP3204 ADC IC (datasheet linked [HERE](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf))
## Design Proposition
### Wiring Schematic
On the DE1-115 FPGA, the arrangement of the GPIO pins allows for the MIKROE-340 ADC board to easily be plugged in. This board can be connected to 5V to allow for a 100kHz sampling speed. Note: Default FPGA GPIO pin voltage is 3.3V when set high.

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Control_100.JPG)
### ADC Clock Cycle Definition
When working with this ADC, all processing will occur on the falling edge of the 100kHz clock. The diagram below shows the data transfer control stream. This control stream was modeled after the one noted on page 20 of the MCP3204 ADC IC datasheet (linked [HERE](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf)). Using the ADC's PIC notation, P3 is the clock (100kHz), P4 is for MISO (MSB First), and P5 is for MOSI. The four phases in this diagram run in a loop, with the phases as follows: 1. Initialization; 2. Start Bit; 3. Control; 4. Data Transfer. Once enough data has been collected from the ADC, the loop will end by bringing CS high.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Timing_Digram.JPG)
### Control Code
Using the ADC Clock Cycle Definition, [Slow_ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Slow_ADC_Read_12bit.v) was created.
### Testing
Testing has been performed to read 12-bits at a time from the function generator through the FPGA LEDs. The binary number displayed on the LEDs can be converted to a digital output using the following equation:

Digital Output = Vin*4096/Vref

This process has proven to be successful, allowing for a single sample to be read and displayed each time the reset switch is toggles. 