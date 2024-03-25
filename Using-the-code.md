To install the code, follow the instructions on [[Setting up|Setting up]]. Only read-on once you have confirmed that the code is working.

## Running the model
Physical and numerical parameters are passed to AGNI using a configuration file in the TOML format. There are example configurations in `res/config/`. The default configuration file contains comments explaining the purpose of each parameter. Explanations for some of the parameters are provided below. 

To run the model, simply execute `./agni.jl [cfg]` where `[cfg]` is the path to the required configuration file. If `[cfg]` is not passed, then the default configuration will be used.

## Parameters 
To be completed.

## Outputs
Results are optionally plotted and animated, and may be saved as NetCDF or CSV files. 

