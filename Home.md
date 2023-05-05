# Meneco_validation
Pipeline to run Meneco gapfilling tool and validate reactions proposed.

The pipeline will make 3 different validations to give biological sens of adding
reactions proposed by the Gap-Filling tool Meneco. 

1. The **Blastp** step will check with Blastp against the species proteome and optionally 
with an additional Tblastn against the species genome if protein sequences associated
with reactions lead to a blast hit.
2. The **Holobiont** step will check from holobiont networks if the reaction is found
in at least 1 network. It can make the hypothesis of a potential metabolic complementarity 
of the species and its holobiont to produce a target metabolite.
3. The **AuCoMe** step will check in networks of close related species by phylogeny 
if the reactions are found in at least 1 network. It can make the hypothesis of a reaction
that can be associated with this group of species and that should juste be messed in the
species genome annotation.
4. The **Fill** step will only add reactions left to complete the Gap-Filling.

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


- Coned packages required :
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
meneval --holobiont
```
```commandline
meneval --aucome --group=group
```
```commandline
meneval --fill
```
```commandline
meneval --workflow
```
