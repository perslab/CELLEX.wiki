# Overview

# Input
CELLEX accepts (unnormalized) UMI counts as input.

By default, the data will be normalized using "log common transcript count"-normalization.

If the data input has already been normalized, then run CELLEX with `cellex.ESObject(df=data, annotation=metadata, normalize=False, verbose=True)`.

# Workflow
The default workflow for CELLEX:
![image](https://user-images.githubusercontent.com/5487016/72679409-256fe780-3aaf-11ea-8c07-d5100a182c16.png)
