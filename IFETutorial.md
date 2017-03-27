# In-Flight Entertainment System
Capella is a systems-engineering modeling tool. Check out more at the [Capella website](http://polarsys.org/capella/). In their website, in the getting started section, an example dealing with an In-Flight Entertainment (IFE) System is used. More info about [IFE at wikipedia](https://en.wikipedia.org/wiki/In-flight_entertainment). The IFE system in the Capella example is a single system but other two variants where created manually. We have the Original and the other two corresponds to low-cost IFE systems which are not including some of the existing features in the original.

This tutorial will show the basics of how to use MoVaPL and how to use it to derive a previously non existing variant.

[Download IFE system variants from our Examples](Examples)

We recommend to have followed the UML variants tutorial before completing this tutorial.

## Tutorial instructions
### Setting up
1. [Download Capella 0.8.1](http://polarsys.org/capella/download.html). Look for Download Archive.
1. Launch Capella 0.8.1 and install there the [CVL Tool](http://www.omgwiki.org/variability/doku.php?id=cvl_tool_from_sintef) through its [archived update site zip file](http://files.modelbased.net/tools/cvl/update/CVL_UpdateSite_Offline_20110803.zip) This seems to be deleted, ask them or us to get it.
1. Install BUT4Reuse [(Instructions)](Installation)
1. In BUT4Reuse, create an Eclipse _target platform_ (Window -> Preferences -> Plug-In Development -> Target Platform) and add Capella as Installation, set this target platform as the active one.
1. Due to Eclipse versions incompatibility issues: Comment this line of code at the plugins *.editor: saveOptions.put(Resource.OPTION_LINE_DELIMITER, Resource.OPTION_LINE_DELIMITER_UNSPECIFIED);

### Feature identification and CVL model extraction
1. Launch BUT4Reuse (which the Capella target platform) in a new workspace. Import there the three projects of IFE systems.
1. Some visualisations can take a lot of time, so in BUT4Reuse preferences, activate only Constraints Textual Visualisation, Metrics, Visualiser Block Elements on Artefacts and Visualiser Blocks on Artefacts.
1. Create an artefact model and add the three files with the extension melodymodeller. Keep the files inside their own capella projects.

[[/tutorials/ifeTutorial/ife.png]]

1. Right click in one of the artefacts to see its Elements.
1. You can also right click an artefact and select the create graph action. By using gephi, select Force Atlas 2 as layout and a partition by the ElementType attribute to change the colors of the elements. You can also apply a filter to only show EMFClassElement elements. You can change the size of the nodes depending on the in-dregree (number of child) using ranking. This is the result of applying this filter in the IFE Original variant so here the nodes are only the model elements excluding attributes and references, and the edges are the containment relations. In the gephi data laboratory you can see the properties of each node or edge. You can select the first element in the data laboratory (the Project element which is the root) and click on "select on Overview". Then you can go back to the Overview and change the color to red for example.

[[/tutorials/ifeTutorial/graph.png]]

1. Right click the artefact model root and Perform feature identification. 3 Blocks will be identified and the constraint Block 1 requires Block 0 and the constraint Block 2 requires Block 0 will be identified.
1. Analyze the Elements of the Blocks to change the Blocks' names. This is a manual task. You will notice that one block is the common part and then one is related to Wi-Fi for passengers and the other for Exterior Video support for the IFE system.
1. In the Visualiser Menu view, there is a button to extract CVL. Click on it and select an output URI. The BaseModel.uml and the CVL model will be created.

### Creating a new IFE model
1. Open the CVL model and, apart from the 3 resolution elements that you will see, we are going to create a new resolution element. Create a new one including Block 0, No Block 1 and No Block 2.
1. Push the Run CVL transformation button and select and output path. 4 melodymodeller files will be created. Open 4th melodymodeller (as it is from 0 to 3, take the number 3) which will contain only the model elements of Block 0 (the model elements that were common to the three variants).
1. You can rename it as In-Flight Entertainment System.melodymodeller and overwrite the file in an Original IFE project in order to open the diagrams.