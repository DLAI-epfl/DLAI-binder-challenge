## Generate Scaffolds with AF3

This step runs AF3 cofold of a random binder from APP (placeholder) and MC-LR (you can use in your futher work) example to confirm the container, weights, and storage mounts all work.

### Submit the job

```bash
runai submit JOB_NAME \
   -i registry.rcp.epfl.ch/proteindesign-containers/af3:2026.1 \
  --interactive --attach --node-pools  a100-40g -g 1 \
 --existing-pvc claimname=make-dlai-scratch-g{},path=/scratch \
  --existing-pvc claimname=make-dlai-shared-ro,path=/shared \


```
> Be careful not to overload the a100s: if a group has 0 a100s and other groups have 3 in use, one of the 3 will get cancelled. We have 35 a100s for ~20 groups.


### Inside the container

```bash
python /opt/alphafold3/run_alphafold.py  \
    --json_path=/shared/examples/af3-examples/af3_test.json \
    --model_dir=/shared/weights/af3_weights \
    --output_dir=/scratch/out/dir \
    --jax_compilation_cache_dir=/scratch/af3_jax_cache \
    --norun_data_pipeline


exit
```
> Change the json path with your own json.

> The example json can be used in your designs by only changing the binder sequence, MC-LR is already in the json

>For detailed explanation of each parameter please check:
>for inputs: https://github.com/google-deepmind/alphafold3/blob/main/docs/input.md 
>for outputs: https://github.com/google-deepmind/alphafold3/blob/main/docs/output.md

>MC-LR from https://pubchem.ncbi.nlm.nih.gov/compound/Microcystin-lr#section=InChI