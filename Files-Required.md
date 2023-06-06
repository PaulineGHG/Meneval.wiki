# Files Required

Different files are required or optional depending on which steps of the 
tool will be running.


Files that must be placed in the correct folders after `meneval --init` command esxecution.

### Overview of folders architecture

```
|- Input
    |- DataBase
        |- <database>.padmet            REQUIRED
        |- <prot70>.fasta               REQUIRED
    |- Enrichment
        |- <G1_name>                    OPTIONAL (Enrichment = G1_name)
            |- reactions.tsv            OPTIONAL (Enrichment = G1_name) \
            OR                                                           |
            |- <G1_species1>.padmet     OPTIONAL (Enrichment = G1_name)  | At least 1
            |- <G1_species2>.padmet     OPTIONAL (Enrichment = G1_name)  | of the 3
            |- ...                                                       | options
            OR                                                           | REQUIRED for
            |- <G1_species1>.sbml       OPTIONAL (Enrichment = G1_name)  | <G1_name>
            |- <G1_species2>.sbml       OPTIONAL (Enrichment = G1_name)  |
            |- ...                                                      /
        |- <G2_name>                    OPTIONAL (Enrichment = G2_name)
            ....
    |- Networks
        |- <species>.padmet             REQUIRED \  At least 1 of 
        OR                                        | the 2 options
        |- <species>.sbml               REQUIRED /  REQUIRED
    |- Seeds
        |- seeds.tsv                    REQUIRED
        |- artefacts.tsv                REQUIRED
    |- Species_seq
        |- <species>.faa                OPTIONAL (Blastp)
        |- <species>.fna                OPTIONAL (Blastp + Tblastn) 
    |- Targets
        |- targets.tsv                  REQUIRED
```

## REQUIRED

### Networks

- A `<species>.padmet` network at PADMET format with the `.pademt` extension.
  - Stored in `Input/Networks/` folder
  - Example of such a file here : 
[species.padmet](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Networks/CFT073.padmet) 

OR

- A `<species>.sbml` network at SBML format with the `.sbml` extension.
  - Stored in `Input/Networks/` folder
  - Example of such a file here : 
[species.sbml](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Networks/CFT073.sbml) 

### Seeds

- A `seeds.tsv` file (1 column) listing all the MetaCyc IDs of the seeds compounds.
  - Stored in `Input/Seeds/` folder
  - Example of such a file here : [seeds.tsv](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Seeds/seeds.tsv) 

Overview : 

| SULFATE |
| ------- |
| CL-     |
| NITRATE |
| ...     |


- An `artefacts.tsv` file (1 column) listing all the MetaCyc IDs of the artefacts compounds.
  - Stored in `Input/Seeds/` folder
  - Example of such a file here : [artefacts.tsv](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Seeds/artefacts.tsv) 

Overview : 

| ATP   |
|-------|
| ADP   |
| NADP  |
| ...   |


### Targets


- A `targets.tsv` file (2 columns) listing all the MetaCyc IDs of the targets compounds and their quantity.
  - Stored in `Input/Targets/` folder
  - Example of such a file here : [targets.tsv](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Targets/targets.tsv) 

Overview : 

| 1.123 | L-ALPHA-ALANINE |
|-------|-----------------|
| 2.234 | ARG             |
| 3.345 | ASN             |
| ...   | ...             |


### DataBase

- A `<database>.padmet` database padmet file with the `.padmet` extension.
  - Stored in `Input/DataBase/` folder
  - Example of such a file here : [database.padmet](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/DataBase/metacyc_26.0_prot70.padmet) 

- A `<prot70>.fasta` fasta file of UNIPROT sequences with `.fasta` extension.
  - Stored in `Input/DataBase/` folder
  - Example of such a file here : [prot70.fasta](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/DataBase/proteins_seq_ids_reduced_70.fasta) 

The files are obtained running :
```commandline
padmet pgdb_to_padmet --pgdb=DIR_METACYC_PGDB --output=DATABASE.padmet 
--version=METACYC_VERSION --db=MetaCyc --prot-ids70 -v
``` 

This command will create the 2 files :

- `<database>.padmet`
- `proteins_seq_ids_reduced_70.fasta`

The Example files linked above are the ones obtained from version 26.0 of MetaCyc. 
They are complete so can be downloaded to be used for Meneval runs.

## OPTIONAL

### Species Sequences

**If Blastp step :** 
- The `<species>.faa` species proteome file with `.faa` extension.
  - Stored in `Input/Species_seq/` folder
  - Example of such a file here : [species.faa](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Species_seq/CFT073.faa) 

**If Tblastn check in Blastp step :**
- The `<species>.fna` species genome file with `.fna` extension.
  - Stored in `Input/Species_seq/` folder
  - Example of such a file here : [species.fna](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Species_seq/CFT073.fna) 


### Enrichment

**If Enrichment step :** 

#### Folders required

For each group of species wanted to be used in **Enrichment** step, a dedicated folder must be
created in `Input/Enrichment/` folder.

Per example, if we want to do the step for 3 groups : `Group1`, `Group2` and `Group3`
These following folders has to be created :

```
|- Input
    |-Enrichment
        |- Group1
        |- Group2
        |- Group3
```

#### Files required

For each group folder, 3 possible options of input files have to be placed :

1. **SBML Networks**

For this 1st option, SBML format Networks with `.sbml` extension must be placed in each
group folder.

Example :

```
|- Input
    |-Enrichment
        |- Group1
            |- <G1_species1>.sbml
            |- <G1_species2>.sbml
            |- <G1_species3>.sbml
        |- Group2
            |- <G2_species1>.sbml
            |- <G2_species2>.sbml
        |- Group3
            |- <G3_species1>.sbml
            |- <G3_species2>.sbml
            |- <G3_species3>.sbml
            |- <G3_species4>.sbml
```

*(The SBML networks can also be placed in a `SBML` sub-folder in each group folder.
But they will be placed in a such folder anyway during `check` step.)*

2. **PADMET Networks**

For this 2nd option, PADMET format Networks with `.padmet` extension must be placed in each
group folder.

Example :

```
|- Input
    |-Enrichment
        |- Group1
            |- <G1_species1>.padmet
            |- <G1_species2>.padmet
            |- <G1_species3>.padmet
        |- Group2
            |- <G2_species1>.padmet
            |- <G2_species2>.padmet
        |- Group3
            |- <G3_species1>.padmet
            |- <G3_species2>.padmet
            |- <G3_species3>.padmet
            |- <G3_species4>.padmet
```

*(The PADMET networks can also be placed in a `PADMET` sub-folder in each group folder.
But they will be placed in a such folder anyway during `check` step.)*

3. **TSV Reactions file**

For this 3rd option, `reactions.tsv` TSV files must be placed in each
group folder.

Example :

```
|- Input
    |-Enrichment
        |- Group1
            |- reactions.tsv
        |- Group2
            |- reactions.tsv
        |- Group3
            |- reactions.tsv
```

The `reactions.tsv` file compare padmet networks of each species of each group desired.

This file compare all the reactions present in different networks.
It can be obtained by running the command :

```commandline
padmet compare_padmet --padmet=IN_DIR --output=OUT_DIR --padmetRef=DATABASE.padmet -v
```

The `IN_DIR` filled by all the padmet networks of the desired group species. 
