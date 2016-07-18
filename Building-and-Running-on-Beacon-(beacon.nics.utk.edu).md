These are the steps to build and run GenASiS Basics Examples on [Beacon cluster (beacon.nics.utk.edu)] (https://www.nics.tennessee.edu/beacon) :

1. Change to the scratch directory: `cd $SCRATCHDIR`

2. Download or clone GenASiS Basic from [its GitHub page](https://github.com/reubendb/GenASiS_Basics)

3. Edit the file in `GenASiS_Basics/Build/Machines/Makefile_Linux_Intel` on the following line:
    ```
    INCLUDE_SILO = ${SILO_INC}
    LIBRARY_SILO = ${SILO_LIB} -lsilo 
    ```
3. Set the environment to use the correct makefile: `export GENASIS_MACHINE=Linux_Intel`

4. Load the Silo modulefile: `module load silo/4.9.1`

5. Make the examples:
    ```
    cd GenASiS_Basics/Programs/Examples/Basics/FluidDynamics/Executables
    make
    ````

6. To run one of the examples (e.g. `RiemanProblem_Linux_Intel`) on the compute node, you must create a batch script. For example, create a file `RiemannProblem.pbs` with the following content:
    ```
    #!/bin/bash
    #PBS -l nodes=1,walltime=10:00
    #PBS -N RiemannProblem
    #PBS -j eo
    #PBS -A UT-NTNLEDU

    cd $PBS_O_WORKDIR

    mpiexec.hydra -np 4 ./RiemannProblem_Linux_Intel \
    nCells=128,128 Dimensionality=2D \
    FinishTime=0.25
    ```
7. Submit the job with the following command: `qsub RiemannProblem.pbs` 

## Setting up Beacon Profile with VisIt for Visualizing Results

Before you can use VisIt to visualize the results, you need to set up profile for Beacon:

1. Download VisIt 2.10.2 for your operation system at [VisIt website](https://wci.llnl.gov/simulation/computer-codes/visit/executables)

2. During installation, select "NICS network" for the installed profile

3. From VisIt select `Options --> Host profiles`, select `Darter` then click `Copy Host`. Name the new host `Beacon` and change the `Remote host name: beacon.nics.utk.edu` and `Path to VisIt Installation: /sw/beacon/visit`

4. Click on `Launch Profiles` tab, then `Parallel` tab, then un-check `Launch parallel engine`. Hit `Apply`.

5. From the menu, click `Options --> Save Settings`