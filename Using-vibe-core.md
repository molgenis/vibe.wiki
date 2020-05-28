# Using vibe-core
To use the vibe-core mechanics, several `*Runner` classes are available to make these functionalities more approachable. An explanation regarding input/output can be found below.



## PhenotypesRetrievalRunner

### Requires
- `Path hpoOntologyFile`  
Path to `hp.owl` file on local storage.
- `PhenotypesRetrieverFactory phenotypesRetrieverFactory`  
An enum constant that describes the `PhenotypesRetriever` child class to be used.  
Can be used as a factory by calling `static PhenotypesRetrieverFactory retrieve(String name)`.
- `Collection<Phenotype> phenotypes`  
A collection of phenotypes for which related phenotypes should be looked for in the `hp.owl` file.
- `Integer maxDistance`  
The maximum distance that should be used for the selected algorithm (defined through `phenotypesRetrieverFactory`).

### `call()` returns `PhenotypeNetworkCollection`
A `PhenotypeNetworkCollection` contains a `PhenotypeNetwork` for each individual phenotype that was given in the input. A `PhenotypeNetwork` consists of the phenotype used as a starting point and all found related phenotypes (within the defined maxDistance). For each phenotype the distance from the starting point (defined as "steps from one phenotype to another") is stored as well, where the initial phenotype is stored with a distance of 0.



## GeneDiseaseCollectionRetrievalRunner

### Requires
- `Path vibeTdb`  
The location of the vibe TDB on local storage.
- `Set<Phenotype> phenotypes`  
The phenotypes to find gene-disease associations for.  
**IMPORTANT:** These phenotypes are merged into 1 search-request. If results need to be retrieved on a per-phenotype basis, multiple GeneDiseaseCollectionRetrievalRunners are needed, each with a different phenotype as input.

### `call()` returns `GeneDiseaseCollection`
This stores all gene-disease associations with related information from the TDB. The `GeneDiseaseCollection` contains multiple `GeneDiseaseCombination` objects. These can be retrieved per-gene, per-disease or as a whole. These `GeneDiseaseCombination` objects contain the `Gene` and `Disease` objects, as well as other relevant combination information (such as scores or stored evidence). Finally, the `Gene` and `Disease` objects contain relevant information describing a Gene/Disease.