### Modules
You will need the `cmake` module to build Charm++ with `cmake`.
```
module load cmake
```

### Charm++ PAMILRTS Build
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
```
#!/bin/bash
#BSUB -W 2:00
#BSUB -nnodes 1
#BSUB -P csc357
#BSUB -J changa-pami-nohyp-r2-n1
#BSUB -o changa-pami-nohyp-r2-n1.%J
#BSUB -N

set -x

cd $HOME/work/changa

date

# With hyperthreading
#jsrun -n6 -a1 -c7 -K3 -r6 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 28 +pemap L0-83,88-171
#jsrun -n2 -a1 -c21 -K1 -r2 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 84 +pemap L0-83,88-171

# Without hyperthreading
#jsrun -n6 -a1 -c7 -K3 -r6 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 7 +pemap L0-83:4,88-171:4
jsrun -n2 -a1 -c21 -K1 -r2 ./ChaNGa -p 16384 /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.param +ppn 21 +pemap L0-83:4,88-171:4

date
```

### ParaTreeT Batch Script
```
#!/bin/bash
#BSUB -W 2:00
#BSUB -nnodes 1
#BSUB -P csc357
#BSUB -J paratreet-pami-nohyp-r2-n1
#BSUB -o paratreet-pami-nohyp-r2-n1.%J
#BSUB -N

set -x

cd $HOME/work/paratreet/examples

date

# With hyperthreading
#jsrun -n6 -a1 -c7 -K3 -r6 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 28 +pemap L0-83,88-171
#jsrun -n2 -a1 -c21 -K1 -r2 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 84 +pemap L0-83,88-171

# Without hyperthreading
#jsrun -n6 -a1 -c7 -K3 -r6 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 7 +pemap L0-83:4,88-171:4
jsrun -n2 -a1 -c21 -K1 -r2 ./Gravity -f /gpfs/alpine/proj-shared/csc357/changa/dwf1.6144.01472 -i 10 -t bin -d sfc -a +ppn 21 +pemap L0-83:4,88-171:4

date
```