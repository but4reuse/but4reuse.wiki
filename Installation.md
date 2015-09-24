BUT4Reuse is built on Eclipse. Tested on Eclipse Kepler (4.3)

- Download eclipse kepler modeling distribution
http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2
- Download BUT4Reuse plugins. Option 1) Use a git client to get them. Clone URI https://github.com/but4reuse/but4reuse.git , this way you will be able to easily update the frequent changes. Cloning a remote project is easy with EGit (Eclipse support for git), follow the instructions at https://wiki.eclipse.org/EGit/User_Guide#Cloning_Remote_Repositories. Option 2) Download the zip of the current repository at https://github.com/but4reuse/but4reuse/archive/master.zip  Then, in eclipse, click on File -> Import -> General -> Existing project into the workspace -> Select archive file -> Browse. Then select the downloaded zip. Select All the plugins and click on Finish. 
- Do not worry if some projects have errors, probably you do not need them (See Troubleshooting subsection).
- Launch the source code (Right click in any project, Run as -> Eclipse Application) and a new eclipse will open containing the BUT4Reuse tool

**Troubleshooting**
- Most of the projects have errors: Check in Windows -> Preferences -> Java -> Compiler -> Compilance level. Set it to 1.7. Use a java 1.8 jdk
- Some org.but4reuse.adapters.* projects have errors: Probably is because of missing plugins that are not included. Check [Adapters](Adapters) for information about specific adapters. If you are not interested in this artefact type you can just right click the project and click on Close Project. For example, for adapters.emf you will need EMF DiffMerge v0.3.
- org.but4reuse.featuremodel.synthesis requires FeatureIDE. You can close this project or install FeatureIDE. Working with FeatureIDE v2.6.7, not tested with others.