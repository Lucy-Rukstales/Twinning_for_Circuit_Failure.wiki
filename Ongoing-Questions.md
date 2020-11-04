## (11/4/2020)
Ran a couple more tests using MATLAB algorithm.  Also tried SSE - same results.  
[Results](https://docs.google.com/document/d/1Qtcx2WYxOwsclO8eD2quJbcgOv6aXVhfMKknV-lF6Qs/edit)\
[Presentation Rough Draft/Outline](https://docs.google.com/presentation/d/1qUEbyin1SvFQ9RTzxbSp0MGsnswlI-br/edit#slide=id.p1)

## (10/28/2020)
### ADC
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/SCK_1MHz.BMP)

### Algorithm
Results:
Observed Data from 10/13/20 Boost Converter Testing (Nichion Capacitors:  22uF and two 1uF = 24 uF)\
Solution Given by algorithm:  14.1uF (3 x 4.7uF Nichion)
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/TestDataTest%20Results.png)

### Circuit
Without ESL very small triangular ripple
With ESL much larger ripple but very spike-y
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Boost%20Converter%20Simulations%2010-28.JPG)

## (10/21/20)
### Circuit
1. Measuring voltage ripple--ignore the spikes? I.e. between data sets 5 and 6 [google sheet](https://docs.google.com/document/d/1jQKbENLEIudn8wUubqEpkMAE9NLTErnNBLTvCOVYng0/edit?usp=sharing)
2. Measuring ESR? Nichion datasheets don't include ESR? ESR in simulation? [using scope and function generator](https://www.element14.com/community/community/element14-presents/workbenchwednesdays/blog/2019/06/19/measuring-an-aluminum-electrolytic-capacitors-esr)
3. LTSpice simulation, inductor current and VDS look like CM, output ripple has weird spikes [google folder](https://drive.google.com/drive/folders/1gb1Pdzip383liWRyX0MsSH8_qQp4H_qE?usp=sharing)
3. Experimental versus simulated versus calculated [google sheet](https://docs.google.com/spreadsheets/d/1KCgZWszhKjb4X0dFxXyI5SFbMY_xftsDa98fQqIQUQk/edit#gid=0)


## (10/14/20)
![Boost Converter Output Voltage](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Boost_Converter_Output_Voltage.png)
![Drain to Source Voltage Measured from Inductor to Input Terminal Ground](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Drain_to_Source_Voltage_Inductor_and_Input_Terminal.png)
![Drain to Source Voltage Measured across the Switch](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Drain_to_Source_Voltage_Switch.png)
![Drain to Source Voltage Measured across the Switch Oscilloscope Image](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Drain_to_Source_Voltage_Switch_Oscilloscope_Image.BMP)
## (10/7/20)
### Circuit:
MATLAB script, discrepancies between calculations, simulations, experimental values

[Capacitors](https://docs.google.com/spreadsheets/d/1ywVD45BqRC0CCwI52Y2jhsxn0A6JYIFuOXDslYCA1Q4/edit#gid=0) and the things to plug the capacitors into?
![Ripple(?) with AC Coupling](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/AC_Coupling_Ripple_vs_Time_Full.png)
![Zoomed](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/AC_Coupling_Ripple_vs_Time_Zoomed.png)

## (9/30/20)
### Clamping Circuit
![Clamping Circuit](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Clamping%20Circuit.JPG)
Capacitor and resistor values determined from t = R*C, t should be 10x period of input signal (switching period for boost converter = 6.667e-6 seconds)
### Boost Converter - [testing](https://docs.google.com/spreadsheets/d/12YGfTN5affhG5zEK-LJ8hn2nyTRYgJYLlB808iHI6HY/edit#gid=0)
![Boost Converter Ripple](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/BoostConverterRipple.png)
Voltage Sensor:  Double check - the voltage sensor steps up the current?  So depending on the chosen resistors, the output voltage will actually be higher than the input voltage?
### Capacitors
## (9/23/20)
Update:
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/High_Level_System_Design_3.JPG)
Questions:
1. How exactly does the voltage sensor work? Will its output need to be scaled?
    * There is a high voltage side and a 12-15V side of the voltage sensor. We can create/find a clamping circuit to further scale the voltage (for input into the ADC) (9/23)
2. ESR..?
    * We can approximate ESR for the capacitor by looking at the datasheet.

Circuit:
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Capacitance%20equation.JPG)\
[Boost Converter Test Results](https://docs.google.com/spreadsheets/d/12YGfTN5affhG5zEK-LJ8hn2nyTRYgJYLlB808iHI6HY/edit#gid=0)\
For the 50 Ohm resistor, current went way up when the converter was operating - didn't want to cause issues, so we stopped testing with that resistor.\

## (9/16/20)
Circuit:
1. What do you mean by "make up some wires for the converter"? Do we need 12 gauge copper wires or some equivalent as the max output current in 20A?
    * Yes, 12-16 gauge (9/16)
2.  How do we determine an appropriate load resistor? Maximum device ratings?
    * (max output voltage/max output current) -> 30V/20A = 1.5 Ohms
    * (max output voltage)<sup>2</sup>/(max output power) -> 30V<sup>2</sup>/1500W = 0.6 Ohms
    * some other method? 50 Ohms/1000 Ohms?
3. Does the board not already include a load resistor?  Are we adding a pull-down resistor?
    * Don't know if it includes a load resistor (he didn't see one on the board) - perhaps they are sensing for a load or the capacitors are heating up (in the video) (9/16)
4. Should the UVLO (under voltage lockout) LED be on before we do anything?
    * He wouldn't expect it to be (9/16)
5. We are thinking 12V for the input power supply because it is the default and shouldn't need the UVLO
    * He said 12V is a good starting place, but put the 1kOhm resistor on the output (9/16)
6. The [video](https://youtu.be/kSq8tE51TKs) (starting around 35 seconds) shows the user connecting the output directly to a multimeter--is this not good practice?
    * We could, but be cautious - pay attention to smells/sounds when running the board (9/16)
7. For adjusting the current and voltage the instructions say to leave the output open and adjust the V-ADJ potentiometer, so can we sometimes have the module powered on with the output not connected to anything?

Algorithm:
* [MATLAB](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Tabu_MichaelaSolution_Modified.m)
* [C](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/TabuSearch.cpp)

## (9/9/20)
Circuit: 
1. Dr. Scott mentioned accounting for capacitance and ESR - should we also account for inductor resistance?
2. The [chapter from Hart](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Boost%20Converter%20Analysis%20from%20Hart.pdf) only goes through continuous/stead-state operation, will we also be concerned with discontinuous operation? Do we need more information/readings about boost converters?
3. Initial [boost converter observations](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Handdrawn%20Schematic%20Draft%201.pdf)
4. We found [this paper](https://drive.google.com/drive/u/0/folders/1_ZU-pMQ3EOcW2LNR5ObKzYPAp1GzZxdc) pages 7-9, could this be helpful in developing a mathematical model?

Algorithm:
1. Go over [initial attempt at solution](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/Tabu_Search_Example.cpp) (finds local min not global min), in matlab
2. The paper says that the test functions are first transformed into standard forms defined in the interval [0, 16]--what is this/how is it accomplished/is is something we should be concerned with?
3. When generating neighbors from the current best solution, do we come up with our own function/formula to generate them (ie. do we choose to add/subtract/multiply/some combination thereof to get the best range of neighbors for each new solution?)


## (9/2/2020)
Update:
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/High_Level_System_Design_2.JPG)
Additional questions:
1. The boost converter we will actually be testing, is it like the schematic in the system diagram? Or is that an unrealistic "real life" implementation? For instance, the pre-fab boost converters we were looking at were much more complicated and involved voltage regulators and other components.
## (8/26/2020)
1. Does the high level system design look correct? Are any questions missing? Can we answer any of these?
    * See [THIS DOCUMENT](https://docs.google.com/document/d/1gO0MYSCgDPXcmxmuyOl-gQS-ToeGGZs18YgVkykyEsk/edit) for question updates and answers.
![](https://github.com/Lucy-Rukstales/Twinning_for_Circuit_Failure/blob/master/High_Level_System_Design.JPG)

2. For the tabu search, the Wikipedia article describes the traveling salesman example, in which the criteria to compare solutions is straightforward (the distance between each city and the total distance traveled). What is the fitness function/criteria we will compare the potential capacitance value solutions to to determine which solution is better for our application?
3. Tabu Search:  Are multiple new neighborhoods created as the search narrows, or is the final solution selected from a single new neighborhood?
4. The Wikipedia page mentioned that Tabu Search is similar to Simulated Annealing (other similar algorithms were also listed at the end).  Should we look into these/consider them for our project?

## (8/6/2020)
ADC:
1. Are we good to get the 5MHz one? Note: The FPGA can only read 12-bit samples from the ADC at a rate of 1.56Msps (I made a note explaining this in the Research section of page A.2.2).

FPGA Memory:
1. I made a test file to try to understand how to use FPGA memory (not on GitHub). When I compile it, I believe it is correctly writing data to memory, but when I try to read the data back out, it isn't correct. Am I correctly addressing/enabling memory?
2. In the tutorial you posted to your 287 Canvas page, you "initialized" some of the memory addresses to numbers 1-10 in the .mif file. Why did you do this? If I want to fill the entire memory space I made, will I need to initialize the entire thing?

## (7/30/2020)
1. Next steps?
Look at ADCs with sampling frequencies >= 1MHz, ideally under $50, but proof of concept is still the primary objective.
Try and determine the max data storage and sampling frequency, that will then dictate the topology used for the senior design project.

Sidenote: Scott found a spectrum analyzer for $40, there might be a cheaper way to do the data logging, maybe future prototypes could be cheaper

Next steps: Lucy look at memory/processing speed, look online for a current sensor (we have one but its way too expensive ($800)) just need bandwidth 2x ADC speed, look online for ADC with high sampling frequency, Michaela look into GA and simulation, getting caught up to where Jack left off.

2. So the ADC has a sample rate of 100kHz, which we originally interpreted to mean that it can sample individual bits at 100kHz, and to grab a full 12
 bit sample requires 20 100kHz clock cycles (the 8 bit control code plus the 12 bits of data), so it can only grab the actual sample at (1/20)(100kHz) = 5kHz. We created the ADC module based on this, and our full data logger system reflects this, as when the input signal is 5kHz the Arduino serial plotter shows a completely straight line. After re-reading the datasheet we are now thinking that the 100kHz sample speed does mean that it can grab the full 12 bit sample at 100kHz, and that consequently the clock speed should be set to (20)100kHz (2MHz). The screenshot from the datasheet confirms this, we just wanted to double check that our new interpretation of the datasheet is correct as we are now adapting the ADC module.

![](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Datasheet_Snippet.JPG)

## (7/9/2020)
Arduino-FPGA Communication:
1. Without a delay between the x and y assignments in the child code, on the very first time sampling the data from the FPGA the recieved data is off, but all subsequent tests are fine, why is that?

ADC-FPGA System:
1. We've been testing the ADC, and are slightly confused by the results (see [ADC Testing](https://docs.google.com/spreadsheets/d/1kDp_yL9jpq3xRsFZvFfP8utniKVtEvwdp6AVEaiKPGw/edit#gid=0) for results).

ADC could be saturating around 3.3V, why is it clamping right there?
Could it be that the binary is output in two's complement?
ADC can only convert positive voltages between 0 and 5V
Using a multi meter do a sanity check to make sure the inputs and reference voltages are what we'd expect
Possible that we're not reading the last bit and shifting it all over
Could run the same experiment on the Arduino and double check

Make a packet buffer that's the size of the 20 counter to see if sample 0 is actually sample 0 or if it's sample 1

Top Module:
1. Ideally configurable for the ADC and the Arduino code, just change one or two parameters to vary how much and how often data is being written.

Future:
1. Could also assign sampled data to FPGA on-board memory, Jamieson has a tutorial as part of his course on how to use it.

## (7/7/2020)
Arduino-FPGA Communication:
1. Why is there a trailing 1 on the binary output in the Arduino code?
2. In the line "int x = (int)myArray[0]<<8|(int)myArray[1];", the second 8-bits aren't attaching.
3. In the Arduino code we found online, it seems as though it can only read in a max of 8-bits. Since we need to read in 12-bits, should we continue working with the Arduino code we found online, or should we write a new one from scratch?
4. It seems like the Arduino built-in SPI protocol reads in a byte at a time through the SPDR (SPI Data Register)--what would be the best approach to send data to send data in the 12-bit packets from the ADC? Our first/current  through was to zero-pad the first 4 bits since they would be ignored/irrelevant anyway, and send the actual data in the least significant 12 bits.
5. How to better/more cleanly define the SCL/SCL counter and tracker in the master Verilog code, how to use shift registers or something else to define shifting the transmit data onto the MOSI line instead of hardcoding it.
6. Currently it works when the SCL clock line only toggles when the Arduino should be reading the data--is there a way to have the SCL clock always toggling and the Arduino just ignores it? Or is it still best to have the master changing the clock from active to idle?

Slave code reading 2 bytes to get 12 bits: read each byte into separate registers, parse them together later
Also want to make sure that ISR can't be interrupted by another ISR
For Verilog code define SS in the big case statement along with MOSI so you don't have to have separate blocks and change multiple things, could also possibly define SCL in the case statement too

## (6/30/2020)
1. In Verilog - do pins need to be defined continuously, or do they keep their old definitions?
    * Keep their definitions.
## (6/26/2020)
1. The plan is to simply plug the ADC demo board directly into the FPGA's GPIO pins. Voltage-wise, this should be fine. Though, there are four pins on the ADC (P2, P4, P7, and NC) that don't require any interaction. Is it ok to leave them aimlessly plugged in? We don't really see the harm..
    * This should be fine. (6/26)
2. How much data should we collect from the ADC? [ADC_Control.v](https://github.com/Lucy-Rukstales/Data_Logging_Su20/blob/master/ADC_Control.v) is currently set to run indefinitely. 
    * Instead of naming a sampling size, make a module that samples 12 bits. The main module will use this module to easily alter how much data is collected. (6/26)
## (6/23/2020)
1. The chip on the board we selected has pre-written Arduino/raspberry pi modules--why would we use an FPGA as a middle man if the sampling/ADC control could be done by the microcontroller? The chip on the board's [datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf).
    * We would use both an FPGA and a PI to divide tasks. The FPGA operates the ADC while the PI performs computations and controls the circuit. Theoretically, the PI could do both, but it might run slow. That said, the PI might not be able to work with high-speed ADCs.
2. Looking at the development board--is it basically plug and play? What’s the benefit in making the system if the point was to write the module that would only have to be slightly adapted for a later system? Would the final system ideally have just a chip on a PCB? Or would it include a development board?
    * We use a demo board because all the chip wiring and setup is done. All we need to do is plug it in to the FPGA. Chip timing will still need to be dealt with - it's not as easy as just plug and play.
3. Do we know exactly what "offline computations" Viktoriia was doing? Do we know what she was doing with the results?
    * We do know what Viktoriia was doing, but her computations are too complex to perform on the PI. So, we'll be using Jack's performance checking technique (genetic algorithms) since it's doable on a PI.
    * Ultimately, the PI will output the capacitor values.