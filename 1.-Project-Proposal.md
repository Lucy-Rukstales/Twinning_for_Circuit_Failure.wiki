### Problem Statement
In the proposed “Prognostic Health Management System for Electrified Transport”, a current sensor monitors the health of DC-link capacitors in a three phase inverter. Currently, the data output by the current sensor is viewed on an oscilloscope, stored in a CSV file via the oscilloscope, then processed later offline. Although this analysis technique is effective, it is not cost effective to use an oscilloscope to capture data, and a more specialized data logging system would be preferred.

### Project Description
For this first porition of the summer research process we will use a DE2-115 field programmable gate array (FPGA) board to control an analog to digital converter (ADC) to read in an analog signal and store the converted digital data on the FPGA's off-chip and/or on-chip memory. Since the FPGA has finite memory, only {how much had Viktoriia been collecting?} will be saved. A high level diagram of this system is shown below. 
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_Img.JPG)

In the future, this data logging system will be applied to the "Prognostic Health Management System" to remove the need for an oscilloscope to collect data from the current sensors regarding the capacitor's health. The complete system would then process the data stored on the FPGA to monitor the health and operational status of the capacitors and the genetic algorithm (GA) would predict device failure.

For the purposes of designing and testing this prototype at home, without lab access, an analog signal different than the output of the current sensor is needed to mimic the final design setup. We have considered several methods to simulate this input analog signal and analyze the stored data to test the designed prototype. The first is to record and play back an audio signal using the FPGA’s built in Wolfram Audio Chip, however we’re not sure if this would test the ADC or just our ability to store and read data on the FPGA. This approach would also involve writing another module that would only be used for this test. The second is to simulate an analog signal using SignalTap, however neither of us has any experience successfully using SignalTap and it has a notoriously steep learning curve. The third approach is to output the stored data on the LCD or VGA monitor.

### Remaining Decisions/Questions
1. Analog Input - What signal source should be used? Since function generators aren't currently accessible, should some sort of analog outputting device/sensor be used? What parameters should be used so that it's realistic?
2. Current Sensor - What exactly goes into the current sensor? Will the current sensor be incorporated in the model for this portion of the project?
3. Offline Computations - What exactly do the "offline computations" accomplish? Will these be dealt with in Verilog using the data collected from the ADC? If they are dealt with in Verilog, what kind of output should be extracted?
4. How much data should we be storing/when would we write over the data/shift it out?
5. Is the data logging system running continuously in a loop?
6. For testing the data logging system, is it possible to read out the stored data using the Arduino to then plot it (like we did for the 387 project?). Can you just connect the Arduino to the FPGA GPIO pins?
7. Clarifying the GA--each of the reports talk about it in a slightly different way (is it a neural network in MATLAB?)
8. High level block diagram of final proposed system might also be helpful

### Materials Needed
* Altera DE2-115 Board
* [MAX## 12-Bit ADC Converter](https://datasheets.maximintegrated.com/en/ds/MAX11102-MAX11117.pdf) (or equivalent)
* Current Sensor or some other device to generate the analog signal to be put into the ADC