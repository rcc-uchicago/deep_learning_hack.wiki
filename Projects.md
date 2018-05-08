# Welcome To 2018 RCC Deep Learning Hackathon Wiki!

## Join the existing projects, or add a new project:

***

### [Analysis of Atmospheric Cloud Registers on Multispectral Remote Sensing Data, using an Autoencoder]()
* #### Description:
   * Atmospheric clouds play an important role in Earth's radiation budget (between 21-41% of the solar radiative flux process in atmosphere are impacted by clouds). Still we have only one project in such domain, which, despite efforts and money spent, doesn't use remote sensed data at its full potential. Back in 1990's there was an important succession of efforts in cloud characterization, by texture analysis, using computer vision methods to obtain metrics. Most of such efforts got stuck by: the lack of accessible computational power; scalability of algotirthms; lack of generalization of learned representations across spatiotemporal scales and data sources.
   * On this hackathon, I intend to use a [MODIS](https://modis.gsfc.nasa.gov/) product, [MOD09GA](https://lpdaac.usgs.gov/dataset_discovery/modis/modis_products_table/mod09ga_v006), as a data source for cloud characterization. The idea is to collect image samples from regions assigned to a certain cloud class (for ex.: ISCCP assigned regions as Cumulus, Nimbus, Cirrus, Stratus, etc.) and build a convolutional autoencoder to generate a synthetic output that resembles the source data. 
   * The goal is, once reached convergence, analyse the learned weights of hidden layers, expecting to find variance in such responses. Once found such "energy envelope" peaks, the idea is isolate them, and deconvolve each one. Ideally, it would show a component of the total linear combination of textures present in such domain, and therefore, it would be nice to interpret if these patterns actually characterize a new cloud class.
   * Currently there is a staging workflow in construction, with images being preprocessed and exported with [Google Earth Engine](https://earthengine.google.com/), using a [TensorFlow TFRecord](https://www.tensorflow.org/programmers_guide/datasets#consuming_tfrecord_data) container, to a Google Drive endpoint, which is accessed by a [Google Colaboratory](https://research.google.com/colaboratory/unregistered.html) notebook. In there, I've already built a parser, for the TFRecord exported from GEE, but is still missing to link it to the autoencoder network. 
   * The initial design of such network it would be close to the one disclosed in the [Keras blog](https://blog.keras.io/building-autoencoders-in-keras.html), most specifically the Deep Convolutional Autoencoder example. Some changes that I want to implement is to run a data augmentation routine for such exported patches using an [ImageDataGenerator class](https://keras.io/preprocessing/image/#imagedatagenerator-class) for rotations, flips, histogram normalization, among others.
   * Within this, it emerges a main issue which is how to feed data using TF tensors into Keras.
   * A secondary issue is regarding plotting the hidden layer images, which is feasible, but I currently need to learn on how to do this.
   * This is a project run at the [Center for Robust Decision Making on Climate and Energy Policy(RDCEP)](http://rdcep.org), and it is a main part of my master paper work, and funded by the [UChicago Data Science for Energy and Environment Research](http://nrt.geosci.uchicago.edu/home/home.html) initiative. A high-level presentation on the subject done at [RDCEP](http://rdcep.org)/[EPIC](https://epic.uchicago.edu/) Lunch & Learn is available [here](https://docs.google.com/presentation/d/1t72EeFrrep5sT7IJzda1C4i-5JW7uxkmi8vzmssIN9s/edit?usp=sharing).

* #### Updates:
   * Built a data feeder from TFRecord parsed in TF to a Keras environment :heart:
   * Data augmentation routine throws an internal exception. Trying to figure out if it has an easy solution. :broken_heart:
   * Autoencoder model set, and training. Scores are still low (~30% accuracy), but is good to be training already. :heart:
![Tensorboard Output](https://dl.dropboxusercontent.com/s/iksk2ev1dpcnep8/Captura%20de%20Tela%202018-05-06%20%C3%A0s%2014.04.31.png?dl=0)
   * Tensorboard is running (remembering that I'm running things on Google colaboratory, in which we can't ssh a VM). :heart:
   * However, having issues to plot hidden layers embeddings with Tensorboard. It seems that is an [open issue](https://github.com/tensorflow/tensorflow/issues/16532#issuecomment-386900554) with such callback in Keras. Visualizing such embeddings is possible out of Keras, but reduces the ability of analysis (such as classifying embeddings with t-sne plots). :broken_heart:

* #### Update(May 8th)
   * Now able to plot the hidden layer weights :heart:

   * First convolutional layer mapping:

![First convolutional layer mapping](https://dl.dropboxusercontent.com/s/qexcbmhts5vjwlz/Captura%20de%20Tela%202018-05-08%20%C3%A0s%2011.45.45.png?dl=0)

   * Last convolutional layer mapping:

![Last convolutional layer mapping](https://dl.dropboxusercontent.com/s/j8gkspfm8jmfgu8/Captura%20de%20Tela%202018-05-08%20%C3%A0s%2011.46.00.png?dl=0)



* #### Team:
   * [Ricardo Barros Lourenço](http://about.me/ricardobarroslourenco)
 

***

### [Places365-CNNs](https://github.com/CSAILVision/places365)
* #### Description:
   * The Places dataset is designed following principles of human visual cognition. Our goal is to build a core of visual knowledge that can be used to train artificial systems for high-level visual understanding tasks, such as scene context, object recognition, action and event prediction, and theory-of-mind inference. The semantic categories of Places are defined by their function: the labels represent the entry-level of an environment. To illustrate, the dataset has different categories of bedrooms, or streets, etc, as one does not act the same way, and does not make the same predictions of what can happen next, in a home bedroom, an hotel bedroom or a nursery.

    * In total, Places contains more than 10 million images comprising 400+ unique scene categories. The dataset features 5000 to 30,000 training images per class, consistent with real-world frequencies of occurrence. Using convolutional neural networks (CNN), Places dataset allows learning of deep scene features for various scene recognition tasks, with the goal to establish new state-of-the-art performances on scene-centric benchmarks. Here we provide the Places Database and the trained CNNs for academic research and education purposes. 
    * Download the dataset [here](http://places2.csail.mit.edu/download.html). The data has been downloaded: /project/rcc/deep_learning_hack/places_devkit/
    * Aims: Our long-term goal is to generate hypotheses about the brain on scene understanding, and I think deep neural nets are a fantastic toy model. So, with this Hackathon, we will start to play with the data and model to see to make it better/faster and more understandable, like http://cnnlocalization.csail.mit.edu/, http://netdissect.csail.mit.edu/, https://github.com/CSAILVision/NetDissect-Lite
    * Also the time to train a model using a RCC node should be examined as well: https://dawn.cs.stanford.edu/benchmark , https://github.com/fastai/imagenet-fast
    * [Documentation](https://github.com/kywch/deep-learning-practice/blob/master/RCC_midway2.md) for using Jupyter with GPU nodes on Midway.

* #### Interim results: We trained a ResNet 18 classifier from scratch that classifies nature, indoor, and outdoor (urban), and we overlayed the class activation map on top of the input image. https://github.com/kywch/places365/blob/master/run_placesCNN_unified.ipynb 

* #### Team:
   * Kyoung whan Choe
   * Can Liu
   * Mayank
   * Ying Li
***

### [Application of neural network to allocating teaching best practice labels to classroom transcript data]()
* #### Description:
    * This project looks at closed caption transcripts taken from classroom videos and seeks to identify teacher behavior relative to prescribed teaching "best practice" frameworks. 
    * The transcripts are labeled according to such practices.
    * Thus far we have experimented with various natural language clustering and classification algorithms (e.g., K-means, KNN, LDA, linear SVC, LSI ) applied directly to  the transcripts in  order to tease out and visualize feature information  (e.g., speech acts, language tone, topic drift ) that can be fed into downstream algorithms to potentially identify classroom behaviors from discourse. We have a number of challenges to overcome. One  key challenge is how to account for  the context in which an utterance is spoken in the course of a class.  For this, we would like to start experimenting with RNN and LSTM methods. 

* Git Repo: https://github.com/fjgreco/UC-RCC
    
* #### Team:
   * Frank Greco
   * Richard Mikel
   * Ken S. W. Wong
   * Clare S. Y. Huang
   * Orrin Murray
   * Orest Xherija
   * Cornelia Bailey
   * `Add_your_name_here`

* ####  Updates
   * Produced a simple sequential neural network alternative  (relu-> softmax using adam optimizer and categorical-crossentropy optimizer) to the naive-bayes speech act classifier used in the atlas_voting decision-regions-scored pipeline. 
   * Produced a (first pass ) neural network that classified sentences as to whether they were uttered by a teacher or a student. (Training examples were those utterances in the transcript corpus that were tagged as to speaker.) The goal is to used this differentiation of speaker as a feature in downstream efforts to classify a transcript according to best practice labels.
   * Corrected a minor anomaly in the creation of the annotation vector associated with a transcript.

  
***

### [Generalizing automated birdsong labeling across individuals](https://github.com/gfetterman/deepchirp)
* #### Description:
    * A previous grad student in my advisor's lab (Margoliash lab, OBA/neuroscience) adapted a published CNN for auto-labeling of birdsong from audio recordings using Keras. In its current form, however, it requires hand-labeled training data for each individual bird (as their songs are unique). I plan to leverage common spectral and temporal structure across individual songs to allow a network trained on one bird's song to generalize to other songs. (A simple example: bird 1's song is "abcde", while bird 2's song is "mnopq"; however, bird 1's syllable "a" is spectrally nearly identical to bird 2's syllable "p". Such similarities are very common in this species.) This would significantly reduce the amount of hand-labeled training data needed.
    
* #### Team:
   * Graham Fetterman
   * `Add_your_name_here`

***

### [Analyze DC Taxi cab Data](https://github.com/wmcass/DCTaxiCab)
* #### Description:
    * We aim to analyze DC taxi cab data and leaks to major news outlets. Our plan is to scrape twitter for information about the timing of major news stories and connect this to information about DC taxi traffic flow. The taxi data is also freely available online. I.e., do coincident taxi rides between the headquarters of a major newspaper and the Capitol predict leaks. In order to fit our regression model, we will implement a deep neural network by using tensor flow. We intend to use the midway GPU cluster.
    * Github repository with preliminary results: [https://github.com/wmcass/DCTaxiCab](https://github.com/wmcass/DCTaxiCab)
    
* #### Update:
    * https://wmcass.github.io/DCTaxiCab/
* #### Team:
   * William Cassidy
   * Walter Zhang
   * `Add_your_name_here`

***

### [Discriminating Psychosis Diagnosis from Resting State fMRI Data]()
* #### Description:
    * I am proposing a project to use deep learning to develop a classification algorithm to "discriminate/diagnose" bipolar, schizophrenia, and healthy individuals based on their resting state neuroimaging data. The project will build off work in the neuroimaging field using MVPA "Multivoxel Pattern Analysis" or machine learning methods to analyze fMRI data and classify brain states. 
    
* #### Team:
   * Victoria Okuneye
   * Teodora Szasz
   * `Add_your_name_here`

***

### [Use of NLP to Score Sentiment of Social Media Posts]()
* #### Description:
    * We will attempt to solve the problem of sentiment analysis of social media posts. The project is not yet started, so we will work together on choosing the social media platform that we will use and the network model. 
    * Some research example can be found [here](https://www.researchgate.net/publication/279208470_Twitter_Sentiment_Analysis_Using_Deep_Convolutional_Neural_Network). 
    
* ###Updates:  During the Deep Learning Hackathon I was able to create a Convolution Neural Network using Keras and TensorFlow on the back-end.  20,000 Tweets were processed using a combination of [spaCy](https://spacy.io/) and [NLTK's Stopword Corpus.](https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/stopwords.zip) To create a ground truth, I ran my database of tweets through IBM's Watson Natural Language Understanding API for document sentiment and took 17,000 of those tweets to train the Convolutional Neural Network.  Using this model, with 1,000 Epochs I was able to get a holdback set accuracy of 69%.  Further work includes building a similarly sized hand-scored set of tweets with sentiment and also comparing the results of the model against NLP API offerings at Amazon, Microsoft, and Google.
* #### Team:
   * Justin Ishikawa
   * `Add_your_name_here`

***

### [DeepDoodles - Using deep learning to draw doodles of everyday objects](https://github.com/colinquirk/DeepDoodles)
* #### Inspiration:
    * In middle school, I played an online version of Pictionary called [iSketch](http://isketch.net/isketch.html). Sadly, it is out of date and difficult (if not impossible) to get working, but a number of similar games exist now (i.e. DrawSomething). The rules generally follow those of Pictionary. You are given a limited amount of time to draw a word. Other players then try to guess that word within the time limit. The general goal of this project is to build an AI that can play this game.

* #### Background:
    * Deep learning has excelled in many fields, but two of the most impressive have been image recognition and style transfer.
    * Google has already solved half of Pictionary, with their [Quick, Draw! project](https://quickdraw.withgoogle.com/). This game had people draw a word, and had their algorithm guess the category. Luckily for us, they have open-sourced all the [data](https://github.com/googlecreativelab/quickdraw-dataset). Afterwards, [AutoDraw](https://www.autodraw.com/) was created to allow you to quickly make nice drawings.
    * Other projects have explored style transfer with [very cool results](https://arxiv.org/pdf/1705.06830.pdf). Most relevant are projects that go from drawings to photos [[1](https://affinelayer.com/pixsrv/), [2](https://github.com/junyanz/iGAN)].
    * To date, I don't think anyone has solved the pressing issues surrounding getting deep learning to generate doodles from images.

* #### Specific Goals:
    * Ultimately, I would love to end up with a playable game similar to Quick, Draw! However, for the purposes of the hackathon, I think getting together a proof of concept that takes a photo and generates a doodle is a good starting point. We will probably want to stick to the 345 categories used by google to start, but it would be excellent if we are eventually able to generalize past that. Step one will be finding an image dataset to use and linking that up with the google data.
    
* #### Team:
   * Colin Quirk
   * `Add_your_name_here`

****

### [Reddit-Suspicious-Accounts](https://github.com/szmurlo/Reddit-Suspicious-Accounts)
* #### Description:
    * An attempt to categorize 'suspicious accounts' on Reddit
    * I developed a basic Keras neural network classifier to distinguish between Reddit Moderator posts and those from tagged 'suspicious accounts'
    * On April 10, 2018 u/spez/ noted 900 accounts that were banned for suspicious activity. 
    * [Suspicious accounts](https://www.reddit.com/wiki/suspiciousaccounts)
    * [Reddit 2017 Transparency Report](https://www.reddit.com/r/announcements/comments/8bb85p/reddits_2017_transparency_report_and_suspect/)
    
* #### Team:
   *  Andrew Szmurlo

***

### [Benchmarking of Deep Learning models for object detection using Pascal VOC 2012 challenge dataset]()
* ### Description:
     * The goal of the project is to run object detection on the Pascal VOC 2012 dataset using models like (YOLO, Fast-RCNN, Faster-RCNN etc) and create a benchmark using various model and external parameters.

* #### Team:
   * Nathasha Nath
   * Priscilla Mannuel
   * Alena Lukina
   * `Add_your_name_here`

***
* ### [The study of relation extraction using LSTMs on sequences and tree structures]()
* ### Description:
     * We will study the relation extraction method proposed in [Arxiv:1601.00770](https://arxiv.org/abs/1601.00770)

* #### Updates:
   * Encountered problems with deployment of https://github.com/tticoin/LSTM-ER. Apart from minor fixable problems, icu4c lib became the main hindrance.
   * Scrutinized the feature generation pipeline: generation of part-of-speech tags and dependency types by StanfordCoreNLP. The data stuctures surrounding the grammatical representation are complex: each word is lemmatized, encoded, tagged at multiple levels, is part of an entity. Entities form phrases, which are represented as trees, and can be express relations.
   * Toy-model: implemented an LSTM in Keras for predicting the next word in sequence based on PennTreeBank data.
   * Future plans: adjust the original model for the gene-gene interaction data. See the potential for generalization for the previously unseen relation detection.
* ### Team:
   * Alexander Belikov

***
### [Attention Reader]()
* ### Description:
     * We will try to reproduce the results in [this paper](https://arxiv.org/pdf/1606.02858.pdf)

* ### Team:
   * Xiaoan Ding
   * Lang Yu