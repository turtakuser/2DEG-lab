# Transport Properties of Two-Dimensional Electron Gas

This repository contains both the data collected and the code used for the 2DEG experiment for lab C. This experiment deals with the Quantum Hall Effect (QHE) and Shubnikov de Haas oscillations (SdH) in a 2D electron gas (2DEG) formed in the interface between 2 materials. Various quantities we're left constant while others were changed, the code takes the data provided and plots all the necessary graphs, and calculates various sizes (such as the electron density, the effective mass and so on) using fits and minima finding etc. (while remembering to keep track of any errors).

*Disclaimer* : The code provided has been AI assisted and heavily human reviewed.

## Part 0

Extract the data from the data folder.

## Part 1

For every file, the swept quantity is found from the data (the column that changes) and used as the x-axis. Each title states what was swept and what was held fixed; the fixed temperature is the bath temperature (thermometer reading at B=0). The y-axis is both Rxx and Rxy. Figure 4 of the paper.

## Part 2

### 2a

For every file where the magnetic field B is swept (the "magnetic" and "magnetic (with fixed gate)" folders and the file that begins with "RH" in the cold folder), Rxy is plotted against the magnetic field. Then, the plateaus are found for each graph (This is the QHE).

### 2b

In those same files, only where the gate voltage is 0 (without the "magnetic (with fixed gate)" folder), Rxy is again plotted against the magnetic field. But, the range is that of low magnetic fields (below a size of 1 Tesla). The graphs are fitted linearly, and using the slope, the electron density is calculated.

## Part 3

For every file used in part 2a, but only the ones with full range of the magnetic field (2 directions), the symmetrized Rxx is plotted against 1/B. Then, all the minimums are found for each graph. It then find the period of the minimums (not including spin splitting) using a linear fit. Then, the period is used to calculate the electron density once more. Figure 5 and Table I of the paper.

## Part 4

### 4a

Since the plateaus of the QHE are supposed to be at known heights, we find the multiplicative factor that makes the levels be at the correct heights, using a simple calculation. All the corresponding measurements are rescaled based on that factor. This is done for all files from part 2a (Figure 6 of the paper). Then, the code summarizes all the data extracted from this subpart (Table II of the paper).

### 4b

The theoretical magnetic fields where a minimum is expected in Rxx is compared to the actual magnetic field where this occurs in the files used in part 2b.

### 4c

Part 2b is repeated, now rescaled in accordance with part 4a.

### 4d

Plateaus in Rxy and minima in Rxx occur only at even filling factors. Odd filling factors imply spin splitting. So, for every file from part 2a, Rxx (Figure 7 of the paper) and its derivative are plotted against the filling factor. If we see a dip at an odd filling value, spin splitting has occurred. The code then tabulates the results.

## Part 5

### 5a

For every file where the gate voltage is swept (the "gate (with fixed magnetic)" folder), Rxx is plotted against the gate voltage.

### 5b

For the same files as in part 5a, using Rxy in the low magnetic field range (|B| < 0.5 T), the electron density is calculated (once unscaled and once rescaled) and then plotted against the gate voltage.

### 5c

Using the same files as part 5b, the data has been rearranged such that the magnetic field is now swept along constant values of the gate voltage. Then, using the derivative of Rxy with respect to the magnetic field (in the same range as part 5b), the electron density was calculated again as a function of the gate voltage (once unscaled and once rescaled).

### 5d

Using the results from part 5c, the electron density (carrier density) is plotted as a function of the gate voltage and then fitted linearly (once unscaled and once rescaled). Using the resulting slopes, the gate capacitance is calculated.

## Part 6

### 6a

Using the same files as part 5b (in magnetic fields of plus or minus 1.2 or 1.5 Tesla) (once unscaled and once rescaled), the symmetrized Rxx is plotted against the gate voltage. Then, the minimums are found and given a corresponding filling factor. Using the filling factor, the electron density is calculated and through a linear fit, the minimum frequency is extracted and is used to calculate the gate capacitance. Figure 8 of the paper.

### 6b

All the different calculations of the gate capacitance are compared.

## Part 7

### 7a

For the files in the "magnetic (with fixed gate)" folder (once unscaled and once rescaled), each plateau gives a density for the electrons, the mean and std are calculated. This is compared to the result from parts 2b and 4c and to the electron density from part 6b at the given gate voltage.

### 7b

Every Rxy-based quantity, computed with the raw readings and with the rescaled readings, is compared to a measurement of the same quantity that does not use Rxy.

### 7c

The unscaled measurements are compared to the rescaled measurements in both the deviation from the Rxy-independent reference and Gate-sweep SdH minima. Both of these tests have known values and are compared to those values.

## Part 8

### 8a

The transport mobility and transport time are calculated.

### 8b

The SdH oscillations are plotted as a function of 1/B with a log scale in the y-axis. Then, the code fits the data linearly to find the dingle time. Figure 9 of the paper.

## Part 9

### 9a

The temperature dependency on the size of the magnetic field is plotted, for the same files as in part 5a. Figure 10 of the paper.

### 9b

During the cooldown from the higher temperature to the lower one (the "Rt-IV-16_47_30 …wrongtemp" file), as a function of time, the temperature, its derivative and the Rxx noise are plotted. And, the lambda point of transition is calculated. Figure 11 of the paper.

### 9c

A failed attempt to extract the exponent α.

## Part 10

### 10a

Resistance vs temperature during the cool-down (from room temperature, in the "resist-temp" folder) is plotted. And, the peak is calculated using a parabolic fit. In addition, 2 fits are made for the competing mechanisms (Figure 3 of the paper).

### 10b

The Fermi energy and the effective mass are calculated.

## Part 11

Summarizes of all the other code (Table III of the paper).
