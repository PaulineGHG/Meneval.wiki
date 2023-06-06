# BLASTP STEP

```commandline
meneval --blastp
```

The **Blastp** step will check with Blastp against the species proteome and optionally 
with an additional Tblastn against the species genome if protein sequences associated
with reactions lead to a blast hit.

## Requirements

### Species sequences

- If the `<species>.faa` proteome is placed in `Input/Species_seq/` will run Blastp check.

- If the `<species>.fna` genome is placed in `Input/Species_seq/` will run an additional 
Tblastn check.

### MetaCyc DataBase associating UNIPROT sequences to reactions

To be able to access to UNIPROT sequences associated with most of MetaCyc reactions, the 
DataBase files must be the ones generated thanks to Padmet from MetaCyc PGDBs datas.

The command `padmet pgdb_to_padmet`
with the `--prot-ids70` will extract UNIPROT and PID ids linked to rxn from 
protein-seq-ids-reduced-70.dat MetaCyc file and create fasta file from 
protein-seq-ids-reduced-70.seq MetaCyc file. 

## Outputs

### Networks

The filled networks of this step are :
 
- `Output/Networks/PADMET/<num>_BLASTP.padmet`
- `Output/Networks/SBML/<num>_BLASTP.sbml`

### Results

The results, logs, and sequences are stored in :

- `Output/BlastP/` folder


## Functioning

**1. Meneco Run**

The Meneco run will propose a set of union of reaction permitting to fill the gap in the
species network.

The species network used will be the last network filled. (`<num-1>_<step_name>.sbml`)

**2. Get UNIPROT sequences linked to reactions**

Thanks to the 2 files  `<database>.padmet` and `proteins_seq_ids_reduced_70.fasta` will
get all UNIPROT and PID sequences linked to reactions proposed by Meneco.

**3. Blastp search**

Will make a Blastp of all protein sequences against the species proteome. The threshold
to keep the reaction is an `evalue=1e-10`

**4. Tblastn search (Optional : if species genome)**

If no Blastp hit is found in previous step, will make a Tblastn of all protein sequences 
against the species genome. The threshold to keep the reaction is an `evalue=1e-10`

**5. Network enrichment**

All the reactions that led to Blastp or Tblastn hit will be added to the network.

The protein or gene sequences of the species that led to the blast hit will be precised as
associated genes in the network.
