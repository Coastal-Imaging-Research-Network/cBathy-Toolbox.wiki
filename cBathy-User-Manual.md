Welcome to the cBathy-Toolbox wiki! This wiki is designed for documentation and discussion of cBathy processing codes which can be found [here](https://github.com/Coastal-Imaging-Research-Network/cBathy-Toolbox).  Click the links below for more information. Edit as necessary.

1. [Introduction](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Introduction)

2. [Background](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Background)

    This section describes background about the complications of bathymetry estimation from optical sensors and the principles adopted by cBathy.

3. [cBathy Algorithm](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/cBathy-Algorithm)

    This section is split up into multiple sub-sections:
    1. [Sampling Array](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/The-Sampling-Array)

        This section describes the principles for design of cBathy's sampling array and analysis design.
    
    2. [The `bathy` Structure](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/The-bathy-structure)
        
        This section discusses the three phases of analysis and the corresponding nature of the bathy structure that is the output by cBathy.

    4. [The Process Error](https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Process-Error,-Q)

        This section describes the process error that is required for Kalman filtering during the `runningAverage` calculation. A process error function should be developed or calibrated from the existing location specific function before the Kalman Filter component of the algorithm is run.  For example in Duck, NC, process error is a calibrated function of the offshore wave height and a grid-nodes cross-shore location.  

    5. [The Settings File] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Settings-File)

        This section discusses the settings file that is used to configure the analysis for any new site.

    6. [Parallel Processing] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Parallel-code)

        This section gives a short note on using cBathy with a parallel processing version of MATLAB.

    7. [Debugging] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Debugging)

        This section contains a lengthy description of debugging support in cBathy.

8. [Appendix A] (https://github.com/Coastal-Imaging-Research-Network/cBathy-toolbox/wiki/Appendix-A)

    This section contains an example pixel collection m-file.
