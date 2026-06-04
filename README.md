# Metacontextify use cases


This repository accompanies the metacontextify repository. It contains example code on how Metacontextify can be used in biologically relevant contexts. Additionally, it also contains the notebook with the code to benchmark the time needed to run the code and to validate the quality of the results. It contains six directories:
1. antifreeze: this is one use case as discussed in the paper. A MGnify similarity search against their protein database is performed for the ice-binding like protein family. The results are downloaded as JSON file and used as input for Metacontextify. The relation between the prevalance of matched proteins and environmental temperature is investigated.
2. cold-shock: this is one use case as discussed in the paper. A MGnify similarity search against their protein database is performed for cold-shock domain. The results are downloaded as JSON file and used as input for Metacontextify. The relation between the prevalance of these domains and environmental temperature is investigated.
3. planetary-microbiome: this directory contains a reproduction of an analysis performed by Kim et al. in “Planetary microbiome structure and generlist-driven gene flow across disparate habitats” (2026). In this paper, a different source of Earth observation data is used. We check if we get similar results for the ranking of importance of environmental properties on community structure. 
4. timing: contains the notebook with the code to benchmark the time needed to run the code.
5. validation: the matched proteins from the antifreeze and cold-chock case are combined to check the correspondance between metadata properties and properties retrieved from Copernicus.
6. fig: contains some of the figures generated for the supplementary materials of the paper.

A reference to the paper will be added once it is accepted and published. The code and data in this repository are made available under an MIT license. 
