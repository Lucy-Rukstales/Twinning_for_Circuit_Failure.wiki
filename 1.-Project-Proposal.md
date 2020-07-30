### Problem Statement
In the proposed “Prognostic Health Management System for Electrified Transport”, a current sensor monitors the health of DC-link capacitors in a three phase inverter. Currently, the data output by the current sensor is viewed on an oscilloscope, stored in a CSV file via the oscilloscope, then processed later offline. Although this analysis technique is effective, it is not cost effective to use an oscilloscope to capture data, and a more specialized data logging system would be preferred.

### Project Description
For this first portion of the summer research process we will use a DE2-115 field programmable gate array (FPGA) board to control an analog to digital converter (ADC) to read in an analog signal and store the converted digital data on the FPGA's off-chip and/or on-chip memory. Since the FPGA has finite memory, only {how much had Viktoriia been collecting?} will be saved. This data will then be sent to a microprocessor to perform offline analysis to determine and predict the health of the components. A high level diagram of this system is shown below. 
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_With_Arduino.JPG)

In the future, this data logging system will be applied to the "Prognostic Health Management System" to remove the need for an oscilloscope to collect data from the current sensors regarding the capacitor's health. The complete system would then process the data stored on the FPGA to monitor the health and operational status of the capacitors and the genetic algorithm (GA) would predict device failure.

### Materials Needed
* Altera DE2-115 Board
* [MAX## 12-Bit ADC Converter](https://datasheets.maximintegrated.com/en/ds/MAX11102-MAX11117.pdf) (or equivalent)
* Function generator to generate the analog signal to be put into the ADC