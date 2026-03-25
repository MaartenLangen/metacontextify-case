# Metacontextify use cases

This repository accompanies the metacontextify repository [https://github.com/MaartenLangen/metacontextify](https://github.com/MaartenLangen/metacontextify). It contains example code on how Metacontextify can be used in biologically relevant contexts. Additionally, it also contains the notebook with the code to benchmark the time needed to run the code. It contains four directories:
1. cold-shock: this is the use case as discussed in the paper. A MGnify similarity search against their protein database is performed for cold-shock domain. The results are downloaded as JSON file and used as input for Metacontextify. The relation between the prevalance of these domains and environmental temperature is investigated.
2. planetary-microbiome: this directory contains a reproduction of an analysis performed by Kim et al. in “Planetary microbiome structure and generlist-driven gene flow across disparate habitats” (2026). We check if additional data also supports their ranking of importance of environmental properties on community structure. 
3. timing: contains the notebook with the code to benchmark the time needed to run the code.
4. fig: contains some of the figures generated for the supplementary materials of the paper.

A reference to the paper will be added once it is accepted and published. The code and data in this repository are made available under an MIT license. 
