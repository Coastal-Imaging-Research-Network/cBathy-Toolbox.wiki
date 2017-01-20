The heart of cBathy is the determination of accurate wavenumbers for a number of candidate frequencies supplied by the user in the settings file. The settings m-­‐file creates a variable structure called ‘params’ that contains all the user-­‐controllable options for any analysis. The terms settings and params will be used interchangeably in this text.

The determination of wavenumbers is carried out at an array of analysis points `[xm, ym]` that are also user supplied. From these results, depths can be estimated using [equation (1)](Wiki Background). The algorithm works in three phases and the results are stored in a bathy MATLAB structure that also has three major components (one for each phase). Details of the three algorithm phases are contained in HPH13 and won’t be described. Instead, the design of the sampling array, the details of the bathy structure, information about the process error, details of the settings file, and details about running parallel code and debugging will be described in the following sections:

1. [Sampling Array] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/The-Sampling-Array)
2. [The bathy structure] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/The-bathy-structure)
  1. [The fDependent Sub-structure] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/fDependent)
  2. [The fCombined Sub-structure] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/fCombined)
  3. [The runningAverage Sub-structure] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/runningAverage)
3. [The Process Error] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Process-Error,-Q)
4. [The Settings File] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Settings-File)
5. [Parallel code] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Parallel-code)
6. [Debugging] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Debugging)
  1. [Phase 1 Debugging](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Debugging-Phase-1)
  2. [Phase 2 Debugging] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Debugging-Phase-2)
  3. [Phase 3 Debugging] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Debugging-Phase-3)