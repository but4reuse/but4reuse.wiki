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
plugin.xml -> Extensions -> org.but4reuse.feature.location

### New visualisation
* Create a plugin and create a java class that implements org.but4reuse.visualisation.IVisualisation
* Register it at plugin.xml -> Extensions -> org.but4reuse.visualisation
* Once you have done this, check that the new visualisation appears once you launch your code. You can check it in Window -> Preferences -> BUT4Reuse -> Visualisation
* The visualisation _prepare_ and _show_ methods will be called automatically when the user perform Feature identification or location, or when the user perform any action that trigger a notification to the visualisations for update (e.g. when the user change the name of a block).
* The class org.but4reuse.visualisation.helpers.VisualisationsHelper contains useful methods. For example, the method to call for notifying all the visualisations if the user interacts with your visualisation to change something.

Learn by examples by looking at package org.but4reuse.visualisation plugin, or at org.but4reuse.visualisation.graphs