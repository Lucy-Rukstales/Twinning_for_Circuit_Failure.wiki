## Purpose & Design Requirements
In previous iterations of the virtual twin project, system data was captured by an oscilloscope and then transferred into MATLAB for the data to be analyzed. To eliminate the need for an oscilloscope (which is costly and bulky), a data logging system was created. This system involves a sensor, ADC, FPGA, and Arduino (see diagram below). We created a top module to facilitate the ADC control and SPI data transfer. This module also allows a user to specify the number of samples to collect. With this number specified, the module collects data from the ADC, using the ADC module, then sends it to the Arduino, using the SPI communication module.

## Design Proposition
### FPGA Control Code
Top Module: 
* [Data_Collector.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Data_Collector.v) - Collects several 12-bit samples from the ADC (one sample at a time) then sends them to the Arduino (one sample at a time)

Sub Modules:
* [ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Read_12bit.v) - Collects one 12-bit sample from the ADC and stores it in the FPGA
* [Arduino_Write_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Write_12bit.v) - Transmits one 12-bit sample from the FPGA to the Arduino
### Arduino Control Code
[Arduino_Read.ino](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Read.ino) - Reads and stores several 12-bit samples from the 