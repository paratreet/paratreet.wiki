# ParaTreeT

## 1. Download Lambb Benchmark

If the benchmark is not already available in `/gpfs/alpine/proj-shared/csc357/changa` on Summit, download both `lambb.param` and `lambb.00500` files from https://github.com/N-BodyShop/changa/wiki/ChaNGa-Benchmarks.

## 2. Build Charm++
You will need the `cmake` module to build Charm++ with `cmake`.
```
module load cmake
```

You need to ensure that https://github.com/UIUC-PPL/charm/pull/3449 has been merged in to your Charm++ so that it doesn't hang at large node counts.
Passing `+no_isomalloc_sync` at runtime gets rid of hang issues with the PAMILRTS layer at large scale.

### PAMILRTS Build (Recommended)
```
./build ChaNGa pamilrts-linux-ppc64le smp -j16 --with-production
```

### UCX Build
You need to install PMIx (v3.1.5 or later) and UCX (v1.9.0 or later) in separate folders and pass them to the Charm++ build command.
```
./build ChaNGa ucx-linux-ppc64le smp openpmix -j16 --with-production --basedir=$HOME/work/pmix-3.1.5/install --basedir=$HOME/work/ucx/install
```

## 3. Build ParaTreeT

To match the timestep size with ChaNGa, you need to have the `getTimeStep` function in `examples/Gravity.C` return the same value as ChaNGa's `dDelta`, which is specified in the param file of the benchmark (e.g., `lambb.param`). When you want to run the lambb benchmark, make the following modification:
```
Real ExMain::getTimeStep(...) { return .3e-4; }
```

You will also need to change the `-DHEXADECAPOLE` to `-DBARNESHUT` in `examples/Makefile`. The hexadecapole-based simulation fails when compiled with `-Ofast` and needs to be compiled with `-O3` or lower.

You can then build ParaTreeT by following the directions in https://github.com/paratreet/paratreet/.

## 4. Run ParaTreeT with Lambb Benchmark
2 processes per node with SMT-2 seems to work best on Summit.

### PAMILRTS Batch Script
```
#!/bin/bash
#BSUB -W 0:10
#BSUB -nnodes 256
#BSUB -P csc357
#BSUB -J paratreet-pami-n256-o1
#BSUB -o paratreet-pami-n256-o1.%J
#BSUB -alloc_flags "smt4"

n_nodes=256
odf=1 # Overdecomposition factor

n_procs=$(($n_nodes * 2))
n_pes=$(($n_procs * 42))
n_subtrees=$(($n_pes * $odf))
n_partitions=$(($n_pes * $odf))

set -x
cd $HOME/work/paratreet/examples

date

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity.pami -f /gpfs/alpine/proj-shared/csc357/changa/lambb.00500 -i 10 -t bin -d sfc -n $n_subtrees -p $n_partitions +ppn 42 +pemap L0-83:2 +no_isomalloc_sync

date
```

### UCX Batch Script
```
#!/bin/bash
#BSUB -W 0:20
#BSUB -nnodes 16
#BSUB -P csc357
#BSUB -J paratreet-ucx-n16
#BSUB -o paratreet-ucx-n16.%J
#BSUB -alloc_flags "smt4"

n_nodes=16
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/paratreet/examples
export LD_LIBRARY_PATH=$HOME/ucx-1.11.1/install/lib:$HOME/pmix-3.1.5/install/lib:$LD_LIBRARY_PATH

date

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity.ucx -f /gpfs/alpine/proj-shared/csc357/changa/lambb.00500 -i 10 -t bin -d sfc +ppn 40 +pemap L4-83:2 +commap L0 +no_isomalloc_sync

date
```

## Validating Interaction Counts
Use `-DCOUNT_INTERACTIONS=1` in `Makefile`

# ChaNGa

You should have the Lambb benchmark ready and Charm++ built.

## 1. Build ChaNGa
```
git clone git@github.com:N-BodyShop/changa.git
git clone git@github.com:N-BodyShop/utility.git

cd changa
export CHARMC=$HOME/work/charm-paratreet/bin/charmc
./configure --enable-interlist=0 --disable-hexadecapole
make -j16
```

## 2. Modify Parameter File

You may need to modify the parameter file and specify where the benchmark file is located.

### dwf1.6144 (50M particles)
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

### lambb (80M particles)

**Change dTheta from .6 to .7 to match ParaTreeT!**
```
#
# lambs test run
#
dLambda = .7
dOmega0 = .3
dHubble0 = 2.894405
nSteps = 10
# roughly 1/10000th of a Hubble time; single stepping
dDelta = .3e-4
dEta = .2
dTheta = .7
bComove = 1
bPeriodic = 1
nReplicas = 1
dPeriod = 1.0
achInFile = /gpfs/alpine/proj-shared/csc357/changa/lambb.00500
achOutName = /gpfs/alpine/proj-shared/csc357/changa/lambb.bench
iLogInterval = 1
```

## 3. Run ChaNGa

2 processes per node with SMT-2 seems to work best on Summit.

### PAMILRTS Batch Script
```
#!/bin/bash
#BSUB -W 0:20
#BSUB -nnodes 16
#BSUB -P csc357
#BSUB -J changa-pami-n16
#BSUB -o changa-pami-n16.%J
#BSUB -alloc_flags "smt4"

n_nodes=16
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/changa

date

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa.pami/gpfs/alpine/proj-shared/csc357/changa/lambb.param +ppn 42 +pemap L0-83:2 +balancer DummyLB +no_isomalloc_sync

date
```

### UCX Batch Script
```
#!/bin/bash
#BSUB -W 0:20
#BSUB -nnodes 16
#BSUB -P csc357
#BSUB -J changa-ucx-n16
#BSUB -o changa-ucx-n16.%J
#BSUB -alloc_flags "smt4"

n_nodes=16
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/changa
export LD_LIBRARY_PATH=$HOME/ucx-1.11.1/install/lib:$HOME/pmix-3.1.5/install/lib:$LD_LIBRARY_PATH

date

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa.ucx /gpfs/alpine/proj-shared/csc357/changa/lambb.param +ppn 40 +pemap L4-83:2 +commap L0 +balancer DummyLB +no_isomalloc_sync

date
```

## Validating Interaction Counts
Use `-DCOUNT_INTERACTIONS=1` in `Makefile`
After configure, add `-DCHANGA_REFACTOR_PRINT_INTERACTIONS` to `defines` in `Makefile`

# OLCF Summit

## Job Management
* Submission: `bsub paratreet.sh`
* Check status: `bjobs`
* Allocation status: `showusage`
* Cancel: `bkill [Job ID]`