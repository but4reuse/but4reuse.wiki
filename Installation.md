BUT4Reuse is built on Eclipse. Tested on Eclipse Kepler (4.3) and Juno (4.2).

- Download eclipse kepler modeling distribution
http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2

### Option 1. Eclipse Update Site
 - Help -> Install new Software -> Add, then put a name, for example BUT4Reuse, and in the location add this URL
https://github.com/but4reuse/site/raw/master/org.but4reuse.site
 - Then click OK and select the features that you want to install
 - The _Text, File Structure, CSV, Images and EMF Models adapers_ are available in the update site. The others are only available for the moment with option 2 because of the libraries they use.

### Option 2. Launch it from the source code
- Download BUT4Reuse plugins, use git to get them. Clone URL https://github.com/but4reuse/but4reuse.git , this way you will be able to get the frequent updates.
- Launch the source code (Right click in project, Run as -> Eclipse Application) and a new eclipse will open containing the BUT4Reuse tool

