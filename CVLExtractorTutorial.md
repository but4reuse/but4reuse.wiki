# MoVaPL, Model Variants to Product Line

## From model variants to a model-based software product line

### Videos
[Video 1: Analyzing, for each model variant, the Elements and the dependencies between Elements](https://rawgit.com/wiki/but4reuse/but4reuse/tutorials/umlTutorial/videos/bankUML_1.html)

[Video 2: Feature identification and structural constraints discovery](https://rawgit.com/wiki/but4reuse/but4reuse/tutorials/umlTutorial/videos/bankUML_2.htm)

[Video 3: Extracting the BaseModel and the CVL model](https://rawgit.com/wiki/but4reuse/but4reuse/tutorials/umlTutorial/videos/bankUML_3.htm)

[Video 4: Using the Model-based Software Product Line: Deriving models from the BaseModel and the CVL model](https://rawgit.com/wiki/but4reuse/but4reuse/tutorials/umlTutorial/videos/bankUML_4.htm)

### Tutorial instructions
1. Install BUT4Reuse [(Instructions)](Installation) and install the [CVL Tool](http://www.omgwiki.org/variability/doku.php?id=cvl_tool_from_sintef) through its [archived update site zip file](http://files.modelbased.net/tools/cvl/update/CVL_UpdateSite_Offline_20110803.zip). If the installation fails, unzip the update site and copy paste the plugins in the dropins folder of your eclipse.
1. [Install EMF diffmerge v0.3](http://wiki.eclipse.org/EMF_DiffMerge/Download)
1. Download the Banking system UML model variants project from our examples [(Examples)](Examples) and import the project in BUT4Reuse. The project contains an ArtefactModel that groups the three variants for the analysis.
1. Perform the Feature Identification action from the ArtefactModel [(UserManual)](UserManual)
1. In the Visualiser Menu view, there is a button to extract CVL. Click on it and select an output URI. The BaseModel.uml and the CVL model will be created.
1. Use the extracted Model-based Product Line to derive models following the [CVL Tool user guide](http://www.omgwiki.org/variability/lib/exe/fetch.php?id=cvl_tool_from_sintef&cache=cache&media=cvl1.2_user_guide.pdf) Note: BUT4Reuse and CVL Extractor is based on Eclipse Kepler for generating the BaseModel and the CVL model. However, the CVL Tool functionality for derivation it does not seem to be compatible with Eclipse Kepler. Once extracted from CVL Extractor, import the BaseModel and CVL model in an [Eclipse Helios SR2](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools-includes-incubating-components/heliossr2) and install the CVL Tool and UML2 to be able to derive the models. The BaseModel.uml may not be recognized as a UML model in Eclipse Helios. This can be easily fixed by opening the BaseModel.uml file as a text file and changing, in the second line, xmlns:uml="http://www.eclipse.org/uml2/4.0.0/UML" to xmlns:uml="http://www.eclipse.org/uml2/3.0.0/UML"