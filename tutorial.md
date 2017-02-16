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
calls we have the “customer code” which is the code that will benefit
from the new techniques developed at the `PROGRESS` level.

Installing the libraries
========================

Log into the Darwin cluster by using the “ssh” command as follows:

      $ ssh name@darwin-fe1.lanl.gov

Before installing the libraries we will make sure to load the following
modules.

      $ module load gcc/5.4.0
      $ module load openmpi/1.10.3-gcc_5.4.0
      $ module load cmake
      $ module load mkl
      $ source /projects/opt/intel/parallel_studio_xe_2016/mkl/bin/mklvars.sh intel64

It is strongly recommended to add this lines and the end of the bashrc
(`$ cd ; vi .bashrc`) to do this automatically any time we log into the
cluster.

Clone the BML library (in your home directory) by doing[^1]:

      $ cd 
      $ git clone -b develop git@github.com:qmmd/bml.git

Take a loot at the `example_build.sh` file which has a set of
instructions for configuring. Configure the installation by typing:

      $ sh example_build.sh

The build.sh script is called and the installation is configured by
creating the `build` directory. Go into the build directory and type:

      $ make
      $ make install

To ensure bml is installed correctly type `$ make tests` or
`$ make test ARGS="-V"` to see details of the output. Series of tests
results should follow:

After BML is installed, return to you home folder and “clone” the
PROGRESS repository[^2]. To do this type:

      $ cd 
      $ git clone git@gitlab.lanl.gov:qmmd/progress.git

NOTE: Complains about proxy could arise. If this is the case send an
email to the gitlab support. Once the folder is cloned, cd into that
folder and use the `example_build_darwin` file to configure the
installation by following the same steps as for the bml library. Note
that the variable USER has to be changed by your user name in the
`example_build_darwin` file before running it.

      $ sh example_build_darwin
      $ cd build
      $ make; make install 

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
----------------------------------------------------

Edit the `Makefile` file by setting up the appropriate username and
installation path as following:

        progress_PATH = ${HOME}/qmd-progress
        bml_PATH = ${HOME}/bml
        metis_PATH = ${HOME}/Programs/metis-5.1.0
        
        LINKINGLINE = -L${progress_PATH}/install/lib -lprogress -L${bml_PATH}/install/lib -lbml \                                                                           
                      -L${metis_PATH}/install -lmetis 

[^1]: In order to have access to the repository you should have a github
    account and make sure to add your public ssh Darwin key in the
    configuration windows of github.

[^2]: Here also we need to make sure to have the right access (to just
    download the repository a “reporter” status is enough. Also make
    sure to add the ssh Darwing public key to the configuration windows
    of your gitlab account).
