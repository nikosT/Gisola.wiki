<p align="center">
<a href="https://github.com/nikosT/Gisola">
<img src="https://github.com/nikosT/Gisola/blob/main/gisola.png" width="30%"/>
</a>
</p>



## Prerequisites

1. Install `conda` ([here](https://kaust-vislab.github.io/python-novice-gapminder/00-getting-started-with-conda/index.html)). Tested on v. 4.10.0
2. Install `gfortran` ([here](https://askubuntu.com/questions/1214032/how-to-install-fortran-on-ubuntu)). Tested on v. 9.3.0
3. _(optional)_ Install `nvfortran` from the `NVIDIA HPC SDK` ([here](https://developer.nvidia.com/nvidia-hpc-sdk-209-downloads)). Tested on v. 20.9

* Compatibility:
    | APPLICATION        | GFORTRAN           | NVFORTRAN |
    | ------------- |:-------------:| :-----:|
    | Axitra      | OK | - |
    | ISOLA - OpenMP  | OK      |   OK |
    | ISOLA - OpenACC  | -      |   OK * |

    **WARNING**: Works on v. 20.9. It is not working properly on v. 21.3

* Comments:
    * OpenMP model :arrow_right: for CPU multiprocessing only
    * OpenACC model :arrow_right: for GPU but it will fall back to CPU _(if GPU not found)_

## Installation
1. Download and extract our [code](https://github.com/nikosT/Gisola/archive/refs/heads/main.zip)
2. Setup Python3 and the associated packages on a conda environment. From the terminal run:
    ```bash
    cd main;
    conda env create -f environment.yml
    ```
3. Compile our (modified) Axitra program using the `gfortran` compiler:
    ```bash
    cd core/green;
    make
    ```
    You should see now the `gr_xyz` executable

4. Compile the enhanced version of ISOLA. Choose one MODEL option according to your preferences:
    ```bash
    cd core/inversion;
    make MODEL=openmp # uses gfortran - CPU only
    make MODEL=openacc # uses nvfortran - GPU with CPU fallback
    ```
    You should see now the `isola` executable

* Comments
    * Before running any of the compilations be sure that the paths to gfortran and/or nvfortran are correct inside the `core/green/Makefile` and the `core/inversion/Makefile`. Default values are set up.
    * In case you want to retry compilations, always type `make clean` before you compile in any of the models.

## Test
Evaluate setup by running the benchmark.
