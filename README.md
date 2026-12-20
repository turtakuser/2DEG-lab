# Transport Properties of Two-Dimensional Electron Gas

This repository contains both the data collected and the code used for the 2DEG experiment for lab C. This experiment deals with the Quantum Hall Effect (QHE) and Shubnikov de Haas oscillations (SdH) in a 2D electron gas (2DEG) formed in the interface between 2 materials. Various quantities we're left constant while others were changed, the code takes the data provided and plots all the necessary graphs, and calculates various sizes (such as the electron density, the effective mass and so on) using fits and minima finding etc. (while remembering to keep track of any errors).

## Part 0

Extract the data from the data folder.

## Part 1

For every file, the swept quantity is found from the data (the column that changes) and used as the x-axis. Each title states what was swept and what was held fixed; the fixed temperature is the bath temperature (thermometer reading at B=0). The y-axis is both Rxx and Rxy.

## Part 2

### 2a

For every file where the magnetic field B is swept (the "magnetic" and "magnetic (with fixed gate)" folders and the file that begins with "RH" in the cold folder), Rxy is plotted against the magnetic field. Then, the plateaus are found for each graph (This is the QHE).

### 2b

In those same files, only where the gate voltage is 0 (without the "magnetic (with fixed gate)" folder), Rxy is again plotted against the magnetic field. But, the range is that of low magnetic fields (below a size of 1 Tesla). The graphs are fitted linearly, and using the slope, the electron density is calculated.

## Part 3

For every file used in part 2a, but only the ones with full range of the magnetic field (2 directions), the symmetrized Rxx is plotted against 1/B. Then, all the minimums are found for each graph. It then find the period of the minimums (not including spin splitting) using a linear fit. Then, the period is used to calculate the electron density once more.

## Part 4

### 4a

Since the plateaus of the QHE are supposed to be at known heights, we find the multiplicative factor that makes the levels be at the correct heights, using a simple calculation. All the corresponding measurements are rescaled based on that factor. This is done for all files from part 2a. Then, the code summarizes all the data extracted from this subpart.

### 4b

The theoretical magnetic fields where a minimum is expected in Rxx is compared to the actual magnetic field where this occurs in the files used in part 2b.

### 4c

Part 2b is repeated, now rescaled in accordance with part 4a.

### 4d

Plateaus in Rxy and minima in Rxx occur only at even filling factors. Odd filling factors imply spin splitting. So, for every file from part 2a, Rxx and its derivative are plotted against the filling factor. If we see a dip at an odd filling value, spin splitting has occurred. The code then tabulates the results.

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

