When performing actions, you can select the used extensions in Windows -> Preferences -> BUT4Reuse

# Block creation

## Interdependent Elements (Intersections among artefacts)
This is the default implementation. Based on: Tewfik Ziadi, Luz Frias, Marcos Aurélio Almeida da Silva and Mikal Ziane. Feature Identification from the Source Code of Product Variants. The European Conference on Software Maintenance and Reengineering, IEEE/CSMR 2012.

All the blocks are disjoint among them. They are ordered by the number of artefacts that contains each block. This way Block 0 uses to be the common (or the most common) set of Elements found in the artefacts while the last blocks uses to be the Elements that are specific for some artefact.

## Similar Elements
Each Element is a Block. This is the lowest level of granularity for the blocks.

## Formal Concepts
This is an implementation based on Formal Concept Analysis. After formal concepts calculation, the concepts are sorted by their frequency in the artefacts.

## Interdependent Elements and structural splitting
Not open sourced yet, ask but4reuse@gmail.com

# Feature location

## Strict Feature-specific location (SFS)
A feature is located in a block when the block always appears in the artefacts that implements this feature, and it never appears in any artefact that does not implement this feature.

## SFS and shared term

## SFS and term frequency

## SFS and tf-idf

## Feature-specific heuristic
A feature is located in a block when the block always appears in the artefacts that implements this feature.

## Non conservative Feature-specific heuristic 
It is the Feature-specific heuristic with a post-processing. We use the information from constraints discovery and for each feature, we remove the blocks that are required from other blocks of this feature.

## Word Clouds feature location (Information retrieval)
Not open sourced yet, ask but4reuse@gmail.com

## Latent Semantic Indexing (beta) (Information retrieval)

## Relational Contexts, Formal Concept Analysis-based feature location (beta)



# Constraints discovery

## Structural binary relations constraints
It check Requires and Excludes constraints for each combination of two blocks. Explained at [SPLC2015](SPLC2015).

## Apriori association rules
Association rule learning based on the presence of the blocks in the artefacts.

## Concept lattices
Analysis of concept lattices from formal concept analysis to discover requires and excludes constraints.

# Visualisation
## Metrics
Information about the artefacts, the blocks and the features. Includes computation time information for the different algorithms.

## Constraints textual visualisation
The identified constraints and the reasons.

## Graphs visualisations of Blocks and Elements
Creates graphXML files to show Element dependencies and Block constraints. The graphs are created in a graphVisualisations folder in the artefactmodel path.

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