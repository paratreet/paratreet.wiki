### Modules
You need to ensure that these are loaded before submitting a job (or put it in your job script).<br/>
Probably best if you put these in your **.bashrc**.
```
module load gcc
module load mvapich2/2.3.5-gcc8.3.1
```

### Charm++ IB verbs Build
```
./build ChaNGa verbs-linux-x86_64 smp -j --with-production
```
You may need to increase `blockAllocRatio` and `blockThreshold` in `src/arch/verbs/machine-ibverbs.C`, such as `blockAllocRatio = 1024` and `blockThreshold = 11`. Once this PR (https://github.com/UIUC-PPL/charm/pull/3304) gets merged, you can supply these parameters at runtime using `+IBVBlockAllocRatio` and `+IBVBlockThreshold`.

### ChaNGa Build
```
./configure --enable-interlist=0 --disable-hexadecapole
make -j16
```

### ParaTreeT Modifications
* To match timestep size with ChaNGa, have the `getTimeStep` function just return the same value as ChaNGa's `dDelta` (specified in param file), e.g.
```
Real getTimeStep(...) { return .01e-3; }
```

### Validating Interaction Counts
* ParaTreeT: Use `-DCOUNT_INTERACTIONS=1` in `Makefile`
* ChaNGa: After configure, add `-DCHANGA_REFACTOR_PRINT_INTERACTIONS` to `defines` in `Makefile`

### Job Management
* Submission: `sbatch paratreet.sh`
* Check status: `squeue -u [Username]`
* Allocation status: `projects`
* Cancel: `scancel [Job ID]`

## Benchmark Files
* https://github.com/N-BodyShop/changa/wiki/ChaNGa-Benchmarks

### ChaNGa Param File
```
#
# dwf1.6144 test run
#
dLambda = .7
dOmega0 = .3
dHubble0 = 2.894405
nSteps = 10
# Tiny step to force single stepping
dDelta = .01e-3
dEta = .2
dTheta = .7
bComove = 1
bPeriodic = 1
nReplicas = 1
dPeriod = 1.0
achInFile = /ocean/projects/asc050015p/jchoi157/changa/dwf1.6144.01472
achOutName = /ocean/projects/asc050015p/jchoi157/changa/dwf1.6144.bench
iLogInterval = 1
bStandard = 1
bDoDensity = 0
```

### ChaNGa Batch Script
```
#!/bin/bash
#SBATCH -N 2
#SBATCH -p RM
#SBATCH -A mca94p018p
#SBATCH -t 01:00:00
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=16
#SBATCH -o %x-%j.out
#SBATCH -J changa-verbs-n2

set -x

cd $HOME/changa

pe_count=$(($SLURM_JOB_NUM_NODES * 120))

date

# srun was used with the UCX build of Charm++
#srun --mpi=pmi2 ./ChaNGa $PROJECT/changa/dwf1.6144.param ++ppn 15 +pemap L1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127 +commap L0,16,32,48,64,80,96,112

./charmrun ++mpiexec +p$pe_count ./ChaNGa $PROJECT/changa/dwf1.6144.param -p 16384 ++ppn 15 +pemap L1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127 +commap L0,16,32,48,64,80,96,112 +IBVBlockAllocRatio 2048 +IBVBlockThreshold 11 +no_isomalloc_sync

date
```

### ParaTreeT Batch Script
```
#!/bin/bash
#SBATCH -N 2
#SBATCH -p RM
#SBATCH -A mca94p018p
#SBATCH -t 01:00:00
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=16
#SBATCH -o %x-%j.out
#SBATCH -J paratreet-verbs-n2

set -x

cd $HOME/paratreet/examples/simple

pe_count=$(($SLURM_JOB_NUM_NODES * 120))

date

./charmrun ++mpiexec +p$pe_count ./Gravity -f $PROJECT/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a ++ppn 15 +pemap L1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127 +commap L0,16,32,48,64,80,96,112 +IBVBlockAllocRatio 1024 +IBVBlockThreshold 11 +no_isomalloc_sync

date
```

### Problem with 16+ nodes
Warning: `srun: Warning: can't honor --ntasks-per-node set to 8 which doesn't match the requested tasks 16 with the number of requested nodes 16. Ignoring --ntasks-per-node.`<br/>
Seems to cause a crash with ChaNGa.

Test script with hello example:
```
#!/bin/bash
#SBATCH -N 16
#SBATCH -p RM
#SBATCH -A mca94p018p
#SBATCH -t 00:10:00
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=16
#SBATCH -o %x-%j.out
#SBATCH -J hello-verbs-n16

set -x

cd $HOME/charm/examples/charm++/hello/1darray

pe_count=$(($SLURM_JOB_NUM_NODES * 120))

#srun --mpi=pmi2 ./hello 128 ++ppn 15 +pemap L1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127 +commap L0,16,32,48,64,80,96,112
./charmrun ++mpiexec-no-n ++remote-shell 'mpiexec -verbose' +p$pe_count ./hello 64 ++ppn 15 +pemap L1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127 +commap L0,16,32,48,64,80,96,112
```

What srun (invoked by charmrun) seems to be doing:<br/>
` [mpiexec@r116.ib.bridges2.psc.edu] Launch arguments: /usr/bin/srun -N 16 -n 16 --input none /opt/packages/mvapich2-2.3.5/gcc-8.3.1/bin/hydra_pmi_proxy --control-port r116:34509 --debug --rmk slurm --launcher slurm --demux poll --pgid 0 --retries 10 --usize -2 --proxy-id -1`<br/><br/>
Raw output can be found [here](files/hello-verbs-n16-422244.txt)