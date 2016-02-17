bash script for slurm and VASP to be put in a file called `do`, for instance:


```bash
#!/bin/bash
#SBATCH --job-name=test-v2
#SBATCH --mail-type=ALL
#SBATCH --mail-user=maximilien.levesque@ens.fr
#SBATCH --time=100000:00:00
#SBATCH --ntasks=4

# Gamma-only version  ie personalhpc machines :
EXE=/data/VASP/vasp-v5.3.5_gpo-openmpi
# General version (presently commented out)
#EXE=/data/VASP/vasp-v5.3.5-openmpi

# Please do not remove the following line: it is necessary for the time begin
export PATH=/home/seitsonen/src/target/prl/openmpi/openmpi-1.8.4/bin:${PATH}
mpirun --bind-to none ${EXE}

# Please do not use this currently
#mpirun                ./a.out
```

To be submitted with `sbatch do`