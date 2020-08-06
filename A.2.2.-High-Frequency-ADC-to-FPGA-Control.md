## Purpose & Design Requirements
The high-frequency ADC system is to accomplish the same goals of the low-frequency system at a higher clock speed. This will allow for quick changes from the current sensor to be captured. This ADC should be selected to be at least 1MHz, translating 12-bits using SPI protocols.
## Research
To allow for the low-frequency system to easily be adapted to the high-frequency system, many boards were compared to find the best match. Some of the options explored include [THESE](https://docs.google.com/spreadsheets/d/1TMQojTCO37KI_jD_iJLNMQaBT711Mx73lutQQZgQCMY/edit#gid=510773511).

The ADC selected was the DC1563A-A, a 5Msps, 12-bit, board (datasheed linked [HERE](https://www.analog.com/media/en/dsp-documentation/evaluation-kit-manuals/dc1563af.pdf)). This ADC demo board uses the LTC2315-12 ADC IC (datasheet linked [HERE](https://www.analog.com/media/en/technical-documentation/data-sheets/231512fa.pdf)).

\* Note: The FPGA clock is 50MHz. This means that any ADC selected will only work with our code at a max clock rate of 25MHz, or roughly 1.56Msps, which is less than the ADC's capability of 5Msps.

\* Note: The FPGA has two SDRAM ports, each with 512Mbits. This is a total of 1.025Gbits of data, or roughly 85.33 million 12-bit samples. It would take roughly 56.61 seconds to fill memory when sampling at the max rate of 1.56Msps.
## Design Proposition
### Wiring Schematic
### ADC Clock Cycle Definition
All processing will occur on a 25MHz clock. The diagram below shows the data transfer control stream. This control stream was modeled after the one noted on pages 9 and 10 of the LTC2315-12 ADC IC datasheet (linked [HERE](https://www.analog.com/media/en/technical-documentation/data-sheets/231512fa.pdf)). In this diagram, SCK is the clock (25MHz), CS is for chip select, and SDO is for MISO (MSB First). Since this control stream involves 16 clock ticks at 25MHz, each 12-bit sample is collected at a rate of roughly 1.56Msps, which is less than the ideal 5Msps.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Fast_Timing_Digram.JPG)
### Control Code
Using the ADC Clock Cycle Definition and the control code from the low-frequency ADC (code linked [HERE](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Slow_ADC_Read_12bit.v)), [Fast_ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Fast_ADC_Read_12bit.v) was created.

The main differences between the fast and slow codes include:
* Fast code runs the ADC off a faster clock at 25MHz instead of 2MHz.
* Fast code eliminates "counter," the variable that measures out the scaled clock. Instead, the fast code only uses the 25MHz clock itself, "SCK."
* Fast code has no control element (no MOSI). As soon as "CS" is pulled low, the data transfer begins. Note that data transfer now has a buffer of 0's.
### Testing