## Basics
### BUT4Reuse perspective
Window -> Open perspective -> Other... -> BUT4Reuse

### BUT4Reuse preferences
Window -> Preferences -> BUT4Reuse

### Create an ArtefactModel
File -> New... -> Other... -> BUT4Reuse -> ArtefactModel. Right click the ArtefactModel -> New child... to add Artefacts. Right click in the editor -> Show properties view, to show and modify properties.

### Adding artefacts to the ArtefactModel
Artefacts can be manually added or they can be dropped directly in the editor. For example, select the files or folder from the Eclipse navigator or from your desktop and drop them in the editor. This way, the URIs of the artefacts will be automatically set.

### Create a FeatureList
File -> New... -> Other... -> BUT4Reuse -> FeatureList. Right click the FeatureList -> New child... to add Features. Right click in the editor -> Show properties view, to show and modify properties.

### Defining the Artefacts that implements a Feature
To be able to reference artefacts from the features, right click in the editor -> Load Resource... and select the ArtefactModel. Now, it is possible to select the artefacts in the implementedIn property of the features.

## BUT4Reuse operations
### Identifying commonality and variability
See Launch feature identification

### Launch feature identification
Open the ArtefactModel editor and right click the ArtefactModel element -> Feature identification

### Launch feature location
Open the FeatureList editor and right click the FeatureList element -> Feature location

### Launch constraints discovery
Window -> Show view -> Others -> BUT4Reuse -> Constraints discovery. Then click on the action of this view.

### Change similarity thresholds
Window -> Preferences -> BUT4Reuse -> Similarity

### Selecting Block identification algorithm
Window -> Preferences -> BUT4Reuse -> Block identification