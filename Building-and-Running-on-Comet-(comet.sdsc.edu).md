These are the steps to build and run GenASiS Basics Examples on [Comet Supercomputer (comet.sdsc.edu)] (http://www.sdsc.edu/support/user_guides/comet.html) :

1. Download or clone GenASiS Basic from [its GitHub page](https://github.com/reubendb/GenASiS_Basics)

2. Create a new file in `GenASiS_Basics/Build/Machines` with the name `Makefile_Comet_Intel` and the following content:
    ``` 
    # Makefile for Comet (comet.sdsc.edu) with Intel compiler
    FORTRAN_COMPILE      = mpif90 -c
    FORTRAN_BOUND_CHECK  = -CB
    FORTRAN_DEBUG        = -g -warn all -fpe0 -fpe-all=0 -ftrapuv -traceback
    FORTRAN_OPTIMIZE     = -fast
    FORTRAN_PROFILE      =
    
    LINK = mpif90
    
    #-- Silo library include and link line flag and location
    INCLUDE_SILO = -I/oasis/scratch/comet/rbudiard/temp_project/software/silo/4.9.1/intel2015/include
    LIBRARY_SILO = -L/oasis/scratch/comet/rbudiard/temp_project/software/silo/4.9.1/intel2015/lib -lsilo 
    ```
3. Set the environment to use the correct makefile: `export GENASIS_MACHINE=Comet_Intel`

4. Swap the default modulefile for Intel to use the latest intel compiler: `module swap intel intel/2015.2.164`

5. Make the examples:
    ```
    cd GenASiS_Basics/Programs/Examples/Basics/FluidDynamics/Executables
    make
    ````

6. To run one of the examples (e.g. `RiemanProblem_Comet_Intel`) on the compute node, you must create a batch script. For example, create a file `RiemannProblem.sbatch` with the following content:
    ```
    #!/bin/bash
    #SBATCH --job-name="RiemannProblem"
    #SBATCH --output="RiemannProblem.%j.%N.out"
    #SBATCH --partition=compute
    #SBATCH --nodes=1
    #SBATCH --ntasks-per-node=4
    #SBATCH --export=ALL
    #SBATCH -t 10:00

    # Run job with 4 MPI tasks on 1 node
    ibrun -v ./RiemannProblem_Comet_Intel nCells=128,128 Dimensionality=2D \
    FinishTime=0.2
    ```

7. Submit the job: `sbatch RiemannProblem.sbatch`. Once your job is finished, you can inspect its output in the file `RiemanProblem.*.out`