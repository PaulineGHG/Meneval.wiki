# Files Required

Different files are required or optional depending on which steps of the 
tool will be running.


Files that must be placed in the correct folders after `meneval --init` command esxecution.

### Overview of folders architecture

```
|- Input
    |- AuCoMe
        |- reactions.tsv            OPTIONAL (AuCoMe)
        |- group_template.tsv       OPTIONAL (Group specification in AuCoMe)
    |- DataBase
        |- <database>.padmet        REQUIRED
        |- <prot70>.fasta           REQUIRED
    |- Holobiont
        |- reactions.tsv            OPTIONAL (Holobiont)
    |- Networks
        |- <species>.padmet         REQUIRED
    |- Seeds
        |- seeds.tsv                REQUIRED
        |- artefacts.tsv            REQUIRED
    |- Species_seq
        |- <species>.faa            OPTIONAL (Blastp)
        |- <species>.fna            OPTIONAL (Blastp + Tblastn) 
    |- Targets
        |- targets.tsv              REQUIRED
```

## REQUIRED

### Networks

- A `<species>.padmet` network at padmet format with the `.pademt` extension.
  - Stored in `Input/Networks/` folder
  - Example of such a file here : [species.padmet](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/Networks/CFT073.padmet) 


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


### Holobiont

**If Holobiont step :** 
- The `reactions.tsv` file comparing holobiont padmet networks desired.
  - Stored in `Input/Holobiont/` folder

This file compare all the reactions present in different networks.
It can be obtained by running the command :

```commandline
padmet compare_padmet --padmet=IN_DIR --output=OUT_DIR --padmetRef=DATABASE.padmet -v
```

The `IN_DIR` filled by all the padmet networks of the desired holobiont species. 

### AuCoMe

**If AuCoMe step :**
- The `reactions.tsv` file obtained with `padmet compare_padmet` script on all species related to the studied species. Can be obtained from the same run of the studied species or not. Ideally should be species with a close taxonomy to the studied species.
  - Stored in `Input/AuCoMe/` folder
  - Example of such a file here : [reactions.tsv](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/AuCoMe/reactions.tsv)

**If group specification for AuCoMe step :**
- The `group_template.tsv` file from `aucome analysis` step specifying which species correspond to which group of species (ex : taxonomic group)
  - Stored in `Input/AuCoMe/` folder
  - Example of such a file here : [group_template.tsv](https://github.com/PaulineGHG/Meneval/blob/main/tests/Final_run/Input/AuCoMe/group_template.tsv)


