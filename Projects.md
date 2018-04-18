# Welcome To 2018 RCC Deep Learning Hackathon Wiki!

## Join the existing projects, or add a new project:

***

### [Analyse atmospheric cloud registers on multispectral remote sensing data, using a VAE]()
* #### Description:
   * 

* #### Team:
   * Ricardo Barros Lourenco
   * `Add_your_name_here`

***

### [Places365-CNNs](https://github.com/CSAILVision/places365)
* #### Description:
   * The Places dataset is designed following principles of human visual cognition. Our goal is to build a core of visual knowledge that can be used to train artificial systems for high-level visual understanding tasks, such as scene context, object recognition, action and event prediction, and theory-of-mind inference. The semantic categories of Places are defined by their function: the labels represent the entry-level of an environment. To illustrate, the dataset has different categories of bedrooms, or streets, etc, as one does not act the same way, and does not make the same predictions of what can happen next, in a home bedroom, an hotel bedroom or a nursery.

    * In total, Places contains more than 10 million images comprising 400+ unique scene categories. The dataset features 5000 to 30,000 training images per class, consistent with real-world frequencies of occurrence. Using convolutional neural networks (CNN), Places dataset allows learning of deep scene features for various scene recognition tasks, with the goal to establish new state-of-the-art performances on scene-centric benchmarks. Here we provide the Places Database and the trained CNNs for academic research and education purposes. 
* #### Team:
   * Kyoung whan Choe
   * `Add_your_name_here`

*** 

### [Vibrotactile Volume Rendering for VR Scientific Presentation](https://github.com/RCCVisHack/vibrotactile_volume_rendering)
* #### Description:
   * Using existing haptics in VR controllers to augment interactions w/ volume reconstructions + make scientific
presentation more accessible to blind/blind-deaf individuals
   * Jas: “During VR demos of my existing work, users have responded positively to haptic feedback when interacting with 3D buttons. The hackathon will be a fun opportunity to explore haptics for scientific presentation, which may add to my viz and art practices.”
   * Hardware: Microsoft MR
* #### Team:
   * Jas (Eduoard) Brooks
   * `Add_your_name_here`

*** 

### [3D modeling of data structures](https://github.com/RCCVisHack/3Ddatastructures)
* #### Description:
   * The project itself is creating 3D models of data types by randomly generating values, by using OpenSCAD to code the models instead of drawing them by hand. 
   * Sydney: “Part of my time constraint was that while I wanted to build functions to do this, I ended up hard-coding in all the shapes and their dimensions and ended up making only 3 data structures: lists, trees, and matrices. I wanted to include dataframes and networks, and I was brainstorming more before our time got prohibitively limited. I worked on making functions over the summer a little, but because of other commitments, I didn't get very far and they don't do much.”

* #### Team:
   * Sydney Purdue
   * `Add_your_name_here`

*** 

