# Installation

1) First, clone this project. 

2) Add project's directory to a PYTHONPATH environmental variable.

3) Open file Storage/ProjectStructure.py and change HOME variable to value you wish (it means, where project folder will be created)

Now you can work!

# Howto

## Create project from original Nix files

1) Run script Storage/OriginalsToProject.py with folder with original NIX Files and bestPars.json file.

python Storage/OriginalsToProject.py path_to_directory

2) bestPars.json should have inside "xData" section with times, "bestPars" section with Double Exponent parameters for each neuron. 

3) Only neurons that are present in "bestPars" section, will be included into the project.

4) Resulting NIX Files in folder HOME/DATA/FITTING/ will have some common inputs (subthreshold and derivative, BeforeStimulus, DuringStimulus, AfterStimulus, DuringAfterSimulus and also scaled versions (e-7)) and outputs (that are given by neoNIXIO.RawDataAnalyser function, but named internally as Trial0-BeforeStimulus, ... Trial0-DuringAfterStimulus e.t.c.)

5) You can add custom inputs and outputs using ModelfittingIO object (see Inputs and Outputs).

## Model fitting

This project gives you several opportunities to work with model fittings, not thinking about how Brian Model Fitting Toolbox works inside.

1) On basic level, you can use functions from BrianUtils.ModelFitter, they work with neo.AnalogSignal and neo.SpikeTrain, but don't know about NIX format. Use ModelfittingIO additionally, to store all required info.

2) Second, you can use NixModelFitter interface (NixUtils.NixModelFitter). It directly works with NIX File (takes inputs, outputs, writes fits e.t.c)

3) Third, there is scripts Fitting/confFitting.py, that runs model fitting, using configuration file. Doesn't require programming.

### BrianUtils.ModelFitter

`function FitSingleCompartmentalModel(NModel, input, output, popsize=10000, maxiter=100, method="RK", algorithm ="CMAES", algo_params = None, returninfo = True)`

`returns Brian.modelfitting.modelfittingresults object.`

`NModel - model instance (see BrianUtils.NeuronalModels)`

`input - neo.AnalogSignal`

`output - neo.SpikeTrain`

### NixModelFitter

Just example of usage:

<pre><code class='python'>
from NixUtils import NixModelFitter as nmf\n
from BrianUtils.NeuronalModel import GetModelById
f = nmf.NixModelFitter(expname, dir=None, mode="w") #if dir is None, opens file from HOME/DATA/FITTING
inits = getattr(GetModelById("adex"), "bursting_rebound") #we want to use predefined bursting_rebound initial point
f.FitModel(model="adex", input="subthreshold-DuringAfterStimulus", 
    output = "Trial5-DuringAfterStimulus", #input and output names from NIX file
    inits = inits, maxiter = 1000, # runs model fitting algorithm for 1000 iterations
    duration=1250) #duration - float, in seconds. If None, then equal to input duration
</code></pre>

