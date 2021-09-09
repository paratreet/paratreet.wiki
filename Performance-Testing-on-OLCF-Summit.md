### Modules
You will need the `cmake` module to build Charm++ with `cmake`.
```
module load cmake
```

### Charm++

You need to ensure that https://github.com/UIUC-PPL/charm/pull/3449 has been merged in to your Charm++ so that it doesn't hang at large node counts.
Passing `+no_isomalloc_sync` at runtime gets rid of hang issues with the PAMILRTS layer at large scale.

#### PAMILRTS Build
```
./build ChaNGa pamilrts-linux-ppc64le smp -j16 --with-production
```

#### UCX Build
You need to install PMIx (v3.1.5 or later) and UCX (v1.9.0 or later) in separate folders and pass them to the Charm++ build command.
```
./build ChaNGa ucx-linux-ppc64le smp openpmix -j16 --with-production --basedir=$HOME/work/pmix-3.1.5/install --basedir=$HOME/work/ucx/install
```

### ChaNGa Build
```
git clone git@github.com:N-BodyShop/changa.git
git clone git@github.com:N-BodyShop/utility.git

cd changa
export CHARMC=$HOME/work/charm-paratreet/bin/charmc
./configure --enable-interlist=0 --disable-hexadecapole
make -j16
```

### ParaTreeT Modifications
* To match timestep size with ChaNGa, have the `getTimeStep` function just return the same value as ChaNGa's `dDelta` (specified in param file), e.g.
```
Real getTimeStep(...) { return .01e-3; }
```

### Validating Interaction Counts
See https://github.com/paratreet/paratreet/wiki/Performance-Testing-on-PSC-Bridges-2

### Job Management
* Submission: `bsub paratreet.sh`
* Check status: `bjobs`
* Allocation status: `showusage`
* Cancel: `bkill [Job ID]`

### Benchmark Files
* https://github.com/N-BodyShop/changa/wiki/ChaNGa-Benchmarks

### ChaNGa dwf1.6144 Param File (50M particles)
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

### ChaNGa lambb Param File (80M particles)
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
dTheta = .6
bComove = 1
bPeriodic = 1
nReplicas = 1
dPeriod = 1.0
achInFile = /gpfs/alpine/proj-shared/csc357/changa/lambb.00500
achOutName = /gpfs/alpine/proj-shared/csc357/changa/lambb.bench
iLogInterval = 1
```

### ParaTreeT Batch Script
2 processes per node with SMT-2 seems to work best

#### PAMILRTS
```
#!/bin/bash
#BSUB -W 0:20
#BSUB -nnodes 16
#BSUB -P csc357
#BSUB -J paratreet-pami-n16
#BSUB -o paratreet-pami-n16.%J
#BSUB -alloc_flags "smt4"

n_nodes=16
n_procs=$(($n_nodes * 2))

set -x
cd $HOME/work/paratreet/examples

date

# SMT-2
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity.pami -f /gpfs/alpine/proj-shared/csc357/changa/lambb.00500 -i 10 -t bin -d sfc +ppn 42 +pemap L0-83:2 +no_isomalloc_sync

date
```

#### UCX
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
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./Gravity.ucx -f /gpfs/alpine/proj-shared/csc357/changa/lambb.00500 -i 10 -t bin -d sfc +ppn 40 +pemap L4-83:2 +commap L0

date
```

### ChaNGa Batch Script
2 processes per node with SMT-2 seems to work best

#### PAMILRTS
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

#### UCX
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
jsrun -n$n_procs -a1 -c21 -K1 -r2 ./ChaNGa.ucx /gpfs/alpine/proj-shared/csc357/changa/lambb.param +ppn 40 +pemap L4-83:2 +commap L0 +balancer DummyLB

date
```