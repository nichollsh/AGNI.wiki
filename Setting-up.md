## Computer requirements
The model has only been tested on Ubuntu and MacOS (ARM and x86-64). In theory it should work for other versions of GNU/Linux, as long as they have the required libraries. The model is not multithreaded. The recommended minimum configuration is 4 cores and 4 GB of memory.

## Software requirements
* Julia (NB: install only from julialang.org - do not use your system package manager)
* gfortran (NB: do not use ifort or aocc)
* netcdf-fortran
* make
* OpenMP
* (optionally) Fastchem

## Installation instructions
Currently, the code must be installed manually; automated installation is planned for a future update. Follow the steps below exactly.
* `$ cd socrates`
* `$ ./configure`
* `$ ./build_code`
* `$ source set_rad_env`
* `$ cd julia`
* `$ julia`
* `julia> ]`
* `(@v1.9) pkg> add OffsetArrays Revise PCHIPInterpolation LaTeXStrings Plots NCDatasets DataStructures Glob ArgParse BinnedStatistics LoggingExtras`  
* `(@v1.9) pkg> activate .`
* Press backspace
* `julia> cd("src")`
* `julia> include("generate_wrappers.jl")`
* `julia> exit()`
* `$ cd lib`
* `$ make`
* `$ cd ../../..`
* You will end up in the root directory of the repository.
* Note that the first execution of the code on your machine will be slow to start, as Julia will need to perform some optimisation and precompilation steps.

If you want to couple to FastChem, that program will also need to be compiled separately. See the instructions [here](https://exoclime.github.io/FastChem/sections/installation.html#configuration-and-compilation-with-cmake).

## Testing your installation
The executable `demo_tests.jl` will run a series of tests to ensure that the model is producing the expected results.


