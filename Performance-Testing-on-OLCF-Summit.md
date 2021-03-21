### Modules
You will need the `cmake` module to build Charm++ with `cmake`.
```
module load cmake
```

### ~Charm++ PAMILRTS Build~
```
./build ChaNGa pamilrts-linux-ppc64le smp -j16 --with-production
```

### Charm++ UCX Build
You need to install PMIx (v3.1.5 or later) and UCX (v1.9.0 or later) in separate folders and pass them to the Charm++ build command.
```
./build ChaNGa ucx-linux-ppc64le smp openpmix -j16 --with-production --basedir=$HOME/work/pmix-3.1.5/install --basedir=$HOME/work/ucx/install
```

### ChaNGa Build
```
./configure --enable-interlist=0 --disable-hexadecapole
make -j16
```

### ParaTreeT Modifications
See https://github.com/paratreet/paratreet/wiki/Performance-Testing-on-PSC-Bridges-2

### Validating Interaction Counts
See https://github.com/paratreet/paratreet/wiki/Performance-Testing-on-PSC-Bridges-2

### Job Management
* Submission: `bsub paratreet.sh`
* Check status: `bjobs`
* Allocation status: `showusage`
* Cancel: `bkill [Job ID]`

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
achInFile = /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472
achOutName = /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.bench
iLogInterval = 1
bStandard = 1
bDoDensity = 0
```

### ChaNGa Batch Script
2 processes per node with hyperthreading (SMT-4) seems to work best
```
#!/bin/bash
#BSUB -W 2:00
#BSUB -nnodes 1
#BSUB -P csc357
#BSUB -J changa-ucx-smt1-n1
#BSUB -o changa-ucx-smt1-n1.%J
#BSUB -alloc_flags "smt1"
##BSUB -N

n_nodes=1
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/changa
export LD_LIBRARY_PATH=$HOME/work/ucx/install/lib:$HOME/work/pmix-3.1.5/install/lib:$LD_LIBRARY_PATH

date

# SMT-1
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 20 +pemap L1-20 +commap L0

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 40 +pemap L2-41 +commap L0

# SMT-4
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 80 +pemap L4-83 +commap L0

date
```

### ParaTreeT Batch Script
2 processes per node with hyperthreading (SMT-4) seems to work best
```
#!/bin/bash
#BSUB -W 2:00
#BSUB -nnodes 1
#BSUB -P csc357
#BSUB -J paratreet-ucx-smt1-n1
#BSUB -o paratreet-ucx-smt1-n1.%J
#BSUB -alloc_flags "smt1"
##BSUB -N

n_nodes=1
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/paratreet/examples
export LD_LIBRARY_PATH=$HOME/work/ucx/install/lib:$HOME/work/pmix-3.1.5/install/lib:$LD_LIBRARY_PATH

date

# SMT-1
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 20 +pemap L1-20 +commap L0

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 40 +pemap L2-41 +commap L0

# SMT-4
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 20 +pemap L4-83 +commap L0

date
```