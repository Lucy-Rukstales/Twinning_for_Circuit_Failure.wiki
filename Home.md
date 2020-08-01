## Project Road Map
### Part A. Data Logger
1. Define project requirements and specifications
2. Acquire materials for low-frequency prototype
3. Interface ADC with FPGA for low-frequency prototype
4. Interface Arduino with FPGA for low-frequency prototype
5. Develop a system to send data from ADC to Arduino for low-frequency prototype
6. Look into FPGA memory storage
7. Repeat steps 2-5 for a high-frequency prototype
8. Perform "offline computations"
9. Final performance verification

### Part B. Genetic Algorithm
1. Get caught up to where Jack was
2. Implement LTspice simulation and run MATLAB code 
3. Work with Simulink GA toolbox (Purdue has toolbox description/manual)
4. Look into phi 2 topology
5. LTSpice data imported into MATLAB
6. Take Jack's model and reduce the number of samples, see at which point we start to have convergence issues
7. Look into how to implement this GA on a processor (maybe on a raspberry pi, GA tool can run on Python)
8. Look into how to implement GA in C--shouldn't be exceptionally difficult (maybe?)
9. Jack had state space model and compared capacitance values (worked in simulation)
10. Issues in real implementation: simulation is purely sinusoidal but real life had lots of noise/extra harmonics,
Output capacitance is non-linear, in initial stage it changes a lot, this makes the resonance frequency change a lot
Output has 2nd order filter being sent a square wave an adjusting the current through the transistor to then implement soft switching
