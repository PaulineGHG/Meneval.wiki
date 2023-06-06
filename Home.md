# Meneco_validation
Pipeline to run Meneco gapfilling tool and validate reactions proposed.

The pipeline will make 3 different validations to give biological sens of adding
reactions proposed by the Gap-Filling tool Meneco. 

1. The **Blastp** step will check with Blastp against the species proteome and optionally 
with an additional Tblastn against the species genome if protein sequences associated
with reactions lead to a blast hit.
2. The **Enrichment** step will check if reactions are found in a group of species given *(per 
example : close species in a phylogenetic sens, holobiont species, ...)*
3. The **Fill** step will only add reactions left to complete the Gap-Filling.

It can also be used for a unique Meneco run using only the `meneval --fill` step.

## Requirements

### Tools
- Must have ncbi-blast installed
  - with `/bin/blastp` 
  - with `/bin/tblastn`

### Python packages

- Pip packages required :
  - biopython>=1.80
  - Meneco>=2.0.2


- Cloned packages required :
  - aucomana : https://github.com/PaulineGHG/aucomana.git
  - padmet : https://github.com/AuReMe/padmet.git

## Installation

### NCBI-BLAST installation guide 

https://www.ncbi.nlm.nih.gov/books/NBK569861/

### Python packages

From this cloned repository :

```commandline
bash install_dependencies.sh
```

## Usages

```commandline
meneval --init
```
```commandline
meneval --check
```
```commandline
meneval --files
```
```commandline
meneval --blastp
```
```commandline
meneval --enrich Group
```
```commandline
meneval --fill
```
```commandline
meneval --workflow
```
