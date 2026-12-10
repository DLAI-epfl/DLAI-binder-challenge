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

## Create the Json file

You can either create the json file by hand, recomended for the first runs. For larger batches:

# From ligandMPNN output:

```bash
python3 /shared/usefull_code/mpnn_to_af3.py /scratch/input -o /scratch/output --chains chain_number --seed seeds
```

Input file is a file that contains .fa files of ligandMPNN output that you want to fold with af3

`-o` is the output path where the json files will be outputed

``--seed`` is the seed argument on the json file, (see git for details)

``--chains`` is the chain numbers that you want to fold in the .fa file. aka

``
>1BC8, T=0.1, seed=111, num_res=93, num_ligand_res=93, use_ligand_context=True, ligand_cutoff_distance=8.0, batch_size=1, number_of_batches=1, model_path=./model_params/proteinmpnn_v_48_020.pt
MDSAITLWQFLLQLLQKPQNKHMICWTSNDGQFKLLQAEEVARLWGIRKNKPNMNYDKLSRALRYYYVKNIIKKVNGQKFVYKFVSYPEILNM
>1BC8, id=1, T=0.1, seed=111, overall_confidence=0.1011, ligand_confidence=0.1011, seq_rec=0.1505
KKKKKKKEEAEEEEEKKKKAKKKKKKKKKEEKEKKKKAEAEAKKEKEEKKKKKEKAKKEKKKAKKKKKKKKEEKEKKKKKEKKKKKKKEEEKK
>1BC8, id=2, T=0.1, seed=111, overall_confidence=0.1011, ligand_confidence=0.1011, seq_rec=0.1505
AAA
``
if your binder is AAA chain and you want to only fold the binder with MC-LR chain number should be 2. If you want to refold other chains give their numbers as well.

# From rfd4 results:

```bash
python3 /shared/usefull_code/rfd4_to_af3.py /scratch/input -o /scratch/output --chains chain_number --seed seeds
```
Same parameters as before, only difference being --chains take not a number but the chain id (e.g. A, B ..)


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