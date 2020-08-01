## Purpose & Design Requirements
Once the ADC and Arduino Verilog modules were working independently, a top module was created to facilitate the control and data transfer. This module would allow a user to specify the number of samples to collect. With this number specified, the module would collect data from the ADC, using the ADC module, then send it to the Arduino, using the Arduino module.

## Design Proposition
### FPGA Control Code
Top Module: 
* [Data_Collector.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Data_Collector.v) - Collects several 12-bit samples from the ADC (one sample at a time) then sends them to the Arduino (one sample at a time)

Sub Modules:
* [ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Read_12bit.v) - Collects one 12-bit sample from the ADC and stores it in the FPGA
* [Arduino_Write_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Write_12bit.v) - Transmits one 12-bit sample from the FPGA to the Arduino
### Arduino Control Code
[Arduino_Read.ino](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Read.ino) - Reads and stores several 12-bit samples from the FPGA (one sample at a time)
### Testing
(7/30) Testing was continued with 100 samples. By printing results to the Arduino's Serial Plotter, it was observed that something was wrong. With the ADC sampling at a rate of 100kHz, one full cycle should be measured by sending a 1kHz signal from the Function Generator. Instead of getting one cycle, the Serial Plotter revealed a signal with 20 cycles:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/1kHz.JPG)

By dividing the signal from the Function Generator by 20, so 50Hz, one cycle was printed to the Serial Plotter:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/50Hz.JPG)

From this testing, we realized that the ADC should be sampling 20x as fast as it is, at a rate of 2MHz. This was confirmed by the note on page 2 of the ADC IC datasheed (linked [HERE](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf)). By increasing the ADC clock speed to roughly 2MHz (not exactly 2MHz due to clock division limtations) and setting the Function Generator to 1kHz, one cycle was printed to the Serial Plotter:

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/1kHz_correct.JPG)

(7/29) Testing is for 100 samples read and processed using the Data_Collector.v top module. Results were then printed on the Serial Monitor/Plotter using the Arduino_Read.ino code. In order to change the number of samples, storage sizes in Data_Control.v and Arduino_Read.ino need to be altered. This data has been stored in [System Testing](https://docs.google.com/spreadsheets/d/1ZOBRYjKqRgQsAfRXxGJh12poaCTNiG7sP7E-bKDHwbI/edit?usp=sharing); this document details how on average, the system has a 2.03% error rate for DC signals and 1.98% error rate for sine waves.