![image](./figures/arte.png){width="10cm"}

Introduction
============

This tutorial is oriented towards contributors/users of the PROGRESS
library. It is a step-by-step explanation on how to use and contribute
with this computational framework. The tutorial is organized as follows:
First, it gives a guide on how to properly install these libraries and
have a “sample program” running. Next, it shows how to add a
functionality to the libraries. Finally, it shows how to integrate these
libraries to an existing code.

Three level abstraction framework
---------------------------------

These capabilities are included in a computational framework aiming to
foster developments in computational chemistry packages. The framework
relies on two main libraries (`PROGRESS` and
[`BML`](https://github.com/qmmd/bml)) were the computational
developments are performed. In the `BML` library, the basic matrix
operations are taken into account. Essentially, these operations consist
of linear algebra matrix operations which are optimized based on the
format of the matrix and the architecture where the program program will
run. At the intermediate level, the `PROGRESS` library contains all the
solvers (new techniques) that are developed where every matrix operation
is taken care by calling the `BML` library. At the highest end of the
calls we have the “application code” which is the code that will benefit
from the new techniques developed at the `PROGRESS` level.

Requirements
============

In order to follow this tutorial, we will assume that the reader have a
`LINUX` or `MAC` operative system with the following packages properly
installed:

-   The `git` program for cloning the codes.

-   A `C/C++` compiler (`gcc` and `g++` for example)

-   A `Fortran` compiler (`gfortran` for example)

-   The LAPACK and BLAS library (GNU `libblas` and `liblapack`
    for example)

-   The `python` interpreter (not essential).

-   The `pkgconfig` and `cmake` programs (not essential).

On an `x86_64` GNU/Linux Ubuntu 16.04 distribution the commands to be
typed are the following:

          $ sudo apt-get update   
          $ sudo apt-get --yes --force-yes install gfortran gcc g++
          $ sudo apt-get --yes --force-yes install libblas-dev liblapack-dev   
          $ sudo apt-get --yes --force-yes install cmake pkg-config cmake-data 
          $ sudo apt-get --yes --force-yes install git python            
        

**NOTE:** Through the course of this tutorial we will assume that the
follower will work and install the programs in the home directory
(`$HOME`).

Download:
=========

We will need to clone two essential repositories. One for PROGRESS:

          cd; git clone -b latte-lib-prog https://cnegre:chris314@github.com/losalamos/LATTE_dev.git
        

And another for BML:

          cd; git clone -b develop https://github.com/qmmd/bml.git
        

**NOTE:** Make sure your public ssh key is added to your github profile
in order to be able to clone this repositories. Alternative to the git
command, these two codes can be Downloaded directly as a `.zip` file
from the github webpage clicking on the “clone or download button” and
choosing the “download zip” option. For the case of PROGRESS go to:
[`https://github.com/lanl/qmd-progress`](https://github.com/lanl/qmd-progress)
and for BML go to:
[`https://github.com/lanl/bml/tree/develop`](https://github.com/lanl/bml/tree/develop).

Installing the libraries
========================

BML has to be the first library to install. There is an
`example_build.sh` file that has all the settings for both configuration
and installation.

      $ cd bml; ./example_build.sh
      $ cd build; make; make install 

To ensure bml is installed correctly type `$ make tests` or
`$ make test ARGS="-V"` to see details of the output. Series of tests
results should follow.

After installing this library we need to install the PROGRESS library.
Also for this library, there is an `example_build.sh` file that has all
the settings for both configuration and installation.

      $ cd bml; ./example_build.sh
      $ cd build; make; make install 

You can test the installation by typing `$ make tests` in the same way
as it is done for BML.

Installing METIS
----------------

For some applications and to use the graph-based approach, the METIS
library needs to be installed. To do this, an installation package needs
to be downloaded from the
[METIS](http://glaros.dtc.umn.edu/gkhome/metis/metis/download) webpage.
Follow the instructions to properly install the library as lines will
need to be added in the customer code to call this library.

Compiling the application code with PROGRESS and BML
====================================================

Edit the `Makefile` file by setting up the appropriate username and
installation path as following:

        progress_PATH = ${HOME}/qmd-progress
        bml_PATH = ${HOME}/bml
        metis_PATH = ${HOME}/Programs/metis-5.1.0
        
        LINKINGLINE = -L${progress_PATH}/install/lib -lprogress -L${bml_PATH}/install/lib -lbml \                                                                           
                      -L${metis_PATH}/install -lmetis 
