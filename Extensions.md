When performing actions, you can select the used extensions in Windows -> Preferences -> BUT4Reuse

# Block creation

## Interdependent Elements (Intersections among artefacts)
This is the default implementation. Based on: Tewfik Ziadi, Luz Frias, Marcos Aurélio Almeida da Silva and Mikal Ziane. Feature Identification from the Source Code of Product Variants. The European Conference on Software Maintenance and Reengineering, IEEE/CSMR 2012.

All the blocks are disjoint among them. They are ordered by the number of artefacts that contains each block. This way Block 0 uses to be the common (or the most common) set of Elements found in the artefacts while the last blocks uses to be the Elements that are specific for some artefact.

## Similar Elements
Each Element is a Block. This is the lowest level of granularity for the blocks.

## Formal Concepts
This is an implementation based on Formal Concept Analysis. The difference with Interdependent Elements is that the blocks are ordered by the number of artefacts that contains the block.

# Feature location

## Strict Feature-specific location
A feature is located in a block when the block always appears in the artefacts that implements this feature, and it never appears in any artefact that does not implement this feature.

## Feature-specific heuristic
A feature is located in a block when the block always appears in the artefacts that implements this feature.

## Non conservative Feature-specific heuristic 
It is the Feature-specific heuristic with a post-processing. We use the information from constraints discovery and for each feature, we remove the blocks that are required from other blocks of this feature.

# Constraints discovery

## Structural binary relations constraints
It check Requires and Excludes constraints for each combination of two blocks. Explained at [SPLC2015](SPLC2015).

## Apriori association rules

# Visualisation