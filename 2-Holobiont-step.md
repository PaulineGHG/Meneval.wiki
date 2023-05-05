# Holobiont Step

```commandline
meneval --holobiont
```
## Requirements

### Networks comparisons

To run this step the file :

- `reactions.tsv` must be placed in `Input/Holobiont/` folder.


## Outputs

### Networks

The filled networks of this step are :
 
- `Output/Networks/PADMET/3_gapfilling_holobiont.padmet`
- `Output/Networks/SBML/3_gapfilling_holobiont.sbml`

### Results

The results and logs are stored in :

- `Output/Holobiont/` folder

## Functioning

**1. Meneco run**

The Meneco run will propose a set of union of reaction permitting to fill the gap in the
species network. 

The species network used will be the last network filled. (`1_base` or `2_gapfilling_blastp`)

**2. Holobiont reactions search**

Will search if reactions proposed by Meneco are found in at least 1 holobiont network.

**3. Network enrichment**

All the reactions that were found in holobiont networks will be added to the network.

