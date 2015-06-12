# Quick start tutorial
This Tutorial will guide you through the basics of BUT4Reuse.

At the end of the tutorial you will learn how to use BUT4Reuse to
* identify features
* construct reusable assets
* discover constraints

[Watch the Video showing some of the steps below](http://pagesperso-systeme.lip6.fr/Tewfik.Ziadi/splc15/data/Image.mp4)

### The artefact variants
Here we have four images created through the **_copy-paste-modify_** reuse paradigm. Credits of these images used here only for research purposes: http://deco-kun.deviantart.com/art/Hikari-Yagami-all-outfits-in-Pixel-304142452. Hikari Yagami belongs to Akiyoshi Hong and Toei Animation.

Variant 1 | Variant 2 | Variant 3 | Variant 4
----|------|------|----
![Variant1](https://dl.dropboxusercontent.com/u/9351006/tutorial1/1.png) | ![Variant2](https://dl.dropboxusercontent.com/u/9351006/tutorial1/2.png)  | ![Variant3](https://dl.dropboxusercontent.com/u/9351006/tutorial1/3.png) | ![Variant4](https://dl.dropboxusercontent.com/u/9351006/tutorial1/4.png)

We use images as illustrative example but it can be source code, requirements, configurations files etc.

Download them in your computer by right click -> Save image as...

### Setting up the analysis
1. Launch BUT4Reuse
1. BUT4Reuse has its own Eclipse perspective that will automatically show the relevant Views. Select the BUT4Reuse perspective: Window -> Select perspective -> Other... -> BUT4Reuse
1. Create a project: File -> New -> Project -> General -> Project. Put the name that you want, for example "imagesTutorial"
1. Create an ArtefactModel: File -> New -> ArtefactModel. Put the name that you want, for example, imagesArtefactModel.artefactmodel
1. The created ArtefactModel will be opened in its editor. Now, you can directly drag and drop the images you downloaded in this editor. You also have the Window -> Show view -> Other -> Input Drop view to drop the variants. In the Eclipse Properties View, when you select an Artefact you will see that the Artefact URI will make the reference to the image itself.

You have already defined the artefact variants under analysis, so everything is ready.

### Show elements
We can check how BUT4Reuse is going to decompose each artefact in its Elements. For this:

1. In the ArtefactModel editor, select one of the Artefacts and select the action "Show Elements" (with a magnifier icon).
1. You will be asked which Adapter you want to use. Adapters are responsible to decompose the artefacts. By default, the adapters that can be used for this artefact type will be checked. But, in this case, we want only to use the Images adapter, so we will deselect the Text adapter. Then we click OK.

We can see how each image is decomposed in Pixel elements containing its position, color and alpha (transparency).

### Launching feature identification
1. In the ArtefactModel editor, select the ArtefactModel element (the root) and select "Feature identification".
1. Again, we will be asked for the Adapter to use and we will select only the Images adapter. Click OK.

![featureidentification](https://dl.dropboxusercontent.com/u/9351006/tutorial1/featureidentification.png)

### Visualisations
The results of the analysis are ready for inspection after launching feature identification

1. In Preferences -> Visualiser -> Check the Blocks on Artefacts. Then the Visualiser Menu will show 7 Blocks (0 to 6) identified. And the Visualiser will show 4 bars corresponding to the 4 image variants. Each of the bars have the colors associated to it. We can see how Block 0 appears in all the 4 images. So this is the common part.
1. Click in the header of any of the 4 bars to show the Elements of a variant enriched with the Block color associated to each of the Elements.
1. You can click also in the "Show Elements" of the Visualiser Menu View to show the Elements of each Block.

![blocksonartefacts](https://dl.dropboxusercontent.com/u/9351006/tutorial1/blocksonartefacts.png)

In the case of images, we cannot guess what is the meaning of these Elements until we don't see the pixels themselves in an image. So we will construct the Blocks.

### Construction
1. In the Visualiser Menu View -> Construct separately action. Introduce the URI of the project that you created by replacing "projectname" with your project name. And click OK. A folder will be created for each of the blocks. Open the generated png images to see their content.

Block 0 | Block 1 | Block 2 | Block 3 | Block 4 | Block 5 | Block 6
----|------|------|------|------|------|----
![block0](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block0.png)| ![block1](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block1.png)| ![block2](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block2.png)| ![block3](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block3.png)| ![block4](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block4.png)| ![block5](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block5.png)| ![block6](https://dl.dropboxusercontent.com/u/9351006/tutorial1/block6.png)

You can further play and create a new artefact variant by composing the identified Blocks. For this, in the Visualiser Menu View, deselect all the Blocks but keep checked Block 0, 1, 4 and 6. Then click in the "Construct" action and introduce the URI of the project again.

New composed variant |
----|
![NewVariant](https://dl.dropboxusercontent.com/u/9351006/tutorial1/new.png)|

### Constraints discovery
1. Window -> Show View -> Other... -> BUT4Reuse -> Constraints discovery
1. Click on the action of this View to launch the Binary-Relation Constraints discovery algorithm
The results will be:

* Block 1 mutually excludes Block 5
* Block 2 mutually excludes Block 4
* Block 2 mutually excludes Block 5
* Block 3 mutually excludes Block 5
* Block 3 mutually excludes Block 6
* Block 4 mutually excludes Block 5
* Block 5 mutually excludes Block 6

### Change Block names
1. Click in "Show Elements" of the Visualiser Menu View to show the Elements of each Block and put representative names to the Blocks. All the visualisations, including the constraints discovery view will be updated automatically.

### Export feature model
If feature IDE is installed you can export the feature model.

1. Click in "Create feature model" of the Visualiser Menu View. Select the output folder. After block names modification the result is as following: 
![blocksonartefacts](https://dl.dropboxusercontent.com/u/9351006/tutorial1/featuremodel.png)

### Exercise
Add a new variant to the artefact model and repeat the process

Variant 5 |
----|
![Variant](https://dl.dropboxusercontent.com/u/9351006/tutorial1/5.png)|