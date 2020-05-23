### Problem Statement
After the current sensor output is read by the oscilloscope, manual computing is needed. Eliminating the need for manual computing will simplify the data collection process.

### Project Description
A DE2-115 field programmable gate array (FPGA) board will be used to control an analog to digital converter (ADC) integrated chip (IC) to read in an analog signal and store the converted digital data on off-chip and/or on-chip FPGA memory for later offline processing. A high level diagram of this system is shown in the figure below.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_Img.JPG)

In the future, this data logging system will be used in a “Prognostic Health Management System for Electrified Transport” to collect data from current sensors regarding DC-link capacitors. This system would then later process the stored data to monitor the health and operational status of the capacitors and a genetic algorithm (GA) would predict device failure.

We have discussed several methods to test this system once implemented. The first is to record and play an audio signal using the FPGA’s built in Wolfram Audio Chip, however we’re not sure if this would test the ADC IC or just our ability to store and read data. The second is to follow the high level diagram shown in Figure 1 more directly, and read in data from an analog sensor and display is using Signaltap (ew hopefully not) or the on-board LCD.

### Materials Needed
* Altera DE2-115 Board
* [MAX## 12-Bit ADC Converter](https://datasheets.maximintegrated.com/en/ds/MAX11102-MAX11117.pdf) (or equivalent)
* Current Sensor (Optional)