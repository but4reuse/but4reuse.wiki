### Download all projects and run BUT4Reuse from the source code (core, experimental and tests)
- Download eclipse neon modeling distribution
http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/neon2. It works also with newer versions of Eclipse. The modeling package is recommended, otherwise you will have to install extra features (see Troubleshooting part).
- Download BUT4Reuse plugins. Use a git client to get them. Clone URI https://github.com/but4reuse/but4reuse.git , this way you will be able to easily update the frequent changes. Cloning a remote project is easy with EGit (Eclipse support for git), click on File -> Import, Git -> Projects from Git and then Clone URI

[[/installation/import.png]]

https://github.com/but4reuse/but4reuse.git    . No port is normally needed and no user and password are needed.

[[/installation/git.png]]

Then click on Import existing projects and wait, then select all the plugins that appear and they will appear in the Eclipse workspace.

Alternatively, if you don't want to use git, you can download all the repository as a zip file https://github.com/but4reuse/but4reuse/archive/master.zip and then import the projects in Eclipse.

- Do not worry if some projects, or all of them have errors, a check the Troubleshooting subsection.
- Launch the source code (Right click in any project, Run as -> Eclipse Application) and the plugins will be loaded and a new eclipse will open containing the BUT4Reuse tool

[[/installation/run.png]]

**Troubleshooting**
- Most of the projects have errors: Check in Windows -> Preferences -> Java -> Compiler -> Compilance level. Set it to 1.7. Also, check that you are using Java 1.8 for example going to your operative system terminal and using the command "java -version". If you want to keep using in your system previous java versions, you can download Java 1.8 jre, and then add it going to Windows -> Preferences -> Java -> Installed JREs, then in Windows -> Preferences -> Plug-in Development -> Target platform, select the active target platform and click on the "Edit..." button, then in the Environment tab, do not select "Default JRE" but select "JRE name" and then the 1.8 version.
- Most of the projects continue to have errors: Probably your Eclipse is not a modelling package (maybe you are using the Java package). You can check this in Help -> About Eclipse IDE. Eclipse Modeling Tools should appear if you installed the Eclipse modeling distribution. If it is not that one, you probably have to manually install the missing plugins. For instance, the Java package does not include the Plug-in Development Environment (PDE). To install, use: Help -> Install New Software -> Work with -> Latest eclipse release. -> General Purpose Tools -> Eclipse Plug-in Development Environment. Next -> Finish. Repeat this for other potentially missing features. You can guess what is missing by looking at the errors.
- Some org.but4reuse.adapters.* projects have errors: Probably is because of missing plugins that are not included. Check [Adapters](Adapters) for information about specific adapters. If you are not interested in this artefact type you can just right click the project and click on Close Project. For example, for adapters.emf you will need EMF DiffMerge v0.3.
- org.but4reuse.featuremodel.synthesis exports feature models in FeatureIDE format, install FeatureIDE from the Eclipse Marketplace.