# Overview

# Input
CELLEX accepts (unnormalized) UMI counts as input.

By default, the data will be normalized using "log common transcript count"-normalization.

If the data input has already been normalized, then run CELLEX with `cellex.ESObject(df=data, annotation=metadata, normalize=False, verbose=True)`.