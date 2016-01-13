### New Adapter for an Artefact type
plugin.xml -> Extensions -> org.but4reuse.adapters

Learn by examples by looking at [existing ones](Adapters)

If you need to contribute a Preference page for your adapter, use the preferences category org.but4reuse.adapters.ui.preferences.AdaptersPreferencePage

### New Block identification algorithm
plugin.xml -> Extensions -> org.but4reuse.blockidentification

Learn by examples by looking at package org.but4reuse.blockidentification.impl

### New Constraints Discovery algorithm
plugin.xml -> Extensions -> org.but4reuse.constraints.discovery

### New Feature location algorithm
* Create a plugin and create a java class that implements org.but4reuse.feature.location.IFeatureLocation. For the moment keep the methods implementation empty.
* Register it at plugin.xml -> Extensions -> org.but4reuse.feature.location
* Once you have done this, check that the new feature location technique appears once you launch your code. You can check it in Window -> Preferences -> BUT4Reuse -> Feature Location
* As you can see in IFeatureLocation, you need to implement the locateFeatures method so you will need to return a list of LocatedFeatures (org.but4reuse.feature.location.LocatedFeature). As input parameter of locateFeatures you have the information of the feature list and the adapted (abstracted) model of the artefacts. As it is pure java code, there is no limitation on getting extra information from other sources in the implementation of this method. The LocatedFeature (using your algorithm) can be at Element level or at Block level, as you want. For the LocatedFeature you will need also to provide a confidence. This is because the users of your technique can define a threshold in Window -> Preferences -> BUT4Reuse -> Feature Location when using the technique.

### New visualisation
* Create a plugin and create a java class that implements org.but4reuse.visualisation.IVisualisation
* Register it at plugin.xml -> Extensions -> org.but4reuse.visualisation
* Once you have done this, check that the new visualisation appears once you launch your code. You can check it in Window -> Preferences -> BUT4Reuse -> Visualisation
* The visualisation _prepare_ and _show_ methods will be called automatically when the user perform Feature identification or location, or when the user perform any action that trigger a notification to the visualisations for update (e.g. when the user change the name of a block).
* The class org.but4reuse.visualisation.helpers.VisualisationsHelper contains useful methods. For example, the method to call for notifying all the visualisations if the user interacts with your visualisation to change something.

Learn by examples by looking at package org.but4reuse.visualisation plugin, or at org.but4reuse.visualisation.graphs