# Metacontextify use cases

This repository accompanies the metacontextify repository. It contains example code on how Metacontextify can be used in biologically relevant contexts. Additionally, it also contains the notebook with the code to benchmark the time needed to run the code and to validate the quality of the results.

## Directory structure 

1. antifreeze: this is one use case as discussed in the paper. A MGnify similarity search against their protein database is performed for the ice-binding like protein family. The results are downloaded as JSON file and used as input for Metacontextify. The relation between the prevalance of matched proteins and environmental temperature is investigated.
2. cold-shock: this is one use case as discussed in the paper. A MGnify similarity search against their protein database is performed for cold-shock domain. The results are downloaded as JSON file and used as input for Metacontextify. The relation between the prevalance of these domains and environmental temperature is investigated.
3. external-curation: Investigates whether ELIXIR's Contextual Data ClearingHouse or Europe's PMC Annotations API can provide environmental information currently missing in the ENA and MGnify APIs.
4. mgnify: precomputation and analysis for MGnify Protein and MGnify Genomes
    - precompute_mgnify_protein.ipynb: precomputation for representative marine proteins in MGnify Protein
    - genomes.ipynb: precomputation of representative marine prokaryote genomes in MGnify Genomes + analysis of cold-shock and antifreeze counts relating to genomes
5. planetary-microbiome: this directory contains a reproduction of an analysis performed by Kim et al. in “Planetary microbiome structure and generlist-driven gene flow across disparate habitats” (2026). In this paper, a different source of Earth observation data is used. We check if we get similar results for the ranking of importance of environmental properties on community structure. 
6. timing: contains the notebook with the code to benchmark the time needed to run the code.
7. validation: Metacontextify output is verified against metadata.
    - validation.ipynb: validation as discussed in the paper
    - validation_based_on_case.ipynb: originally, validation was based on the combination of hits from the use case. However, since this was not necessarily representative for the samples in MGnify, this analysis was not included in the paper. 
8. fig: contains some of the figures generated for the supplementary materials of the paper.

## Python environment

The notebooks were executed in a python environment with python 3.10, jupyterlab, matplotlib, seaborn and scikit-learn.

## Links

- Permanent archive of this repo: [Zenodo](https://doi.org/10.5281/zenodo.19223756)
- Metacontextify package: [Metacontextify Github](https://github.com/MaartenLangen/metacontextify), [pypi package](https://pypi.org/project/metacontextify/), [bioconda package](https://anaconda.org/channels/bioconda/packages/metacontextify/overview), [Zenodo archive](https://doi.org/10.5281/zenodo.19130463)

A reference to the paper will be added once it is accepted and published. The code and data in this repository are made available under an MIT license. 