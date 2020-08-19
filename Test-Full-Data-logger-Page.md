## Purpose & Design Overview
In previous iterations of the "Virtual Twin for Prognostic Health Management System for DC-Link Capacitors," system data was captured by an oscilloscope, stored in a .CSV file, and then transferred into MATLAB for the data to be analyzed. To eliminate the need for an oscilloscope (which is costly and bulky), a data logging system was created. This system involves a sensor, ADC, FPGA, and Arduino. The FPGA controls the ADC which captures the analog signal from the sensor and an SPI communication protocol controls the transfer of the data from the FPGA to the Arduino. A top module facilitates the ADC control and SPI data transfer based on a user-defined number of samples to collect. An Arduino program was also written to accept the data sent by the SPI protocol. A high level diagram of this system is shown below. 
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_With_Arduino.JPG)
The next phase of this project involves replacing the current low-frequency ADC with a high frequency ADC. This complete data logging system will succinctly replace the oscilloscope and the captured data will be analyzed to determine the capacitor's health and predict device failure. These computations will be performed through algorithms yet to be determined. Previous work has used a genetic algorithm and neural network, however we are considering a differential evolutionary setup. 

## Data Logger
### FPGA Control Code
Top Module: 
* [Data_Collector.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Data_Collector.v) - Collects several 12-bit samples from the ADC (one sample at a time) then sends them to the Arduino (one sample at a time)

Sub Modules:
* [ADC_Read_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Read_12bit.v) - Collects one 12-bit sample from the ADC and stores it in the FPGA
* [Arduino_Write_12bit.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Write_12bit.v) - Transmits one 12-bit sample from the FPGA to the Arduino
### Arduino Control Code
[Arduino_Read.ino](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Arduino_Read.ino) - Reads and stores several 12-bit samples from the 