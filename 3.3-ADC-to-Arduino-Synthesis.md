## Purpose & Design Requirements
We created a top module to facilitate the ADC control and SPI data transfer. This module also allows a user to specify the number of samples to collect. With this number specified, the module collects data from the ADC, using the ADC module, then sends it to the Arduino, using the SPI communication module.

## Design Proposition
### FPGA Control Code
Top Module: 
* [Data_Collector.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Data_Collector.v) - Collects several 12-bit samples from the ADC (one sample at a time) then sends them to the Arduino (one sample at a time)

Sub Modules:
* [ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Read_12bit.v) - Collects one 12-bit sample from the ADC and stores it in the FPGA
* [Arduino_Write_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Write_12bit.v) - Transmits one 12-bit sample from the FPGA to the Arduino
### Arduino Control Code
[Arduino_Read.ino](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Read.ino) - Reads and stores several 12-bit samples from the FPGA (one sample at a time)

## Implementation
(7/29) Testing is for 100 samples read and processed using the Data_Collector.v top module. Results were then printed on the Serial Monitor/Plotter using the Arduino_Read.ino code. In order to change the number of samples, storage sizes in Data_Control.v and Arduino_Read.ino need to be altered. This data has been stored in [System Testing](https://docs.google.com/spreadsheets/d/1ZOBRYjKqRgQsAfRXxGJh12poaCTNiG7sP7E-bKDHwbI/edit?usp=sharing); this document details how on average, the system has a 2.03% error rate for DC signals and 1.98% error rate for sine waves.