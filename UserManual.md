## Basics
### BUT4Reuse perspective
The BUT4Reuse perspective in the Eclipse IDE will allow you quick access to BUT4Reuse views and wizards. It is not mandatory to have it active but it can easy your work. To activate it:

Window -> Open perspective -> Other... -> BUT4Reuse

![](https://dl.dropboxusercontent.com/u/9351006/usermanual/perspective.png)

### BUT4Reuse preferences
These preferences allow you to select the algorithms that you will want to use as well as their configuration.
Window -> Preferences -> BUT4Reuse

### Create a Project
BUT4Reuse does not require any special project nature. Just create a general project.

File -> New... -> Other... -> General -> Project.

If the BUT4Reuse perspective is active you can access the creation wizard directly

![](https://dl.dropboxusercontent.com/u/9351006/usermanual/new.png)

### Create an ArtefactModel
File -> New... -> Other... -> BUT4Reuse -> ArtefactModel.

![](https://dl.dropboxusercontent.com/u/9351006/usermanual/new.png)

Right click the ArtefactModel -> New child... to add Artefacts. Right click in the editor -> Show properties view, to show and modify properties.

### Adding artefacts to the ArtefactModel
Artefacts can be manually added or they can be dropped directly in the ArtefactModel editor. You also have the Window -> Show view -> Other -> Input Drop view to drop the artefact variants. For example, select the files or folder from the Eclipse navigator or from your desktop and drop them in the editor. This way, the URIs of the artefacts will be automatically set.

Currently supported protocols are _file, platform, http_ and _https_.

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

### Configure constraints discovery
Window -> Preferences -> BUT4Reuse -> Constraints discovery. Select the constraints discovery approaches to be used. This will be launched as part of feature identification or location.

### Pre-select adapters for an ArtefactModel
The artefact model has a property called Adapters. Add the id of an adapter or a comma separated list of adapter ids. Check the ids at [the available adapters list](Adapters).

### Construct a Block or a set of Blocks together
In the Visualiser Menu view, select one Block (or a set), then click in the Construct action in the same view and introduce an output URI. The default URI that appears is _platform:/resource/projectName/_ where you will have to replace _projectName_ with the name of an existing project in your Eclipse. To create a project, click on File -> New -> Other -> General -> Project. You can also introduce an absolute path as a default URI using the _file_ protocol. For example, in Windows, _file:/C:/myOutputFolder/_.

### Construct a set of Blocks separately
In the Visualiser Menu view, select a set of Blocks, then click in the Construct Separately action in the same view and introduce an output URI. The Blocks will be constructed in separated folders. Each folder will have the corresponding Block name.

### Reconstruct all artefacts
In the Visualiser view (Window -> Show view -> Other... -> Visualiser -> Visualiser) there is a button to automatically reconstruct all the artefacts based on the information of the blocks. It can be used to check if the reconstruction corresponds to the original artefacts.

### Change similarity thresholds
Window -> Preferences -> BUT4Reuse -> Similarity

### Selecting Block identification algorithm
Window -> Preferences -> BUT4Reuse -> Block identification

### Selecting Constraints discovery algorithms
Window -> Preferences -> BUT4Reuse -> Constraints discovery

### Selecting Feature location algorithm
Window -> Preferences -> BUT4Reuse -> Feature location

### Selecting the active visualisations
Window -> Preferences -> BUT4Reuse -> Visualisations. Non selected visualisations will not be shown nor updated.

### Adapt the artefacts from the Artefact model concurrently
Window -> Preferences -> BUT4Reuse -> Adapters, and then check the Adapt concurrently option. It is highly discouraged for the filestructure and eclipse adapters, there is some problem with the access to the file-system. But no problem was found for other adapters.

### Visualising with the Visualiser
The Visualiser is one of the visualisation paradigms in BUT4Reuse. To show them first, make sure that they are visible. Window -> Show view -> Other... -> Visualiser -> Visualiser and Visualiser Menu. After this, in
Window -> Preferences -> Visualiser you can select your visualisation.

### Change Block name
Select the block or the blocks in the Visualiser Menu (Window -> Show view -> Other... -> Visualiser -> Visualiser Menu) and then click on the Show Elements action (Magnifier icon). There is a text box to change the block name. After this all the visualisations will be updated automatically.

### Merge Blocks
Select the blocks in the Visualiser Menu (Window -> Show view -> Other... -> Visualiser -> Visualiser Menu) and then click on the Merge Selected Blocks action. After this all the visualisations will be updated automatically.

### Graph visualisation
After launching feature identification or location, a graphml file is created in the folder of the artefactmodel. This graph format can be opened for example with http://gephi.github.io/. The graph nodes are the elements and the edges are the dependencies. Both nodes and edges have labels and properties to ease filtering and selecting.

### Feature model synthesis
In the Visualiser Menu (Window -> Show view -> Other... -> Visualiser -> Visualiser Menu) and then click on the Create Feature model action (the tree). Select the output folder and a feature model will be created for each of the registered feature model synthesis algorithms.

### Serialize Analysis Model (AdaptedModel)
This model is the one that is internally managed by the tool. It can be serialized but for the moment is only for tool debugging purposes. In the Visualiser Menu (Window -> Show view -> Other... -> Visualiser -> Visualiser Menu) and then click on the Serialize Analysis model button. Select the output folder for a new adaptedmodel file.

### CVL Extractor
See the [CVL Extractor tutorial](CVLExtractorTutorial).

### Feature list Preprocessing
Right click the FeatureList model element from an existing feature list. Then select FeatureList Preprocessing. A window will allow you to perform the automatic generation of Feature negations or 2-wise or 3-wise feature interactions.