cjBitSeq does not use `OpenMP` to provide multicore parallelism and so the `OMP_NUM_THREADS` environment variable is ignored. Instead, cjBitSeq uses the GNU Parallel script to run multiple copies of cjBitSeq. By default this will run on all cores in the node, unless told not to. The `PARALLEL` environment variable is accepted by the GNU Parallel script as a way of controlling how many cores it can use.

Assume that we wish to run cjBitSeq on a server using 12 cores. This should be done using a jobscript, explicitly defining the number of cores. For this purpose the user should use the `export PARALLEL` command in the jobscript. For example, the header of the job-script should be similar to the following lines of code:

**Jobscript 1: (Good practice)**
```
#$ -pe smp.pe 12
#!/bin/bash`
export PARALLEL=-j$NSLOTS
cjBitSeq outputDir A1.prob A2.prob C B1.prob B2.prob
```
The user should **not** use `OMP_NUM_THREADS` in order to define the number of cores, i.e:

**Jobscript 2: (Bad practice)**
```
#$ -pe smp.pe 12
#!/bin/bash
export OMP_NUM_THREADS=$NSLOTS
cjBitSeq outputDir A1.prob A2.prob C B1.prob B2.prob
```
In the case of **Jobscript 1**, the job will run using 12 cores as defined. In the case of **Jobscript 2** however, the job will ignore the `OMP_NUM_THREADS` and will take all available cores, as discussed previously. 

