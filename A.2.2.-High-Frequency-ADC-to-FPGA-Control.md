## Purpose & Design Requirements
The high-frequency ADC system is to accomplish the same goals of the low-frequency system at a higher clock speed. This will allow for quick changes from the current sensor to be captured. This ADC should be selected to be at least 1MHz, translating 12-bits using SPI protocols.
## Research
To allow for the low-frequency system to easily be adapted to the high-frequency system, many boards were compared to find the best match. Some of the options explored include [THESE](https://docs.google.com/spreadsheets/d/1TMQojTCO37KI_jD_iJLNMQaBT711Mx73lutQQZgQCMY/edit#gid=510773511).

The ADC selected was the DC1563A-A, a 5MHz, 12-bit, board (datasheed linked [HERE](https://www.analog.com/media/en/dsp-documentation/evaluation-kit-manuals/dc1563af.pdf)). This ADC demo board uses the LTC2315-12 ADC IC (datasheet linked [HERE](LTC2315-12)).
## Design Proposition
### Wiring Schematic
### ADC Clock Cycle Definition
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Fast_Timing_Digram.JPG)
### Control Code
### Testing