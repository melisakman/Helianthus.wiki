On the cluster we submit jobs through a slurm protocol that manages job queues. There are many examples in the shells folder that you can explore. The regular slurm script looks like this:

    #!/bin/bash 
    #SBATCH -D yourWorkingDirectory
    #SBATCH -J jobName
    #SBATCH --partition=vector
    #SBATCH --qos=vector_batch
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=6
    #SBATCH --mem=16000
    #SBATCH --time=16:00:00
    #SBATCH -o outDirectory/jobName.out
    #SBATCH -e outDirectory/jobName.err
    #SBATCH --mail-user=yourMailAddress
    #SBATCH --mail-type=All

    module load yourProgram 

    srun yourjob


