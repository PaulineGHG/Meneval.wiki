# AuCoMe Step

```commandline
meneval --aucome --group=group
```

## Requirements

### Networks comparisons

To run this step the file :

- `reactions.tsv` file must be placed in `Input/AuCoMe/` folder.
- `group_template.tsv` can be optionally placed in `Input/AuCoMe/` folder.


## Outputs

### Networks

The filled networks of this step are :
 
- `Output/Networks/PADMET/4_gapfilling_aucome.padmet`
- `Output/Networks/SBML/4_gapfilling_aucome.sbml`

### Results

The results and logs are stored in :

- `Output/AuCoMe/` folder

## Functioning

**1. Meneco run**

The Meneco run will propose a set of union of reaction permitting to fill the gap in the
species network. 

The species network used will be the last network filled. (`1_base` or `2_gapfilling_blastp` 
or `3_gapfilling_holobiont`)

**2. AuCoMe reactions search**

Will search if reactions proposed by Meneco are found in at least 1 other close related 
species network.

Ideally from AuCoMe run output.

**3. Network enrichment**

All the reactions that were found in close related species networks will be added to the network.
