# Overview
The _default_ workflow for CELLEX. Note that several of these steps can be modified in the CELLEX object function calls.
![image](https://user-images.githubusercontent.com/5487016/72679409-256fe780-3aaf-11ea-8c07-d5100a182c16.png)

# Input
CELLEX accepts (unnormalized) UMI counts as input. 

**Normalization**: By default, the data will be normalized using "log common transcript count"-normalization. If the data input has already been normalized, then run CELLEX with `cellex.ESObject(data=data, annotation=metadata, normalize=False, verbose=True)`.

The CELLEX expression specific metrics assume the expression input is positive (or zero), so (batch corrected) expression data containing negative values cannot be used.

We are currently beta-testing CELLEX on bulk RNA-seq data.

## ATAC-Seq
WIP: our experience using ATAC-Seq data with CELLEX.

## Parsing
WIP

# Normalization
WIP

# Filtering
WIP

# Compute ES weights
WIP

# Compute ESmu
WIP