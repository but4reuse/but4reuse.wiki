When performing actions, you can select the used extensions in Windows -> Preferences -> BUT4Reuse

# Block creation

## Interdependent Elements (Intersections among artefacts)
This is the default implementation. Based on: Tewfik Ziadi, Luz Frias, Marcos Aurélio Almeida da Silva and Mikal Ziane. Feature Identification from the Source Code of Product Variants. The European Conference on Software Maintenance and Reengineering, IEEE/CSMR 2012.

All the blocks are disjoint among them. They are ordered by the number of artefacts that contains each block. This way Block 0 uses to be the common (or the most common) set of Elements found in the artefacts while the last blocks uses to be the Elements that are specific for some artefact.

## Formal Concepts
This is an implementation based on Formal Concept Analysis. Each concept identified in the set of artefacts will be a Block. After formal concepts calculation, the concepts are sorted by their frequency in the artefacts.

## Similar Elements
Each Element is a Block. This is the lowest level of granularity for the blocks.




# Feature location

## Strict Feature-specific location (SFS)
A feature is located in a block when the block always appears in the artefacts that implements this feature, and it never appears in any artefact that does not implement this feature.

## SFS and shared term
We apply SFS and then, for each association between feature and block, we keep, for this feature, only the elements of the block that have at least one term shared with the feature.

## SFS and term frequency
We apply SFS and then all the features assigned to a block compete for the block elements. For each element, the feature with highest term frequency for this element will get it.

## SFS and tf-idf
We apply SFS and then all the features assigned to a block compete for the block elements. We calculate the tf-idf of the features and then, for each element, the feature with highest tf-idf for this element will get it.

## Feature-specific heuristic
A feature is located in a block when the block always appears in the artefacts that implements this feature.

## Non conservative Feature-specific heuristic 
It is the Feature-specific heuristic with a post-processing. We use the information from constraints discovery and for each feature, we remove the blocks that are required from other blocks of this feature.

## Latent Semantic Indexing (beta) (Information retrieval)
This tries to associate feature names and descriptions with the terms that appears in the elements of the Blocks. In preferences you can select the number of used terms, or the percentage of terms.

# Constraints discovery

## Structural binary relations constraints
It check Requires and Excludes constraints for each combination of two blocks.

## Apriori association rules
Association rule learning based on the presence of the blocks in the artefacts. A folder named dataMining is created.

## Formal Concept Analysis, Concept lattices
Analysis of concept lattices from formal concept analysis to discover requires and excludes constraints.

# Visualisation
## Metrics
Information about the artefacts, the blocks and the features. Includes computation time information for the different algorithms.

## Constraints textual visualisation
The identified constraints and the reasons.

## Graphs visualisations of Elements
Creates graphXML files to show all the Elements and their dependencies. Each element contains information about the blocks and artefacts. The graph is created in a graphVisualisations folder in the artefactmodel path.

## Graphs visualisations of Blocks
Creates graphXML files to show all the Blocks and the identified constraints between them. The graph is created in a graphVisualisations folder in the artefactmodel path.

## Visualiser: Block Elements on Artefacts
Each bar is an artefact and the stripes are the Elements ordered as returned by the adapter.

## Visualiser: Blocks on Artefacts
Each bar is an artefact and the stripes are the Elements grouped by Block.

## Visualiser: Features on Blocks
## Visualiser: Blocks on Features
## Feature-specific heuristic HeatMap
Showing feature location results and the numbers correspond to the percentage of the artefacts that have this block and implement this feature.

## Graph visualisation of Artefacts similarity
A graph where each node is an artefact and the edges have the weight of the similarity (0 to 1] of each pair of artefacts. For a given pair, no edge exists if the similarity is 0. In the current implementation the similarity is calculated as 1 - (the cardinality of the union of the elements of the two artefacts minus the cardinality of the intersection, divided by the number of elements of both artefacts). The graphXML file is created in a graphVisualisations folder in the artefactmodel path. Select Undirected graph when opening it with Gephi. Then you can select Force Atlas 2 layout and increase the edge weight influence. You can also change the size of the nodes by applying Ranking using the Elements attribute. Another graph is created using a weight for the edges calculated ignoring the elements that are common for all the variants.

## Word Clouds
Word clouds of the variants and the blocks for feature naming.

## Formal Concepts Analysis visualisations
Visualisation of the formal contexts (dot file to be opened with GraphViz).