### Problem Statement
In a “Prognostic Health Management System for Electrified Transport”, a current sensor is needed to allow irregularities to be detected. By reading the current sensor output with an oscilloscope, the data can be manually analyzed. Although this analysis is effective, it is time consuming and could be automated.

### Project Description
An analog signal (

A DE2-115 field programmable gate array (FPGA) board will be used to control an analog to digital converter (ADC) to read in an analog signal and store the converted digital data in FPGA memory for later offline processing. A high level diagram of this system is shown in the figure below.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_Img.JPG)

In the future, this data logging system will be used in a “Prognostic Health Management System for Electrified Transport” to collect data from current sensors regarding DC-link capacitors. This system would then process the stored data to monitor the health and operational status of the capacitors and a genetic algorithm (GA) would predict component failure.

Multiple methods to test this system once implemented have been considered. The first is to record and play an audio signal using the FPGA’s built in Wolfram Audio Chip, however we’re not sure if this would test the ADC IC or just our ability to store and read data. The second is to follow the high level diagram shown in Figure 1 more directly, and read in data from an analog sensor (with or without current sensor) and display is using Signaltap or the on-board LCD.

### Remaining Decisions/Questions
1. Analog Input - What signal source should be used? Since function generators aren't currently accessible, should some sort of analog outputting device/sensor be used?
2. Current Sensor - What exactly goes into the current sensor? Will the current sensor be incorporated in the model for this portion of the project?
3. Offline Computations - What exactly do the "offline computations" accomplish? Will these be dealt with in Verilog using the data collected from the ADC? If they are dealt with in Verilog, what kind of output should be extracted?

### Materials Needed
* Altera DE2-115 Board
* [MAX## 12-Bit ADC Converter](https://datasheets.maximintegrated.com/en/ds/MAX11102-MAX11117.pdf) (or equivalent)
* Current Sensor (Optional)