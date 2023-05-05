# Workflow

```commandline
meneval --workflow
```

The workflow command will execute all this step depending on which files are given as input :

- `meneval --check`
- `meneval --files`
- `meneval --blastp`
- `meneval --holobiont`
- `meneval --aucome`
- `meneval --fill`

### Preparation
The `meneval --init` must be run before executing the workflow command to allow referring all
the input files required.

A `meneval --check` is advised to use before running the workflow to be sure that all the 
desired step will be run.