# Fill Step

```commandline
meneval --fill
```

## Requirements

No additional files required for this step.


## Outputs

### Networks

The filled networks of this step are :
 
- `Output/Networks/PADMET/5_gapfilling_final.padmet`
- `Output/Networks/SBML/5_gapfilling_final.sbml`

### Results

Summary of all Meneco runs will be created after this step : 

- `stat_list.tsv`
- `stat_nb.tsv`

## Functioning

**1. Meneco run**

The Meneco run will propose a set of union of reaction permitting to fill the gap in the
species network. 

The species network used will be the last network filled. (`1_base` or `2_gapfilling_blastp` 
or `3_gapfilling_holobiont` or `4_gapfilling_aucome.padmet`)

**2. AuCoMe reactions search**

Will just keep all the reactions left proposed by Meneco run.
If only this step is run, will be equivalent to a Meneco run without validation.

**3. Network enrichment**

All the reactions proposed by Meneco run will be added to the network.
