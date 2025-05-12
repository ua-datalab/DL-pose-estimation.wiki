# Welcome to the Deep Learning Pose Estimation Wiki!

<img src="https://images.squarespace-cdn.com/content/v1/57f6d51c9f74566f55ecf271/1588292233203-FD1DVKAQYNV2TU91CO7R/ke17ZwdGBToddI8pDm48kIX24IsDPzy6M4KUaihfICJZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZamWLI2zvYWH8K3-s_4yszcp2ryTI0HqTOaaUohrI8PIxtGUdkzp028KVNnpOijF3PweOM5su6FUQHO6Wkh72Nw/dlc_eco.gif?format=1000w" width=640>

***

**Workshop coordinators**: Nirav Merchant and Carlos Lizárraga. Data Science Institute, University of Arizona.

***

## Animal Pose Estimation using Deep Learning tools

Tracking animal behavior noninvasively is crucial for many scientific fields. Extracting [animal poses](https://en.wikipedia.org/wiki/Pose_tracking) without markers is essential in biomechanics, genetics, ethology, and neuroscience but challenging in dynamic backgrounds. 

***

### DeepLabCut

We introduced [_DeepLabCut_](https://www.mackenziemathislab.org/deeplabcut), an open-source toolbox that adapts a [human pose-estimation algorithm](https://en.wikipedia.org/wiki/3D_pose_estimation), allowing users to train a [neural network](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)) with minimal data to track features accurately. Our updated Python package includes new features like [GUIs](https://en.wikipedia.org/wiki/Graphical_user_interface), performance improvements, and [active-learning-based](https://en.wikipedia.org/wiki/Active_learning) refinement. We offer a step-by-step guide for creating a reusable analysis [pipeline](https://en.wikipedia.org/wiki/Pipeline_(computing)) with a [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit) in 1–12 hours. Additionally, [Docker](https://en.wikipedia.org/wiki/Docker_(software)) environments and [Jupyter Notebooks](https://en.wikipedia.org/wiki/Project_Jupyter) are available for cloud resources like [Google Colaboratory](https://colab.research.google.com/) or [CyVerse Discovery Environment](https://de.cyverse.org/).

_DeepLabCut_ offers tools to create annotated [training sets](https://en.wikipedia.org/wiki/Training,_validation,_and_test_data_sets), train feature detectors, and analyze behavioral videos. It is used with mice, zebrafish, flies, and even rare subjects like babies and cheetahs.

#### DeepLabCut resources

You can find a list of _DeepLabCut_ resources to learn how to use it.

* [Main Github](https://github.com/DeepLabCut/DeepLabCut)
* [DeepLabCut Documentation](https://deeplabcut.github.io/DeepLabCut/README.html)
* [Docs 1: Beginners Guide](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/beginner-guides/beginners-guide.md)
* [Docs 2: Manage Project](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/beginner-guides/manage-project.md)
* [Docs 3: Labeling GUI](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/beginner-guides/labeling.md)
* [Docs 4: Neural Network training and evaluation in the GUI](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/beginner-guides/Training-Evaluation.md)
* [Docs 5: Video Analysis with DeepLabCut](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/beginner-guides/video-analysis.md)
* [Docs: User Overview](https://github.com/DeepLabCut/DeepLabCut/blob/main/docs/UseOverviewGuide.md)
* [Workshop materials](https://github.com/DeepLabCut/DeepLabCut-Workshop-Materials)
* [AmadeusGPT](https://github.com/AdaptiveMotorControlLab/AmadeusGPT). AmadeusGPT is a natural language interface that turns natural language descriptions of behaviors into machine-executable code.

***

### SLEAP (Social LEAP Estimates Animal Poses)

[**SLEAP**](https://sleap.ai/) is an open-source, deep learning-based framework for multi-animal pose tracking [Pereira et al., Nature Methods, 2022](https://www.nature.com/articles/s41592-022-01426-1). The software can track any type and number of animals while providing an advanced GUI for active learning and proofreading of labels.

**SLEAP Features**

- Simple one-line installation compatible with all operating systems
- Specialized GUI with human-in-the-loop workflow for efficient large-scale dataset labeling
- Single- and multi-animal pose estimation using *top-down* and *bottom-up* training approaches
- State-of-the-art pretrained and customizable neural networks that achieve *accurate predictions* with *minimal* labels
- Rapid training: 15–60 minutes on a single GPU for typical datasets
- High-speed inference: up to 600+ FPS for batch processing, under 10ms latency for real-time applications
- Remote training/inference workflow support (enabling SLEAP usage without GPUs)
- Flexible developer API for building integrated apps and customization

#### SLEAP Resources

Here is a list of learning resources about SLEAP 

* [Main Github](https://github.com/talmolab/sleap)
* [SLEAP Installation](https://sleap.ai/installation.html)
* [SLEAP Tutorial](https://sleap.ai/tutorials/tutorial.html)
* [SLEAP Guides](https://sleap.ai/guides/index.html)
* [SLEAP Notebooks](https://sleap.ai/notebooks/index.html)
* [SLEAP ChatGPT Assistant](https://chatgpt.com/g/g-ItAvSO3id-sleap-assistant)



***

### Background and Relevance: DeepLabCut for Video Pose Analysis

**The Problem of Pose Estimation**: Understanding how animals and humans move is crucial in various fields, from biology and neuroscience to sports science and [human-computer interaction](https://en.wikipedia.org/wiki/Human%E2%80%93computer_interaction). Extracting [pose information](https://en.wikipedia.org/wiki/Pose_tracking) (body part locations) from video data is a challenging task known as [pose estimation](https://en.wikipedia.org/wiki/3D_pose_estimation). Traditional methods rely on handcrafted features and are often complex and domain-specific.

**Deep Learning Revolutionizes Pose Estimation**: [Deep learning](https://en.wikipedia.org/wiki/Deep_learning) approaches, particularly [convolutional neural networks (CNNs)](https://en.wikipedia.org/wiki/Convolutional_neural_network), have revolutionized pose estimation. CNNs can automatically learn relevant features from images, leading to more accurate and robust pose estimation. However, building and training deep learning models from scratch requires significant expertise and computational resources.

**DeepLabCut: A User-Friendly Deep Learning Toolbox for Pose Estimation**

[_DeepLabCut_](https://deeplabcut.github.io/DeepLabCut/README.html) is a user-friendly, open-source toolbox specifically designed for animal pose estimation using deep learning. It simplifies the process by providing tools for data collection, annotation, training, and analysis. 

The _DeepLabCut_ library offers several advantages:

* **Reduced Coding Burden**: _DeepLabCut_ eliminates the need to build complex deep learning pipelines from scratch. Users can focus on data preparation and customizing training configurations.
* **Streamlined Workflow**: _DeepLabCut_ offers a structured workflow for pose estimation projects. It guides users through data collection, annotation, training, and evaluation stages.
* **Built-in Functionality**: _DeepLabCut_ provides functionalities for data pre-processing, model training, evaluation, and video analysis. This reduces the need for external libraries and simplifies project development.

***

## Expected Study Cases: Exploring Animal and Human Movement

This learning plan leverages _DeepLabCut_ to explore video pose analysis. Here are some potential study cases:

* **Animal Behavior Analysis**: The participants can analyze animal behavior in videos, such as tracking limb movements in walking insects or quantifying head orientation in freely behaving rodents.
* **Human Motion Capture**: _DeepLabCut_ can be used for basic human motion capture tasks, like tracking body part movements during exercise routines or analyzing simple gestures.
* **Object Pose Estimation**: While _DeepLabCut_ is primarily designed for animal and human pose estimation, it can be adapted for simpler object pose estimation tasks. For instance, participants could track the orientation of a toy car in a video.

By working with _DeepLabCut_, participants gain practical experience with deep learning applications in pose estimation while exploring animal or human movement in videos. This project provides a foundation for further exploration of deep learning techniques in [computer vision](https://en.wikipedia.org/wiki/Computer_vision) tasks.

***


## :blue_book: Learning Plan: Leveraging DeepLabCut for Video Pose Analysis (5 Weeks)

This plan guides participants to leverage the _DeepLabCut_ toolbox for building a video pose estimation system.

**Target Audience**: Participants with basic [Python programming](https://en.wikipedia.org/wiki/Python_(programming_language)) knowledge and an interest in [deep learning](https://en.wikipedia.org/wiki/Deep_learning) and [computer vision](https://en.wikipedia.org/wiki/Computer_vision).

***


**Activities Plan**:

* [**Week 0**: Getting Ready](https://github.com/ua-datalab/DL-pose-estimation/wiki/Week-0:-Getting-ready)
* [**Week 1**: DeepLabCut Introduction and Environment Setup](https://github.com/ua-datalab/DL-pose-estimation/wiki/Week-1:-DeepLabCut-Introduction-and-Environment-Setup).
* [**Week 2**: Data Collection and Annotation with DeepLabCut](https://github.com/ua-datalab/DL-pose-estimation/wiki/Week-2:-Data-Collection-and-Annotation-with-DeepLabCut).
* [**Week 3**: DeepLabCut Training and Evaluation](https://github.com/ua-datalab/DL-pose-estimation/wiki/Week-3:-DeepLabCut-Training-and-Evaluation).
* [**Week 4**: Video Analysis and Refinement](https://github.com/ua-datalab/DL-pose-estimation/wiki/Week-4:-Video-Analysis-and-Refinement).

***

This plan leverages _DeepLabCut_'s capabilities, reducing the need for the participants to build a model from scratch. It focuses on practical application and encourages exploration of DeepLabCut's features.

Remember, this is a flexible framework. Adapt it based on participant progress, chosen complexity, and DeepLabCut's latest functionalities.

***





## Other Pose Estimation Software Tools

### Animal Pose Estimation and Tracking

* [**DeepPoseKit**](https://github.com/jgraving/DeepPoseKit) (5 years old). DeepPoseKit is a software toolkit with a high-level API for 2D pose estimation for a single animal of user-defined keypoints using deep learning. 
* [**Anti-Drift Pose Tracker (ADPT)**](https://github.com/tangguoling/ADPT). A transformer-based network for robust animal pose estimation cross-species. ADPT significantly reduces body point drifting in animal pose estimation and outperforms existing deep learning methods such as [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut), [SLEAP](https://github.com/talmolab/sleap), and [DeepPoseKit](https://github.com/jgraving/DeepPoseKit).
* [**Diplomat**](https://diplomattrack.org). Deep Learning-Based Identity Preserving Labeled-Object Multi-Animal Tracking


### Human Pose Estimation
* [**AlphaPose**](https://github.com/MVIG-SJTU/AlphaPose). An accurate multi-person pose estimator, which is the first open-source system that achieves 70+ mAP (75 mAP) on COCO dataset and 80+ mAP (82.1 mAP) on MPII dataset.
* [**OpenPose**](https://github.com/CMU-Perceptual-Computing-Lab/openpose). First real-time multi-person system to jointly detect human body, hand, facial, and foot keypoints (in total 135 keypoints) on single images.


***

## Related references

* [Keypoint-MoSeq: parsing behavior by linking point tracking to pose dynamics](https://www.nature.com/articles/s41592-024-02318-2)
* [Lightning Pose: improved animal pose estimation via semi-supervised learning, Bayesian ensembling and cloud-native open-source tools](https://www.nature.com/articles/s41592-024-02319-1)
* [SLEAP: A deep learning system for multi-animal pose tracking](https://www.nature.com/articles/s41592-022-01426-1?fromPaywallRec=false)
* [SuperAnimal pretrained pose estimation models for behavioral analysis](https://www.nature.com/articles/s41467-024-48792-2) 
* [Using DeepLabCut for 3D markerless pose estimation across species and behaviors](https://www.nature.com/articles/s41596-019-0176-0)

***

Created: 07/13/2024 (C. Lizárraga)

Updated: 02/17/2025 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)