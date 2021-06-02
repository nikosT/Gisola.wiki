<a href="https://github.com/nikosT/Gisola">
<img src="https://github.com/nikosT/Gisola/blob/main/gisola.png" width="40%"/>
</a>
<br/><br/>

## Prerequisites

1. Install **conda** ([here](https://kaust-vislab.github.io/python-novice-gapminder/00-getting-started-with-conda/index.html)). Tested on v. 4.10.0
2. Install **gfortran** ([here](https://askubuntu.com/questions/1214032/how-to-install-fortran-on-ubuntu)). Tested on v. 9.3.0
3. _(optional)_ Install **NVIDIA HPC SDK** ([here](https://developer.nvidia.com/nvidia-hpc-sdk-209-downloads)). Tested on v. 20.9

Compatibility:
| APPLICATION        | GFORTRAN           | NVIDIA HPC SDK |
| ------------- |:-------------:| :-----:|
| Axitra      | OK | - |
| ISOLA - OpenMP  | OK      |   OK |
| ISOLA - OpenACC  | -      |   OK* |

\* **WARNING**: Works on v. 20.9. It is not working properly on v. 21.3\
\
OpenMP model :arrow_right: for CPU multiprocessing only\
OpenACC model :arrow_right: for GPU but it will fall back to CPU _(if GPU not found)_

## Installation
1. Download [Gisola](https://github.com/nikosT/Gisola/archive/refs/heads/main.zip)
2. Setup Python3 and packages on conda environment. From terminal run:
```bash
cd main;
conda env create -f environment.yml
```
3. Compile our (modified) Axitra program:
```bash
cd greens;
make
```
You should see now the **gr_xyz** executable


## Test
Evaluate setup by running the benchmark.
