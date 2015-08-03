All the above tutorial material is courtesy of [Xavier Devroey](https://sites.google.com/site/xdevroey/) and [Gilles Perrouin](https://sites.google.com/site/gillesperrouin/). It corresponds to the introductory and illustrative slides of their contributions at [VaMoS 2015](http://fr.slideshare.net/XavierDevroey/covering-spl-behaviour-with-sampled-configurations-an-initial-assessment) and [FSE 2014](http://fr.slideshare.net/XavierDevroey/xde-fse14vc). The superheroe images belongs to [hedbonstudios](http://hedbonstudios.deviantart.com).

Graphs are extensively used in Software Engineering. One of the usages is to represent state transition systems.

* We consider these three variants of superheroes and the graphs that represents their state transition systems

![](https://dl.dropboxusercontent.com/u/9351006/tutorialGraphs/superheroes.jpg)

* [Download](https://dl.dropboxusercontent.com/u/9351006/tutorialGraphs/exampleGraphs.zip) and import the exampleGraphs project that contains the three variants in graphML format. The graphs adapter support GML and graphML formats which can be opened and manipulated using, for example, the tool Gephi (gephi.org).

1. Let's see how a graph is decomposed in Elements. For this open the _superheroes.artefactmodel_, right click in any of the variants and click on _Show Elements_. This will show you the nodes and edges of the graph (in a textual format).

### Feature identification
We are going to try to identify the Features of these variants.

1. Let's check the preferences of the Graphs adapter. Click on Window -> Preferences -> BUT4Reuse -> Adapters -> Graphs. There you can change the node and edge attribute that will be used to compare one to another in order to determine if two nodes or edges are the same. In this case _nodeLabel_ and _edgeLabel_ are the correct ids so they do not need to be adjusted.

1. Now we can right click the root of the _superheroes.artefactmodel_ to launch _Feature Identification_. The view _Visualiser Menu_ will show you the four identified blocks where _Block 0_ corresponds to the nodes and edges that are common for all the superheroe variants.

**Block 0**

V: id=s0, nodeLabel=s0

V: id=s1, nodeLabel=s1

V: id=s2, nodeLabel=s2

E: id=0 fromTo=s0->s1, edgeLabel=findVillain

E: id=2 fromTo=s2->s0, edgeLabel=finishHim

**Block 1**

E: id=1 fromTo=s1->s2, edgeLabel=smash

**Block 2**

E: id=1 fromTo=s1->s2, edgeLabel=fireRocket

E: id=2 fromTo=s2->s1, edgeLabel=reload

**Block 3**

V: id=s3, nodeLabel=s3

E: id=1 fromTo=s2->s3, edgeLabel=throwHammer

E: id=3 fromTo=s3->s2, edgeLabel=retrieveWeapon

1. You can click on the bars of the Visualiser view to see the Elements of each of the variants and their correspondence to blocks.

![](https://dl.dropboxusercontent.com/u/9351006/tutorialGraphs/superheroeselements.png)

* In the Show Elements dialog for each block, you can also change the name of the blocks. Put names to each of the blocks according to the elements it contains.

### Construct
We are going to construct the 150% state transition system. The 150% model is called to the model that represents the behavior of all possible variants.

![](https://dl.dropboxusercontent.com/u/9351006/tutorialGraphs/superheroes150.jpg)

1. Select all the Blocks on the _Visualiser Menu_ and click on the _Construct_ button. A graphml file will be created with all the nodes and edges.

**Exercise:** Create a new variant that is the combination of the hulk and ironman features.

### Constraints discovery
* If applying the Binary Structural constraints discovery (Window -> Preferences -> BUT4Reuse -> Constraints discovery), it is important to know that in the Graphs adapter the Edges depend on the source and target Nodes. So if an edge of _Block A_ depends on a node of _Block B_ then there is a requires constraint between _Block A_ and _Block B_. In this example, by looking at the Constraints discovery view we can see how Block 1, 2 and 3 requires Block 0.

### Feature location
* Let's consider that the feature model for superheroes is previously known. It is presented in the following figure. Now we want to know, which Elements corresponds to each feature.

![](https://dl.dropboxusercontent.com/u/9351006/tutorialGraphs/superheroesfm.jpg)

1. Open the superheroes.featurelist and select one of the features. In the properties view, you can see, for each feature, the variants that implements this feature.

1. Select the Feature List element of superheroes.featurelist and launch Feature Location. A visualisation will appear with the located features. Check if the result makes sense with the names of the blocks you renamed.