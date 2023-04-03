##  Save Duration of jobs to file
In ordere to measure the duration of a command, one can use `time` (which will write to standard error by default?). If the duration should be saved to a file, one needs to catch the standard error output of (only) the `time` command and redirect it to a file, e.g. `times.dat`. With the following two examples I show how the code example must be changed in order to save its duration to a file and add headers:

**No time measurement:**
```
echo "Running RuRu IC"
singularity exec $CON make RuRu_200.0_IC -j10
wait
```

**Duration saved to times.dat**
```
echo "Running RuRu IC"
echo "\n Duration of the IC:" 2>> times.dat 1>&2
{ time singularity exec $CON make RuRu_200.0_IC -j10 2>>gen_${SLURM_JOB_ID}.err ; } 2>>times.dat
wait
```
Note that by using `>>` the output is just appended to the file while a `>` would overwrite it.