### Multi-view stereo 3D reconstruction 
* #### Description:
   * Accurate, large-scale 3D reconstruction of buildings on campus (or more ambitiously, of a large chunk of campus such as the quad) using a state-of-the-art structure-from-motion/multi-view stereo implementation such as COLMAP.   
   * The project could consist of the following steps:
       * Camera calibration--using OpenCV (writing simple python/C++ code) and a calibration pattern (printing out a checkboard and pasting it onto cardboard) to get the camera parameters.  This step is strictly not required by software like [COLMAP](https://colmap.github.io/index.html) but it would result in higher-quality point clouds
       * Walking around campus with the DSLR (it's basically [this](https://cdn-4.nikon-cdn.com/e/Q5NM96RZZo-YRYNeYvAi9beHK4x3L-8mX69Pbfins6uoaVNXHwOCnUTkkiDJrrHl/Views/25472_D3100_right.png) camera) to gather a few hundred images from various viewpoints, aiming to get good coverage
       * Using SfM software to reconstruct the building point clouds and multi-view stereo to densify the reconstructions
       * If there's time, [georeferencing](https://en.wikipedia.org/wiki/Georeferencing) the point clouds to create an accurate 3D walk-through map
   * [Here](https://www.youtube.com/watch?v=GdPeydPbM0g&list=PLRXRxTxAgO0dZSEtBTQxX0ObLJ_g7yVku)'s an example of a famous structure-from-motion where an uncalibrated set of tourist photographs were used to reconstruct various buildings in Rome and Venice (these point clouds are rather sparse).
   * Aims: The result would be a 3D point cloud (and/or mesh) of a building/buildings on campus that could then be imported into graphics software and then rendered as a walk-through movie or in a VR headset, etc.
   * Hardware: DSLR camera
* #### Team:
   * Igor Vasiljevic
   * `Add_your_name_here`

***

### [Visualizing Low-Dimensional representations of high-dimensional human genomic data]()
* #### Description: 
    * The 1000 Genomes data contains genome sequence data from ~2,500 individuals from 26 populations across the globe. This results in a table of variant frequencies per population.  This table has 88 million rows and 26 populations.  We have been working on different approaches to visualize this data. 
    * A first approach is using a genome browser we developed in collaboration with RCC [[http://popgen.uchicago.edu/ggv/]].  The browser shows a map for one variant at a time, which is nice but does not convey what typical geographic patterns in the data are. 
    * Current problem statement: Find efficient elegant visualization techniques to represent the relative abundance of different geographic patterns in the data.   
    * Preliminary work: We have applied several generic clustering algorithms on the variant frequency table.  Thus we have cluster labels per variants.  [[https://www.dropbox.com/s/0o29umcw5rwzgi0/GeoDist_Summary_2018.pdf]]
    * Possibilities for today:
      * Refine code for visualizing the clustering results and integrating with GGV.
      * Help conceptualize and implement a model for the probability distribution over geographic patterns. We have a preliminary idea, that needs fleshing out and implementation. 
      * For fun, play with representing a sub-sample of the data table in VR. 
* #### Team:
   * John Novembre
   * Arjun Biddanda
   * `Add_your_name_here`



***

### [3D visualization of energy/vorticity distribution of confined turbulent flows using Houdini](https://github.com/RCCVisHack/houdini_turbulence)
* #### Description:
   * Use [SlideFX Houdini](https://www.sidefx.com/) in order to visualize our experimental results beautifully. We have a 3D data (x, y, z, energy) taken from the experiments stored as [text images](https://imagej.nih.gov/ij/docs/guide/146-26.html) (See Sect. 26.10.4) that can be loaded on ImageJ.
   * The project consists of two parts:
       * 1) Visualization of 3D energy isosurfaces
       * 2) 3D Visualization of the experiment
   * Preliminary work for part 1): 3D visualization of the data was attempted on ImageJ, [MayaVi](http://docs.enthought.com/mayavi/mayavi/) (python), and [Imaris3D/4D](http://www.bitplane.com/imaris/imaris) software – see the provided samples
   * SlideFX Houdini might do a better/equivalent job. Also, it is a good starting point for us to learn about Houdini.
   * We were inspired by the capability of Houdini in 3D visualization as shown in papers such as [this](http://multires.caltech.edu/pubs/Smoke.pdf).
   * We conduct experiments of colliding multiple smoke rings. It would be nice to have a schematic animation of the experiments, and Houdini seems to be helpful.
   * Aims: Get familiar with [SlideFX](https://www.sidefx.com/) Houdini in order to visualize the experimental results beautifully.
* #### Team:
   * Takumi Matsuzawa
   * Robert Morton
   * Michael David Cronin
   * `Add_your_name_here`

***

### [Mapping Chicago neighborhoods using Choropleth in D3](http://bl.ocks.org/stevenae/8362841)
* #### Description:
   * The Chloropleth in Javascript D3 is designed to visualize data about counties within the U.S., but what if one wanted to use smaller divisions, like neighborhoods in Chicago?  We will be modifying the Chloropleth framework to display GeoJSON entities provided by the city of Chicago, and then we will link that map to various neighborhood-level data sources.

* #### Team:
   * Jamie Olds
   * Cosmin Deaconu
   * Jeff Tharsen
   * `Add_your_name_here`

***

### Visualizing sound to invoke synesthesia
* #### Description: 
    * Use Python, JavaScript, and three.js libraries to visualize sound as colors in an attempt to train the brain to view sound. 
    * Aims: To replicate synesthesia in individuals without it to cause an amalgamation of senses.

* #### Team:
   * Giselle Requejo
   * Shen Han
   * Fiona Fan
   * Jim Choi
   * `Add_your_name_here`

***

### Virtual Yoga Trainer
* #### Description:
    * 1) Visualize the activation layers of a tensorflow model that does human pose classification.
    * 2) Visualize learned features from a trained ResNet Classifier in higher dimensional space (probably via t-SNE). 
    * This is an example of the classification algorithm implemented in a mobile application that does Yoga Pose classification: 
     ![](https://github.com/rcc-uchicago/vishack/blob/master/JieYin_Demo3.gif)
    

    
* #### Team:
   * Jay Ong
   * `Add_your_name_here`

