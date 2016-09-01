1) You need to run script Storage/OriginalsToProject.py with folder with original NIX Files and bestPars.json file. 

2) bestPars.json should have inside "xData" section with times, "bestPars" section with DoubleExponent parameters for each neuron. 

3) Only neurons that are present in "bestPars" section, will be included into the project.

4) Resulting NIX Files in folder HOME/DATA/FITTING/ will have some common inputs (subthreshold and derivative, BeforeStimulus, DuringStimulus, AfterStimulus, DuringAfterSimulus and also scaled versions (e-7)) and outputs (that are given by neoNIXIO.RawDataAnalyser function, but named internally as Trial0-BeforeStimulus, ... Trial0-DuringAfterStimulus e.t.c.)

5) You can add custom inputs and outputs using ModelfittingIO object.