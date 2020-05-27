## Purpose
Once the data from the current sensors has been logged to the FPGA, the data needs to be processed to determine the health of the DC-link capacitors using a genetic algorithm, neural network, differential evolution model, or some other algorithm. This data/signal processing is likely not feasible/realistically implemented on the FPGA in Verilog hardware description language, so the data must be transferred to a microprocessor. This requires a communication protocol, and our planned approach is to use an SPI-like protocol to read/write bytes from the FPGA to the Arduino.

## Research
### Notes from Alejandro Cabrerizo
We consulted Alejandro Cabrerizo, who has previously worked to establish communication between an FPGA and an Arduino using UART (Universal Asynchronous Receiver/Transmitter) communication, however he recommended using SPI (Serial Peripheral Interface) instead as UART could have a 3-5% error because it doesn't involve a clock signal. With regard to SPI communication, Alejandro noted that:
1. Three wires will be needed (clock and two data lines, one for communication in each direction)
2. Transmitting at a frequency at or below 100KHz should yield a close to 0% error in the transmission and likely wouldn't require error checking
3. The data line is usually read on each clock transition to low, so it should be pretty straightforward to do it in Verilog with "negedge" for reading.
4. Tristate buffers will be needed to allow the clock like to stay in high impedance mode if the same clock line is shared for both data directions, however line sharing isn't needed if four wires are used (two data and clock pairs).
5. The FPGA side of the communication protocol would best be split into two modules: a sending module to take a byte (8 registers) and will output this data when told by another signal, and a receiving module to read in the next 8 bits, store the data in a 8 bit buffer, and signals to the main sending module when the buffer is filled and ready to be used
6. The Arduino side of the communication is fairly easy with lots of online documentation and external libraries.

Alejandro also provided us with his Github repositories for his previous work establishing UART communication:
1. Sending module for UART: https://github.com/alecamaracm/ECE289-AVRinFPGA/blob/master/outputShifter.v
2. Application of transmitting module to send 6 bytes in a row: https://github.com/alecamaracm/ECE289-AVRinFPGA/blob/master/packetSende.v
3. Receiving module: https://github.com/alecamaracm/ECE289-AVRinFPGA/blob/master/UART.v
4. Other example of FPGA communication:  https://github.com/alecamaracm/ECE289-AVRinFPGA (UART)
5. Basic communication with Arduino included in this project:  https://github.com/alecamaracm/Verilog-Game-Engine-PowerPoint-designer-ECE287- (I think we did some kind of very basic communication with an Arduino) (It is just used to send some small packets to the FPGA)

### Data Transfer Techniques in Digital Communications
* Parallel Communication: multiple bits of data are transmitted at the same time over a single communication bus
* Serial Communication: data bits are transmitted one at a time over a communication bus
  * I2C Protocol:
    * Synchronous (operates on a clock)
    * Multiple master devices can be used to control slave devices
  * SPI Protocol
    * Synchronous (operates on a clock)
    * Only one master device is used to control slave devices
    * Requires n+3 signals (n is # of slave devices)
  * UART Hardware:
