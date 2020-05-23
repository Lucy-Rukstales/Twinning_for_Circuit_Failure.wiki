### Problem Statement
In a “Prognostic Health Management System for Electrified Transport”, a current sensor is needed to allow irregularities to be detected. By reading the current sensor output with an oscilloscope, the data can be manually analyzed. Although this analysis technique is effective, it is time consuming and could be automated.

### Project Description
To remove the need for an oscilloscope and manyal analysis, the system featured below will be designed, constructed, and tested.
![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/Overview_Img.JPG)

In this system, an analog signal will be generated to mimic the capacitor outputs of a test device. Multiple methods to simulate this analog signal have been considered. The first is to record and play an audio signal using the FPGA’s built in Wolfram Audio Chip, however we’re not sure if this would test the ADC IC or just our ability to store and read data. The second is to simulate an analog signal using SignalTap.

This analog signal will then be routed through a current sensor to an analog to digital converter (ADC). For the purposes of designing this prototype, the current sensor is an optional feature and is only desired to mimic the final design setup. 

A field programmable gate array (FPGA) will be used to both control and read the output of this ADC. This output will be collected and stored to the FPGA's memory. Since the FPGA has finite memory, only {how much had Viktoriia been collecting?} will be saved.

This data can then be processed to assess the health and operational status of the capacitors, allowing the genetic algorithm (GA) to predict component failure.

### Remaining Decisions/Questions
1. Analog Input - What signal source should be used? Since function generators aren't currently accessible, should some sort of analog outputting device/sensor be used? What parameters should be used so that it's realistic?
2. Current Sensor - What exactly goes into the current sensor? Will the current sensor be incorporated in the model for this portion of the project?
3. Offline Computations - What exactly do the "offline computations" accomplish? Will these be dealt with in Verilog using the data collected from the ADC? If they are dealt with in Verilog, what kind of output should be extracted?

### Materials Needed
* Altera DE2-115 Board
* [MAX## 12-Bit ADC Converter](https://datasheets.maximintegrated.com/en/ds/MAX11102-MAX11117.pdf) (or equivalent)
* Current Sensor (Optional)