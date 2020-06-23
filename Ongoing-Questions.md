## (6/23/2020)
### ADC Control and Thought Process
1. The chip on the board we selected has pre-written Arduino/raspberry pi modules--why would we use an FPGA as a middle man if the sampling/ADC control could be done by the microcontroller? The chip on the board's [datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/21298e.pdf).
2. Looking at the development board--is it basically plug and play? What’s the benefit in making the system if the point was to write the module that would only have to be slightly adapted for a later system? Would the final system ideally have just a chip on a PCB? Or would it include a development board?
3. Do we know exactly what "offline computations" Viktoriia was doing? Do we know what she was doing with the results