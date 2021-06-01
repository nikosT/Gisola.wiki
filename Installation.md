<a href="https://github.com/nikosT/Gisola">
<img src="https://github.com/nikosT/Gisola/blob/main/gisola.png" width="40%"/>
</a>
<br/><br/>

## Prerequisites

1. Install **conda** ([guide](https://kaust-vislab.github.io/python-novice-gapminder/00-getting-started-with-conda/index.html)). Tested on v. 4.10.0
2. Install **gfortran**. _Usually already install with the Linux OS._ Tested on v. 9.3.0
3. Install **NVIDIA HPC SDK**. Works on v. 20.9. \
**WARNING**: it is not working properly on v. 21.3 for the OpenACC implementation

Synopsis
| APPLICATION        | GFORTRAN           | NVIDIA HPC SDK |
| ------------- |:-------------:| :-----:|
| Axitra      | OK | - |
| ISOLA - OpenMP  | OK      |   OK |
| ISOLA - OpenACC  | OK      |   OK* |

* Works on v. 20.9. It is not working properly on v. 21.3

https://developer.nvidia.com/nvidia-hpc-sdk-209-downloads

## Test
Evaluate setup by running a benchmark.
