# Enrichment Step

```commandline
meneval --enrich Group_name
```
## Requirements

### Networks comparisons

To run this step the file :

- `reactions.tsv` must have been created in `Input/Enrichment/Group_name/` folder, for 
each group.


## Outputs

### Networks

The filled networks of this step are :
 
- `Output/Networks/PADMET/<num>_Group_name_ENRICHMENT.padmet`
- `Output/Networks/SBML/<num>_Group_name_ENRICHMENT.sbml`

### Results

The results and logs are stored in :

- `Output/Enrichment/Group_name/` folder

## Functioning

**1. Meneco run**

The Meneco run will propose a set of union of reaction permitting to fill the gap in the
species network. 

The species network used will be the last network filled. (`<num-1>_<step_name>.sbml`)

**2. Holobiont reactions search**

Will search if reactions proposed by Meneco are found in at least 1 holobiont network.

**3. Network enrichment**

All the reactions that were found in holobiont networks will be added to the network.
