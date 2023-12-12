## Computer requirements
The model has only been tested on Ubuntu and MacOS (ARM and x86-64). In theory it should work for other versions of Linux, as long as they have the required libraries. The model is not multithreaded; the recommended minimum configuration is 4 cores and 4 GB of memory.

## Software requirements
* Julia (version 1.9.1 or later)
* Python (version 3.10 or later)
* NumPy and SciPy
* gfortran (NB: do not use ifort or aocc)
* netcdf-fortran
* make
* OpenMP

## Installation instructions
Currently, the code must be installed manually; automated installation is planned for a future update. Follow the steps below exactly.
* `$ cd socrates`
* `$ cp ../res/Mk_cmd_PLAT ./make/Mk_cmd where PLAT is your platform`
* `$ ./build_code`
* `$ source set_rad_env`
* `$ cd julia`
* `$ julia`
* `julia> ]`
* `(@v1.9) pkg> add OffsetArrays`
* `(@v1.9) pkg> add Revise`
* `(@v1.9) pkg> add PCHIPInterpolation`
* `(@v1.9) pkg> add LaTeXStrings`
* `(@v1.9) pkg> add Plots`
* `(@v1.9) pkg> add NCDatasets`
* `(@v1.9) pkg> add DataStructures`
* `(@v1.9) pkg> add Glob`
* `(@v1.9) pkg> add ArgParse`
* `(@v1.9) pkg> add NLsolve`
* `(@v1.9) pkg> add LineSearches`
* `(@v1.9) pkg> activate .`
* Press backspace
* `julia> cd("src")`
* `julia> include("generate_wrappers.jl")`
* `julia> exit()`
* `$ cd lib`
* `$ make`
* `$ cd ../../..`
* You will end up in the root directory of the repository.
* **You will also need to configure a Python environment that includes NumPy and SciPy.**
* Note that the first execution of the code on your machine will be slow to start, as Julia will need to perform some optimisation and precompilation steps.

## Testing your installation
The executable `demo_tests.jl` will run a series of tests to ensure that the model is producing the expected results.


