To install the code, follow the instructions on [[Setting up|Setting up]]. Only read-on once you have confirmed that the code is working.

## Running the model
To run the model, simply execute `./agni.jl [cfg]` where `[cfg]` is the path to the required configuration file. If `[cfg]` is not passed, then the default configuration will be used.

## Configuration 
AGNI configuration files are formatted using [TOML](https://toml.io/en/). There are example configurations in `res/config/`. 
The default configuration file contains comments explaining the purpose of each parameter, although some are explained in greater detail below. Take care to format the variables in the TOML file correctly. While there are no 'default values', not all parameters are required in all cases; the model will return an error naming any parameters which are both necessary and absent

Broadly, the configuration files are broken up into four sections:
* `[planet]` describes the physical characteristics of the planet
* `[files]` lists input/output files
* `[execution]` describes what the model should do
* `[plots]` describes which kind of plot to produce

## Outputs
Results are optionally plotted and animated, and data will be saved as NetCDF or CSV files. 

