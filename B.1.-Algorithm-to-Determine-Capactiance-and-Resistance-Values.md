## Tabu Search Algorithim




## Previous Work Completed : Jack Knoll's implementation using a Genetic Algorithm
"In research done outside the scope of the senior design project, a method was explored to identify the capacitances in the Φ2. This method for capacitor age identification requires only that the output of the inverter be measured. Known values of switching frequency, input voltage, load resistance, and inductances are then applied to the state space model along with capacitances generated using a MATLAB®-based package for solving optimization problems called the Genetic Optimization System Engineering Toolbox (GOSET). The basic operation of a genetic algorithm is as follows. Individuals – in this case sets of capacitances – are applied to a model of a system to generate a theoretical output. Those individuals are assigned a fitness value related to how closely the generated theoretical output matches its measured counterpart. The higher the fitness value an individual has, the more likely it is to contribute its component genes (individual capacitances) to individuals in the next generation. The goal is to reach some final generation where all individuals are identical. Capacitance guesses were limited to between their initial values and 90% of that value for this application to limit the number of initial individuals and generations required to identify the capacitances. Using this method, the code in appendix E and F, and data collected before the resistor was replaced, we were able to properly identify an intentional 10% change in Cs."
### GOSET (Genetic Optimization System Engineering Tool) Manual
1. This is the toolbox Jack utilized when creating his genetic algorithm to monitor the health of the capacitor.
2. To use: Download from [Purdue website](https://engineering.purdue.edu/ECE/Research/Areas/PES/genetic-optimization-toolbox-2.6) and add GOSET path to MATLAB path.
### Notes from talk with Jack
Overview of how it works: the script takes the voltage across the load resistor in a phi-2 (whether that voltage is experimental or simulated doesn't matter) and should generate the capacitor values used in the circuit to generate that output. The voltage that is loaded into the script will be a file with a full period's worth of data (the voltage output should be roughly a sine wave). The way he left it you have to pull the full period in such a way that it's the same length as the Vout that was generated in the state space model (this is calculated by Iout.*R, the length is 2002 integers long, and it starts and zero and goes negative first). 

## Overview of Single-Objective Genetic Algorithms from GOSET Manual
GAs are optimization methods inspired by "survival of the fittest," in that the optimal solution is evolved from a population of candidate solutions. Candidate solutions are referred to as individuals and the parameters (defining properties) of these individuals are encoded to "chromosomes" which consist of a string of genes, represented by a symbol from an alphabet, binary number, integer, etc. Each individual is assigned a "fitness" which is a metric that tells how good each individual is as the solution to a given problem. A fitness function is then applied, and the individuals with better fitness are more likely to "survive and reproduce." For example, an initial population is randomly generated and fitness values are evaluated. Then a pair of "parent chromosomes" is selected from that population, with the probability of selection increasing with fitness. Genetic operators including "crossover" and "mutation" are applied and children are generated. This process of selection, crossover, and fitness evaluation is repeated until a stopping criterion is satisfied. Each iteration is called a generation.

## Questions
1. Genetic Algorithm Main Code: line 27 -- [P,GAS,bestx] = gaoptimize(@tFid_fit_Experimental,GAP,data), what is @tFid_fit_Experimental Answer: a separate file he wrote, called GA Secondary in the appendix of the WPT paper. 

2. Genetic Algorithm Secondary: first lines, definitions from "para," is this from the GAP.gd definition in the main code? Will it work when the main code can run fully?

3. How to import data from LTspice to MATLAB and plot it (assuming just plotting Vout across load resistor vs. time): save output data to text file after simulation by file->export data as text. In Matlab: ltspicerawdata = importdata(filepath), ltspicecelldata = struct2cell(ltspicerawdata), ltspicedata = ltspicecelldata{1,1}, plot(ltspicedata(;,1),ltspicedata(:,2))

4. Which capacitors are which? And in the model it looks like there's only 3 but in the state space/GA there's 4?

5. With the voltage waveform needing to be a full period starting a zero and going negative first, was he just manually selecting the start and stop values from the oscilloscope data/ltspice data, or was it automated somehow? If he was doing it manually we could automate it.

6. Jack had state space model and compared capacitance values (worked in simulation)

7. Issues in real implementation: simulation is purely sinusoidal but real life had lots of noise/extra harmonics,
Output capacitance is non-linear, in initial stage it changes a lot, this makes the resonance frequency change a lot
Output has 2nd order filter being sent a square wave an adjusting the current through the transistor to then implement soft switching