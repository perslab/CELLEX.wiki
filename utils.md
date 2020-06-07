### `utils.mapping`
CELLEX includes a handful of functions for mapping DataFrame index from one gene nomenclature format to another. For this purpose, we needed a set of _maps_, e.g. containing the mapping from a human gene name to the corresponding Ensembl gene ID. The documentation and script used for generating the maps were added in [this](https://github.com/perslab/CELLEX/commit/80a34d205f384d891891bd4ec985ad631aa8bd0d) commit.

##### Genome builds
CELLEX gene ID and gene ortholog mapping do not have to be specific to one genome build (e.g. GRCh37 or GRCh38), as long as the mapping covers as many genes as possible of the CELLECT gene universe. E.g. mapping ENSG to HGNC is not really dependent on the genome build.


