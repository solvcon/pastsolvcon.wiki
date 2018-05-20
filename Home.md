Welcome to the solvcon wiki!


# Users

## Installing Prerequisites

There are many scripts to help you build a environment ready to install SOLVCON. However, if you are a newbie of unit-like system, or want to set up everything from scratch in a just-installed Ubuntu Linux, I would recommend to refer to `.travis.yml` because it illustrates what to install and what are the steps to get everything ready (so it could execute the tests). For example, inspiring by `.travis.yml`, we know we need to install the following packages by apt:

* liblapack-pic
* liblapack-dev

We also prepare all python packages by the help of scripts:

* `./contrib/devenv/create.sh` to create an conda environment.
* `./build/env/start` to activate the conda environment created by the above step.  
* `./contrib/conda.sh` to pull everything we need in the conda environment.
* `./contrib/build-pybind11-in-conda.sh` to build pybind11

Now it is ready to execute `python setup.py build_ext --inplace` shown in the README or the official document of SOLVCON to build and install SOLVCON.

3D Shock Tube


***



# Developers
TBD

***

# Our community
TBD
***

