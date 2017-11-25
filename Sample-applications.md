This page enlists the sample applications that come with the framework, including their download links and source code locations. To see a version of this page with a better interface, please see [http://accord-framework.net/samples.html](http://accord-framework.net/samples.html).

Table of Contents
=================

  * [Audio](#audio)
    * [Audio beat detector](#audio-beat-detector)
    * [Spectrum analyzer (Fourier)](#spectrum-analyzer-fourier)
    * [Wave Recorder](#wave-recorder)
  * [Fuzzy](#fuzzy)
    * [Robot (inference)](#robot-inference)
    * [Sets (fuzzy, linguistic)](#sets-fuzzy-linguistic))
  * [Genetics](#genetics)
    * [Genetic Programming](#genetic-programming)
    * [Traveling Salesman (GP)](#traveling-salesman-gp)
  * [Imaging](#imaging)
    * [Classification (Bag-of-Words and SVM)](#classification-bag-of-words-and-svm)
    * [Corners detection (FAST)](#corners-detection-fast)
    * [Corners detection (Harris)](#corners-detection-harris)
    * [Corners detection (SURF)](#corners-detection-surf)
    * [Image stitching (FREAK)](#image-stitching-freak)
    * [Image stitching (Harris)](#image-stitching-harris)
    * [Image stitching (SURF)](#image-stitching-surf)
    * [Hough transform](#hough-transform)
    * [Image viewer](#image-viewer)
    * [Image filters](#image-filters)
    * [Pose estimation (POSIT)](#pose-estimation-posit)
    * [Texture](#texture)
    * [Shape detection](#shape-detection)
    * [Blobs detection](#blobs-detection)
    * [Wavelets](#wavelets)
  * [Machine Learning](#machine-learning)
    * [Animat (QLearning and Sarsa)](#animat-qlearning-and-sarsa)
    * [RANdom SAmple Consensus (RANSAC)](#random-sample-consensus-ransac)
    * [Gestures (Dynamic Time Warping SVMs)](#gestures-dynamic-time-warping-svms)
    * [Handwriting (Multi-class SVM)](#handwriting-multi-class-svm)
    * [Classification (Kernel SVMs)](#classification-kernel-svms)
    * [Classification (Naive Bayes)](#classification-naive-bayes)
    * [Classification (Decision Trees)](#classification-decision-trees)
    * [Regression (Kernel SVM)](#regression-kernel-svm)
    * [Clustering (K-Means and MeanShift)](#clustering-k-means-and-meanshift)
    * [Clustering (Gaussian Mixture Models)](#clustering-gaussian-mixture-models)
    * [Liblinear (Linear SVMs)](#liblinear-linear-svms)
    * [Feature Selection (L1-regularized Logistic SVMs)](#feature-selection-l1-regularized-logistic-svms)
  * [Mathematics](#mathematics)
    * [Matrices](#Matrices)
    * [Pose Coordinates](#pose-coordinates-posit)
    * [Quadratic Programming (QP) Solver](#quadratic-programming-qp-solver)
    * [Denavit-Hartenberg Kinematics](#denavit-hartenberg-kinematics)
  * [Neuro](#neuro)
    * [Classification (Levenberg-Marquardt)](#classification-levenberg-marquardt)
    * [Deep Belief Networks and Boltzmann Machines](#deep-belief-networks-and-boltzmann-machines)    
    * [Perceptron](#perceptron)
    * [Levenberg-Marquardt](#levenberg-marquardt)
    * [Resilient Backpropagation (RProp)](#resilient-backpropagation-rprop)
    * [Self-Organizing Maps (SOM)](#self-organizing-maps-som)
    * [Traveling Salesman (SOM)](#traveling-salesman-som)
  * [Statistics](#statistics)
    * [Handwriting recognition (KDA)](#handwriting-recognition-kda)
    * [Hidden Markov Models](#hidden-markov-models)
    * [Kernel Discriminant Analysis (KDA)](#kernel-discriminant-analysis-kda)
    * [Kernel Principal Component Analysis (KPCA)](#kernel-principal-component-analysis-kpca)
    * [Linear Discriminant Analysis (LDA)](#linear-discriminant-analysis-lda)
    * [Principal Component Analysis (PCA)](#principal-component-analysis-pca)
    * [Independent Component Analysis (ICA)](#independent-component-analysis-ica)
    * [Partial Least Squares (PLS)](#partial-least-squares-pls)
    * [Linear and Logistic Regression Analysis](#linear-and-logistic-regression-analysis)
    * [Multinomial Logistic Regression Analysis](#multinomial-logistic-regression-analysis)
    * [Eigenfaces (PCA)](#eigenfaces-pca)
    * [Receiver Operating Characteristic (ROC) Curves](#receiver-operating-characteristic-roc-curves)
    * [Cox's Proportional Hazards](#coxs-proportional-hazards)
    * [Mouse Gesture Recognition](#mouse-gesture-recognition)
    * [Filters](#filters-tables)
    * [Statistics Workbench](#statistics-workbench-distributions)
  * [Unity](#unity)
    * [Unity sample application](#unity-sample-application)
  * [Video](#video)
    * [Kinect Capture](#kinect-capture)
    * [Snapshot Maker](#snapshot-maker)
    * [Two Cameras](#two-cameras)
    * [Video Player](#video-player)
    * [Ximea Sample](#ximea-sample)
    * [Screencast Capture Lite](#screencast-capture-lite)
  * [Vision](#vision)
    * [Face Detection (Haar object detector)](#face-detection-haar-object-detector)
    * [Face Tracking (Camshift)](#face-tracking-camshift)
    * [Head-based Controller](#head-based-controller)
    * [Color glove segmentation and tracking](#color-glove-segmentation-and-tracking)
    * [Motion detector](#motion-detector)








# Audio

## Audio beat detector

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYKFq5bbVUucFUBiQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Audio/Beat%20detection)

A simple beat detector that listens to an input device and tries to detect peaks in the audio signal. It is a statistics-based beat detector in the sense it searches local energy peaks which may contain a beat.

[![Audio beat detector and metronome sample application](http://accord-framework.net/images/samples/accord-audio-tempodetector.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYKFq5bbVUucFUBiQ)<br /><sub>Audio beat detector and metronome.</sub>


## Spectrum analyzer (Fourier)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYMo_t0DVpY-1tOHw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Audio/Fourier%20(FFT))

The Fourier sample application shows how to capture sounds from a capture device (such as a microphone jack) using the Accord.NET Framework. The signal can be analyzed, processed and transformed using the framework's Fourier and Hilbert transform functions.

[![Fourier spectrum analyzer sample application](http://accord-framework.net/images/samples/accord-audio-fourier.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYMo_t0DVpY-1tOHw)<br /><sub>Fourier spectrum analyzer sample application</sub>


## Wave Recorder

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYNxBPIMWUIoi2NoA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Audio/Recorder)

The Wave Recorder sample application demonstrates how to use the [IAudioOutput](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioOutput.htm) and [IAudioSource](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioSource.htm) interfaces to capture and output sound. This is just a sample application, however. The intent of the framework is not to allow building of audio players, but to support the use of audio signals in machine learning and statistics experiments.

[![Wave recorder sample application](http://accord-framework.net/images/samples/accord-audio-recording.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYNxBPIMWUIoi2NoA)<br /><sub>Wave recorder sample application.</sub>











# Fuzzy

## Robot (Inference)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYIjvUqTs-vGVjyRw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Fuzzy/Robot%20(Inference))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYIjvUqTs-vGVjyRw"><img src="http://accord-framework.net/images/samples/accord-fuzzy-inference.png" width="400" alt="Robot navigation - inference" /></a> 
<br /><sub>Robot navigation using Fuzzy logic sample application.</sub>


## Sets (Fuzzy, Linguistic)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoIptAs5i23ASkuNhdA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Fuzzy/Sets%20(Fuzzy%2C%20Linguistic))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoIptAs5i23ASkuNhdA"><img src="http://accord-framework.net/images/samples/accord-fuzzy-sets.png" width="400" alt="Fuzzy sets sample application" /></a> 
<br /><sub>Fuzzy logic sample application.</sub>





# Genetics

## Genetic Programming
 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYJ2jSXDKvzvxcMgQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Genetic/Genetic%20Programming)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYJ2jSXDKvzvxcMgQ"><img src="http://accord-framework.net/images/samples/accord-genetic-programming.png" width="400" alt="Genetic programming sample application" /></a> 
<br /><sub>Genetic programming sample application.</sub>





## Traveling Salesman (GP)
 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYOGK89tt0lBJn55g)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Genetic/Travelling%20Salesman%20(GP))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYOGK89tt0lBJn55g"><img src="http://accord-framework.net/images/samples/accord-genetic-traveling-salesman.png" width="400" alt="Travelling salesman with Genetic programming" /></a> 
<br /><sub>Travelling salesman with Genetic programming.</sub>












# Imaging

## Classification (Bag-of-Words and SVM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZcclFYX60m8DasfQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Clustering%20(K-Means))

Shows how to perform image classification using the [Bag-of-Visual-Words (BoW)](http://accord-framework.net/docs/html/T_Accord_Imaging_BagOfVisualWords.htm) model
with [SURF features](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm) and the [Binary Split algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_BinarySplit.htm).

The BoW model is used to transform the many SURF feature points in a image in a single, fixed-length feature vector. The feature vector is then used to train [Support Vector Machines (SVMs)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm) using a [variety of kernels](http://accord-framework.net/docs/html/N_Accord_Statistics_Kernels.htm).

[![Image classification sample application](http://accord-framework.net/images/samples/accord-imaging-classification.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZcclFYX60m8DasfQ)<br /><sub>Image classification sample application.</sub>

[![SURF features extracted from one of the images](http://accord-framework.net/images/samples/accord-imaging-classification-flower.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZcclFYX60m8DasfQ)<br /><sub>SURF features extracted from one of the images.</sub>


## Corners detection (FAST)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYPZ_SZwtthvUuWJQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Corners%20(FAST))

The FAST sample application demonstrates how to perform corners detection using the [FAST corners detector](http://accord-framework.net/docs/html/T_Accord_Imaging_FastCornersDetector.htm). As the name implies, the FAST  detector is one of the fastest corners detectors available.

[![Corner point detection with the FAST algorithm](http://accord-framework.net/images/samples/accord-imaging-fast.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYPZ_SZwtthvUuWJQ)<br /><sub>Corner point detection with the FAST algorithm.</sub>

The current code is based on the excellent [Edward Rosten's implementation](http://www.edwardrosten.com/work/fast.html), and is dual licensed under the [permissive BSD license](http://en.wikipedia.org/wiki/BSD_licenses).


## Corners detection (Harris)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYRL8WyStfgPHKCYA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Corners%20(Harris))

The Harris sample application demonstrates how to perform corners detection using the [Harris algorithm](http://crsouza.blogspot.com/2010/05/harris-corners-detector-in-c.html).

[![Corner point detection with the Harris algorithm](http://accord-framework.net/images/samples/accord-imaging-harris.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYRL8WyStfgPHKCYA)<br /><sub>Corner point detection with the Harris algorithm.</sub>

The current implementation supports both [Harris and Nobel corner measures](http://accord-framework.net/docs/html/T_Accord_Imaging_HarrisCornerMeasure.htm). Harris can be enabled by checking the checkbox next to the ''k'' parameter, which is only needed for Harris. The Nobel measure does not require setting any parameters.

A suitable choice for the threshold parameter when using Harris measure may range around 10,000 to 30,000, while when using Nobel it may range around 20 to 100. Best sigma values are usually higher than 0.3 and lesser than 5.0.


## Corners detection (SURF)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYS8yRj1iR09cKiMg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Corners%20(SURF))

The SURF sample application shows how to use the [Speeded-Up Robust Features (SURF) Detector](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm).

[![Interest point detection with the SURF algorithm](http://accord-framework.net/images/samples/accord-imaging-surf.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYS8yRj1iR09cKiMg)<br /><sub>Interest point detection and description with the SURF algorithm.</sub>

The current implementation is based on the excellent [OpenSURF library](http://www.chrisevansdev.com/computer-vision-opensurf.html) by Christopher Evans. The framework version, however, comes with further performance optimizations.


## Blobs detection

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYQdS2uoBpxVp-moA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Detection%20(Blobs))


The Detection (blobs) sample application shows how to use the [BlobCounter](http://accord-framework.net/docs/html/T_Accord_Imaging_BlobCounter.htm), [Blob](http://accord-framework.net/docs/html/T_Accord_Imaging_Blob.htm) and [GrahamConvexHull classes](http://accord-framework.net/docs/html/T_Accord_Math_Geometry_GrahamConvexHull.htm) to obtain the shapes of different objects in an input image.

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYQdS2uoBpxVp-moA"><img src="http://accord-framework.net/images/samples/accord-imaging-blobs.png" width="400" alt="Blobs identification with the BlobCounter class" /></a> 
<br /><sub>Blobs identification with the BlobCounter class.</sub>



## Shape detection

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYTkKk4qUNJHM9ZAw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Detection%20(Shape))

The Detection (shapes) sample application shows how to use the [SimpleShapeChecker](http://accord-framework.net/docs/html/T_Accord_Math_Geometry_SimpleShapeChecker.htm) to obtain the shapes of different objects in an input image.

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYTkKk4qUNJHM9ZAw"><img src="http://accord-framework.net/images/samples/accord-imaging-shapes.png" width="400" alt="Shape identification with the SimpleShapeChecker class" /></a> 
<br /><sub>Object shape detection through blob identification.</sub>



## Image filters

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYWzQs0dNEq1OOgiA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Filters%20(Images))

The image filters sample application shows how to use the [more than 80 image filters currently available at Accord.Imaging.Fitlers](http://accord-framework.net/docs/html/N_Accord_Imaging_Filters.htm).

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYTkKk4qUNJHM9ZAw"><img src="http://accord-framework.net/images/samples/accord-imaging-filters.png" width="400" alt="Image filtering with the Accord.Imaging.Filters namespace" /></a> 
<br /><sub>Image filter applications.</sub>


## Hough Transform

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYUZRXpxMoLzoYaDQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Hough%20Transform)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYYnHYopCgI3uTDbQ"><img src="http://accord-framework.net/images/samples/accord-imaging-hough.png" width="400" alt="Hough transform for straight line and/or circle detection" /></a> 
<br /><sub>Hough transform for straight line and/or circle detection.</sub>


## Image Viewer

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYV-_drfQWUgjJjcA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Image%20Viewer)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYYnHYopCgI3uTDbQ"><img src="http://accord-framework.net/images/samples/accord-imaging-image-viewer.png" width="400" alt="Image viewer sample application" /></a> 
<br /><sub>Image viewer sample application.</sub>



## Image stitching (FREAK)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYYnHYopCgI3uTDbQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Panorama%20(FREAK))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [FREAK feature detector](http://accord-framework.net/docs/html/T_Accord_Imaging_FastRetinaKeypointDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [k-nearest neighbor matching](http://accord-framework.net/docs/html/T_Accord_Imaging_KNearestNeighborMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using the FREAK feature detection and extraction algorithm.](http://accord-framework.net/images/samples/accord-imaging-panorama-freak.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYYnHYopCgI3uTDbQ)<br /><sub>Image stitching using the FREAK feature detection and extraction algorithm.</sub>


## Image stitching (Harris)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYaZiAQJhWuOWPDqw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Panorama%20(Harris))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [Harris corners detector](http://accord-framework.net/docs/html/T_Accord_Imaging_HarrisCornersDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [correlation window matching](http://accord-framework.net/docs/html/T_Accord_Imaging_CorrelationMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using Harris corners detection and correlation matching.](http://accord-framework.net/images/samples/accord-imaging-panorama-harris.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYaZiAQJhWuOWPDqw)<br /><sub>Image stitching using Harris corners detection and correlation matching.</sub>

For more details about the method, please be sure to read the accompanying article on how to perform [automatic image stitching by interest point matching in C#](http://www.codeproject.com/Articles/95453/Automatic-Image-Stitching-with-Accord-NET).


## Image stitching (SURF)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYeOA4wERsoD_TJDA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Panorama%20(SURF))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [SURF feature detector](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [k-nearest neighbor matching](http://accord-framework.net/docs/html/T_Accord_Imaging_KNearestNeighborMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using SURF features and k-nearest neighbor matching.](http://accord-framework.net/images/samples/accord-imaging-panorama-surf.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoIpozWUHmUDHoYCnAg)<br /><sub>Image stitching using SURF features and k-nearest neighbor matching.</sub>




## Pose Estimation (POSIT)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYZrgyLbdkUICMCiA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Pose%20Estimation%20(POSIT))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYZrgyLbdkUICMCiA"><img src="http://accord-framework.net/images/samples/accord-imaging-pose-estimation-posit.png" width="400" alt="Pose estimation with POSIT and coplanar POSIT algorithms" /></a> 
<br /><sub>Pose estimation with POSIT and coplanar POSIT algorithms.</sub>



## Texture

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYXyZHJgICUyXtxxA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Texture)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYXyZHJgICUyXtxxA"><img src="http://accord-framework.net/images/samples/accord-imaging-textures.png" width="400" alt="Texture generation" /></a> 
<br /><sub>Texture generation.</sub>



## Wavelets

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYcGucTvgABcA_tOQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Imaging/Wavelets)

The Wavelet sample application shows how to use the [Wavelet transform filter](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_WaveletTransform.htm) to process images using [wavelet transforms](http://accord-framework.net/docs/html/N_Accord_Math_Wavelets.htm) such as the [Haar](http://accord-framework.net/docs/html/T_Accord_Math_Wavelets_Haar.htm) and [CDF9/7](http://accord-framework.net/docs/html/T_Accord_Math_Wavelets_CDF97.htm).

[![Wavelets sample application.](http://accord-framework.net/images/samples/accord-imaging-wavelets.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYcGucTvgABcA_tOQ)<br /><sub>Wavelets sample application.</sub>





# Machine Learning

## Animat (QLearning and Sarsa)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYbSpSs3w0i__dgIA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Animat)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw"><img src="http://accord-framework.net/images/samples/accord-machinelearning-animat.png" width="400" alt="Animat example for QLearning and Sarsa" /></a> 
<br /><sub>Animat example for QLearning and Sarsa.</sub>



## Classification (Kernel SVMs)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Classification%20(SVMs))

This sample application shows how to use [Kernel Support Vector Machines (kSVMs)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_KernelSupportVectorMachine.htm) to solve a classification problem. The sample application comes with default sample data with can be loaded in the File -> Open menu.

[![Data classification with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-classification-svm-1.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw)<br /><sub>Sample nonlinear problem.</sub>

After a sample data has been loaded, one can configure the settings and create a learning machine in the second tab. The picture below shows the decision surface for the Ying-Yang classification data generated by a [heuristically](http://accord-framework.net/docs/html/M_Accord_Statistics_Kernels_Gaussian_Estimate.htm) initialized [Gaussian-kernel](http://accord-framework.net/docs/html/T_Accord_Statistics_Kernels_Gaussian.htm) SVM after it has been trained using [Sequential Minimal Optimization (SMO)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimization.htm). The framework offers an [extensive list of kernel functions to choose from](http://accord-framework.net/docs/html/N_Accord_Statistics_Kernels.htm).

[![Data classification with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-classification-svm.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw)<br /><sub>Decision surface generated by a Gaussian SVM.</sub>

[![Sparse support vectors.](http://accord-framework.net/images/samples/accord-machinelearning-classification-svm-3.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw)<br /><sub>Sparse support vectors.</sub>

[![SVM Classification results](http://accord-framework.net/images/samples/accord-machinelearning-classification-svm-4.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYdur5_4-s-TyjzIw)<br /><sub>SVM Classification results.</sub>


## Clustering (Gaussian Mixture Models)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYfhluV6m5Xj3jw3w)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Clustering%20(GMM))

This sample application shows how to use [Gaussian Mixture Models](http://accord-framework.net/docs/html/T_Accord_MachineLearning_GaussianMixtureModel.htm) to perform clustering and classification using soft-decision margins.

[![Clustering data with GMMs](http://accord-framework.net/images/samples/accord-machinelearning-clustering-gmm.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYfhluV6m5Xj3jw3w)<br /><sub>Clustering data with GMMs.</sub>


## Clustering (K-Means and MeanShift for color clustering)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYgsNszvSjWpHAuEA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Clustering%20(K-Means))

This sample application shows how to use the [K-Means clustering algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_KMeans.htm) and the [mean shift clustering algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_MeanShift.htm) to perform [color clustering](http://crsouza.blogspot.com.br/2010/10/k-means-clustering.html), reducing the number of distinct colors in a given image.

[![Color clustering with K-Means and MeanShift](http://accord-framework.net/images/samples/accord-machinelearning-clustering-meanshift-kmeans.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYgsNszvSjWpHAuEA)<br /><sub>Color clustering with K-Means and MeanShift.</sub>


## Clustering 2D (K-Means, Mean-Shift, GMM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYhQI9vtCbvT4G7Gg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Clustering%202D%20(K-Means%2C%20MeanShift%2C%20GMM))

This sample application shows how to use the [K-Means](http://accord-framework.net/docs/html/T_Accord_MachineLearning_KMeans.htm), [MeanShift](http://accord-framework.net/docs/html/T_Accord_MachineLearning_MeanShift.htm), or [Gaussian Mixture Models](http://accord-framework.net/docs/html/T_Accord_MachineLearning_GaussianMixtureModel.htm) to perform clustering of data points in a 2D space.


<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYgsNszvSjWpHAuEA"><img src="http://accord-framework.net/images/samples/accord-machinelearning-clustering-2d.png" width="400" alt="Data clustering with K-Means, MeanShift and GMMs" /></a> 
<br /><sub>Data clustering with K-Means, MeanShift and GMMs.</sub>


## Classification (Decision Trees)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYisQ0k_oH3aLHGzg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Decision%20Trees)

The Decision Trees sample application demonstrates how to create and use Decision Trees in C#. Decision trees are simple predictive models which map input attributes to a target value using simple conditional rules. Trees are commonly used in problems whose solutions must be readily understandable or explainable by humans, such as in computer-aided diagnostics and credit analysis. 

Here is a [detailed explanation on Decision Trees](http://crsouza.com/2012/01/decision-trees-in-c.html).

[![Data classification with decision trees](http://accord-framework.net/images/samples/accord-machinelearning-classification-trees.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoIpVAKyIrSl89VE5Yw)<br /><sub>Data classification with Decision Trees.</sub>


## Feature Selection (L1-regularized Logistic SVMs)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYjyngVTaPNFcFfmA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Feature%20Selection%20(SVMs))

Feature selection using sparse L1-regularized logistic support vector machines. This sample application shows how to create special linear SVMs with logistic functions to perform feature selection.

[![A problem that can be perfectly separated using only X.](http://accord-framework.net/images/samples/accord-machinelearning-feature-selection.png)](accord-machinelearning-feature-selection-(svms))<br /><sub>A problem that can be perfectly separated using only X.</sub>

[![The machine accurately says that X is the most important feature.](http://accord-framework.net/images/samples/accord-machinelearning-feature-selection-2.png)](accord-machinelearning-feature-selection-(svms))<br /><sub>The machine accurately says that X is the most important feature.</sub>


## RANdom SAmple Consensus (RANSAC)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYk6WH7bZ_Fnx3tpg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Fitting%20(RANSAC))

This sample application shows how to use the [Random Sample Consensus (RANSAC)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_RANSAC_1.htm) algorithm to fit [linear regression models](http://accord-framework.net/docs/html/N_Accord_Statistics_Models_Regression_Linear.htm). The algorithm works with any model or function, producing a robust version of the model which is less sensitive to outliers. Here is a [detailed explanation on how RANSAC works](http://crsouza.com/2010/06/random-sample-consensus-ransac-in-c.html).


[![Robust linear estimation with RANSAC](http://accord-framework.net/images/samples/accord-machinelearning-ransac.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYk6WH7bZ_Fnx3tpg)<br /><sub>Robust linear estimation with RANSAC.</sub>


## Gestures (Dynamic Time Warping SVMs)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYlmCe5rdKfhxT5MQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Gestures%20(SVMs))

Demonstrates how to use Support Vector Machines (SVMs) with the Dynamic Time Warping (DTW) kernel to recognize sequences of discrete observations.

[![Dynamic Time Warping sample application](http://accord-framework.net/images/samples/accord-machinelearning-gestures-svm.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYlmCe5rdKfhxT5MQ) 


## Handwriting (Multi-class SVM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYmDj1xkoRRAYKEig)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Handwriting%20(K-Means))

This sample application shows how to teach [Multi-class Support Vector Machines](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm) using [Sequential Minimal Optimization](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimization.htm) to recognize handwritten digits from the UCI's Optdigits dataset.

[![Handwritten digits recognition with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-handwriting-svm.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYmDj1xkoRRAYKEig)<br /><sub>Handwritten digits recognition with SVMs.</sub>


## Liblinear (Linear SVMs)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYptO2tXjOtFPEfkw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Liblinear%20(SVMs))

This sample application shows how to recreate the liblinear.exe command line application using the SVM algorithms provided by the framework. The framework can perform almost _all liblinear algorithms in C#_, except for one. Those include:
```
  0 — L2-regularized logistic regression (primal)
  1 – L2-regularized L2-loss support vector classification (dual) 
  2 — L2-regularized L2-loss support vector classification (primal) 
  3 — L2-regularized L1-loss support vector classification (dual) 
  4 –
  5 — L1-regularized L2-loss support vector classification
  6 — L1-regularized logistic regression 
  7 — L2-regularized logistic regression (dual) for regression 
  11 — L2-regularized L2-loss support vector regression (primal)
  12 — L2-regularized L2-loss support vector regression (dual)
  13 — L2-regularized L1-loss support vector regression (dual)
```
The framework can perform  also load to and from files stored in LibSVM's sparse format. This means it should be straightforward to create or learn your models using one tool and run it on the other, if that would be necessary. For example, given that Accord.NET can run on mobile applications, it is possible to create and learn your models in a computing grid using liblinear and then integrate it in your Windows Phone application by loading it in Accord.NET.

[![Liblinear in C#](http://accord-framework.net/images/samples/accord-machinelearning-liblinear.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYptO2tXjOtFPEfkw)<br /><sub>Pure C# liblinear application.</sub>


## Classification (Naive Bayes)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYokv3rDw-BOt2kBw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Naive%20Bayes)

This application shows how to use [Naive Bayes](http://accord-framework.net/docs/html/T_Accord_MachineLearning_Bayes_NaiveBayes.htm) for binary classification tasks.

[![Data classification with Naive Bayes](http://accord-framework.net/images/samples/accord-machinelearning-classification-nbayes.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYokv3rDw-BOt2kBw)<br /><sub>Data classification with Naive Bayes.</sub>


## Regression (Kernel SVM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYqcLZd236Z_BlIXg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/MachineLearning/Regression%20(SVMs))

Function regression using (Kernel) Support Vector Machines.

[![Function regression with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-regression-svm.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYqcLZd236Z_BlIXg)<br /><sub>Function regression with SVMs.</sub>



# Mathematics

## Matrices

* Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYn50q8w_nZ9Vzn3Q)
* Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Math/Matrices)

[![Matrix usage examples](http://accord-framework.net/images/samples/accord-math-matrixoperations-img.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYtjm_7EGcd1ic1HA)<br /><sub>Matrix usage examples.</sub>  

  
## Pose Coordinates (POSIT)

* Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYsF75VT6FX_AOvkg)
* Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Math/Pose%20Coordinates%20(POSIT))
  
[![Pose coordinates estimation using POSIT](http://accord-framework.net/images/samples/accord-math-pose-estimation-posit.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYtjm_7EGcd1ic1HA)<br /><sub>Pose coordinates estimation using POSIT.</sub>  


## Quadratic Programming / Goldfarb-Idnani (QP) Solver

* Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYtjm_7EGcd1ic1HA)
* Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Math/Solver%20(Goldfarb-Idnani))
  
Quadratic Programming (QP) problem solving using the dual method of Goldfarb and
Idnani. Translated from the original Fortran code by Berwin A. Turlach.

[![Quadratic Programming Solver](http://accord-framework.net/images/samples/accord-math-solver-(goldfarb-idnani).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYtjm_7EGcd1ic1HA)<br /><sub>Quadratic Programming Solver.</sub>  



## Denavit-Hartenberg Kinematics

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYrl22RsB-M_GZD8w)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Math/Kinematics)

Demonstrates how to use Denavit-Hartenberg parameters and equations to model kinematic chains.
    
[![Denavit-Hartenberg forward kinematics sample application.](http://accord-framework.net/images/samples/accord-math-denavit.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYrl22RsB-M_GZD8w)<br /><sub>Denavit-Hartenberg forward kinematics sample application.</sub>





# Neuro

## Classification (Levenberg-Marquardt)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYw_iPV36d-k-XRDA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Neuro/Levenberg-Marquardt)

This sample application shows how to use the Levenberg-Marquardt learning algorithm together with Bayesian regularization to teach a feed-forward neural network.

[![Levenberg-Marquardt neural network learning](http://img.youtube.com/vi/wHlhmP7nN9o/0.jpg)](http://www.youtube.com/watch?v=wHlhmP7nN9o)<br /><sub>Data classification with Neural Networks using the Levenberg-Marquardt algorithm with and without Bayesian regularization.</sub>


## Deep Belief Networks and Boltzmann Machines

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYuaRhhbISY31Z6Og)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Neuro/Deep%20Learning)

This sample application shows how to learn Deep Belief Networks using Restricted Boltzmann Machines and the Contrastive-Divergence algorithm. However, please note that this approach has been deprecated in favor of learning Deep Neural Networks with ReLU and BatchNorm directly using SGD.

[![Deep neural network learning](http://img.youtube.com/vi/m7dA86oyJvU/0.jpg)](http://www.youtube.com/watch?v=m7dA86oyJvU)<br /><sub>Deep neural network learning.</sub>


## Levenberg-Marquardt

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYyL_C8AtpjwMhbXQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Neuro/Levenberg-Marquardt)

An adaptation of the original AForge.NET Neuro sample applications to work with
Levenberg-Marquardt instead of Backpropagation. Includes solutions for approximation,
time-series prediction and the exclusive-or (XOR) problem using neural networks
trained by Levenberg-Marquardt. For more information regarding the method of Levenberg-Marquardt, please take a look on [Neural Network Learning by the Leveberg-Marquardt Algorithm with Bayesian Regularization](http://crsouza.blogspot.com.br/2009/11/neural-network-learning-by-levenberg_18.html).

[![Levenberg-Marquardt algorithm for Approximation, Time Series, and the XOR problems](http://accord-framework.net/images/samples/accord-neuro-levenberg-marquardt.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYyL_C8AtpjwMhbXQ)<br /><sub>Levenberg-Marquardt algorithm for Approximation, Time Series, and the XOR problems.</sub>


## Perceptron

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYxh47LtrIpUkbLig)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Neuro/Perceptron)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLYxh47LtrIpUkbLig"><img src="http://accord-framework.net/images/samples/accord-neuro-perceptron.png" width="400" alt="Delta rule learning, perceptron learning and multilayer perceptron learning" /></a> 
<br /><sub>Delta rule learning, perceptron learning and multilayer perceptron learning.</sub>




## Resilient Backpropagation (RProp)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLYzKcsLD6o-V5qqwg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Neuro/Resilient-Backpropagation)

An adaptation of the original AForge.NET Neuro sample applications to work with
Resilient Backpropagation instead of Backpropagation. Includes solutions for approximation, time-series prediction and the exclusive-or (XOR) problem using neural networks trained by Resilient Backpropagation.

[![RProp algorithm for Approximation, Time Series, and the XOR problems](http://accord-framework.net/images/samples/accord-neuro-resilient-backpropagation.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLYzKcsLD6o-V5qqwg)<br /><sub>RProp algorithm for Approximation, Time Series, and the XOR problems.</sub>


## Self-Organizing Maps (SOM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY0mgCZXRaHUPY59Q)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Neuro/Self-Organizing%20Maps%20(SOM))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLY0mgCZXRaHUPY59Q"><img src="http://accord-framework.net/images/samples/accord-neuro-clustering-som.png" width="400" alt="Color clustering using Self-Organizing Map Networks" /></a> 
<br /><sub>Color clustering using Self-Organizing Map Networks.</sub>


## Traveling Salesman (SOM)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY15YtTWM71tovBGA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Neuro/Travelling%20Salesman%20(SOM))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLY15YtTWM71tovBGA"><img src="http://accord-framework.net/images/samples/accord-neuro-travelling-salesman.png" width="400" alt="Delta rule learning, perceptron learning and multilayer perceptron learning" /></a> 
<br /><sub>Delta rule learning, perceptron learning and multilayer perceptron learning.</sub>










# Statistics

## Handwriting recognition (KDA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY_tGkhqggSarsjgQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Handwriting%20(KDA))

This sample application shows how to perform handwritten digit recognition using [Kernel Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_KernelDiscriminantAnalysis.htm) and [Linear Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LinearDiscriminantAnalysis.htm).

[![Recognition of handwritten digits with KDA](http://accord-framework.net/images/samples/accord-statistics-handwriting-(kda)-0.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY_tGkhqggSarsjgQ)

[![Recognition of handwritten digits with KDA](http://accord-framework.net/images/samples/accord-statistics-handwriting-(kda)-1.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY_tGkhqggSarsjgQ)

[![Recognition of handwritten digits with KDA](http://accord-framework.net/images/samples/accord-statistics-handwriting-(kda)-2.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY_tGkhqggSarsjgQ)

<sub>Handwritten digits with KDA sample application</sub>


## Filters (Tables)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY8AnTDcVBnLnLHag)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Filters)

[![DataTable filters](http://accord-framework.net/images/samples/accord-statistics-filters.png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY8AnTDcVBnLnLHag)


## Hidden Markov Models

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZC3Mdrt-8qhaJPjw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Gestures%20(HMMs))

Demonstrates how to use Hidden Markov Models (HMMs) and Accord.NET Markov Sequence
Classifiers to recognize sequences of discrete observations.

[![Hidden Markov Model sample application](http://accord-framework.net/images/samples/accord-statistics-sequences-(hmm).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZC3Mdrt-8qhaJPjw) 

<sub>Hidden Markov Model sample application</sub>


## Kernel Discriminant Analysis (KDA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY2JM9JSWcFWbKSuQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(KDA))

Sample application demonstrating how to use Kernel Discriminant Analysis (also known
as KDA, or *Non-linear (Multiple) Discriminant Analysis using Kernels*) to perform
non-linear transformation and classification. The sample datasets which can be used
in the application are available under the Resources folder in the main directory
of the application.

[![Kernel discriminant analysis](http://accord-framework.net/images/samples/accord-statistics-analysis-(kda).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY2JM9JSWcFWbKSuQ) 

<sub>Kernel discriminant analysis</sub>


## Kernel Principal Component Analysis (KPCA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY3QxDZK75Ar1pyyw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(KPCA))

Sample application demonstrating how to use Kernel Principal Component Analysis
(KPCA) to perform non-linear transformations and dimensionality reduction. The sample
datasets which can be used in the application are available under the Resources
folder in the main directory of the application.

[![Kernel principal component analysis](http://accord-framework.net/images/samples/accord-statistics-analysis-(pca).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY3QxDZK75Ar1pyyw) 

<sub>Kernel principal component analysis</sub>


## Linear Discriminant Analysis (LDA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY4bHwbCFZtBgqr8w)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(LDA))

Sample application demonstrating how to use Linear Discriminant Analysis (also known
as LDA, or *Fisher's (Multiple) Linear Discriminant Analysis*) to perform linear
transformations and classification. The sample datasets which can be used in the
application are available under the Resources folder in the main directory of the
application

[![Linear discriminant analysis](http://accord-framework.net/images/samples/accord-statistics-analysis-(lda).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY4bHwbCFZtBgqr8w) 

<sub>Linear discriminant analysis</sub>


## Principal Component Analysis (PCA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY5RUcwwxBk9HHPIA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(PCA))

Sample application demonstrating how to use Principal Component Analysis (PCA) to
perform linear transformations and dimensionality reduction. The sample datasets
which can be used in the application are available under the Resources folder in
the main directory of the application

[![Principal component analysis](http://accord-framework.net/images/samples/accord-statistics-analysis-(pca).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY5RUcwwxBk9HHPIA) 

<sub>Principal component analysis</sub>


## Independent Component Analysis (ICA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZFdMDabBvqidaOWA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(ICA))

Sample application demonstrating how to use Independent Component Analysis (ICA)
to perform blind source separation of audio signals. The audio is processed using
the Accord.Audio modules of the framework.

[![Independent component analysis for blind source separation](http://accord-framework.net/images/samples/accord-statistics-sound-demixing-(ica).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZFdMDabBvqidaOWA) 

<sub>Independent component analysis for blind source separation</sub>


## Partial Least Squares (PLS)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY6rt-8QENIBU6KCw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Analysis%20(PLS))

Demonstrates how to use Partial Least Squares to fit a (multiple and multivariate)
linear regression model from high-dimensionality data.

[![Partial Least Squares](http://accord-framework.net/images/samples/accord-statistics-analysis-(pls).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY6rt-8QENIBU6KCw) 

<sub>Partial least squares analysis</sub>


## Linear and Logistic Regression Analysis

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZBWlEVmZcg_P2m4w)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Regression%20(Linear%20and%20Logistic))
 
Sample application for creating and fitting Logistic Regression models. Also fits
a multiple linear regression model for comparison purposes, and performs chi-square
tests and computes Wald's statistics for the logistic regression coefficients.

[![Linear and logistic regression](http://accord-framework.net/images/samples/accord-statistics-regression-(linear-and-logistic).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZBWlEVmZcg_P2m4w)


## Multinomial Logistic Regression Analysis

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY7BDojROGrVjk1Hg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Classification%20(MLR))
 
Sample application demonstrating how to classify objects into different classes using Multinomial Logistic Regression Analsysis. Performs chi-square
tests and computes Wald's statistics for the logistic regression coefficients.

[![Multinomial Logistic Regression Analysis](http://accord-framework.net/images/samples/accord-statistics-classification-(mlr).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY7BDojROGrVjk1Hg)


## Eigenfaces (PCA)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY-usYVLQU7pmVfPw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Eigenfaces%20(PCA))

Sample application demonstrating how to use Principal Component Analysis (PCA) to perform image classification. The application implements the Eigenfaces technique to distinguish between depth images of human hands in different shapes.

[![Eigenfaces](http://accord-framework.net/images/samples/accord-statistics-eigenfaces-(pca).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLY-usYVLQU7pmVfPw) 

<sub>Principal component analysis</sub>


## Receiver Operating Characteristic (ROC) Curves

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZA6LPMYBGyRFEUzQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Performance%20(ROC))
 
Sample application demonstrating how to create and visualize Receiver-Operating
Characteristic Curves from a given set of results from a test or a classification
process.

[![ROC curve](http://accord-framework.net/images/samples/accord-statistics-regression-(linear-and-logistic).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZA6LPMYBGyRFEUzQ)


## Cox's Proportional Hazards

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZHTVD5MBupWZTOJQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Survival%20(Cox))
 
How to perform survival analysis using Cox's Proportional Hazards model for both
regression and prediction of time-censured data.

[![Cox Proportional Hazards](http://accord-framework.net/images/samples/accord-statistics-survival-(cox).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZHTVD5MBupWZTOJQ)


## Mouse Gesture Recognition

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLY9WJeA1E3rQt2ZyQ)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Statistics/Gestures%20(HMMs))
 
Learning and recognition of mouse gestures using hidden Markov model-based classifiers and Hidden Conditional Random Fields. Showcased in a series of CodeProject articles under the name *Sequence Classifiers in C#*.

[![Mouse gesture recognition with hidden Markov models](http://img.youtube.com/vi/jn6rjAf3HeQ/0.jpg)](http://www.youtube.com/watch?v=jn6rjAf3HeQ)

<sub>Mouse gesture recognition with hidden Markov models.</sub>


## Statistics Workbench (distributions)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZGEYOPJNzLJ__7Kg)
 * Browse the [source code](https://github.com/cesarsouza/statistics-workbench)
 
<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZGEYOPJNzLJ__7Kg"><img src="http://accord-framework.net/images/samples/accord-statistics-workbench.png" width="400" alt="Statistics Workbench, a sample application demonstrating all probability distributions available in the framework" /></a> 
<br /><sub>Statistics Workbench, a sample application demonstrating all probability distributions available in the framework.</sub>




# Unity

## Unity sample application

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZdMKENtO648ET0UQ)
 * Browse the source code

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZdMKENtO648ET0UQ"><img src="http://accord-framework.net/images/samples/accord-unity-unity.png" width="400" alt="Sample application demonstrating how to use the Accord.NET Framework in Unity" /></a> 
<br /><sub>Sample application demonstrating how to use the Accord.NET Framework in Unity.</sub>


# Video

## Kinect Capture (v1)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZRlH6wmNVruQDPqg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Video/Kinect%20Capture)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZRlH6wmNVruQDPqg"><img src="http://accord-framework.net/images/samples/accord-video-kinect.png" width="400" alt="Sample application demonstrating how to use the Accord.NET Framework in Unity" /></a> 
<br /><sub>Sample application demonstrating how to use the Accord.NET Framework in Unity.</sub>


## Snapshot Maker

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZTvxn2yVLHTlSQ3w)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Video/Snapshot%20Maker)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZRlH6wmNVruQDPqg"><img src="http://accord-framework.net/images/samples/accord-video-kinect.png" width="400" alt="Sample application demonstrating how to use the Accord.NET Framework in Unity" /></a> 
<br /><sub>Sample application demonstrating how to use the Accord.NET Framework in Unity.</sub>


## Two Cameras

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZSb4uR7x00i7dLdw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Video/Two%20Cameras)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZSb4uR7x00i7dLdw"><img src="http://accord-framework.net/images/samples/accord-video-two-cameras.png" width="400" alt="Sample application demonstrating how to record from two cameras at the same time using Accord.NET" /></a> 
<br /><sub>Sample application demonstrating how to record from two cameras at the same time using Accord.NET</sub>




## Video Player

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZUPSWSBw_HJLysKg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Video/Video%20Player)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZUPSWSBw_HJLysKg"><img src="http://accord-framework.net/images/samples/accord-video-video-player.png" width="400" alt="Sample application demonstrating how to replay video from a local capture device, a JPEG stream, a MJPEG stream, or another video source" /></a> 
<br /><sub>Sample application demonstrating how to replay video from a local capture device, a JPEG stream, a MJPEG stream, or another video source.</sub>



## Ximea Sample

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZVUPrHXn1t0NT56A)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Video/Ximea%20Sample)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZVUPrHXn1t0NT56A"><img src="http://accord-framework.net/images/samples/accord-video-ximea.png" width="400" alt="Sample application demonstrating how to control a Ximea camera and make the camera interact with C#/.NET." /></a> 
<br /><sub>Sample application demonstrating how to control a Ximea camera and make the camera interact with C#/.NET.</sub>



## Screencast Capture Lite

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZeCwJebrNetImPtw)
 * Go to the [project's website](http://cesarsouza.github.io/screencast-capture/).

Screencast Capture Lite is a tool for recording the desktop screen and saving it
to a video file, preserving quality as much as possible. It is a real application,
and also a demonstration of the use of the AForge.NET and Accord.NET Frameworks
to build multimedia applications, capturing video and audio streams from different
sources.

[![Screencast capture lite](http://img.youtube.com/vi/nZp0ngXb_Ro/0.jpg)](http://www.youtube.com/watch?v=nZp0ngXb_Ro)<br /><sub>Screencast Capture Lite.</sub>





# Vision

## Face Detection (Haar object detector)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZZG2yATtgpIjj_Iw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Vision/Face%20detection%20(Viola-Jones))
 
Face detection using the Face detection based in Haar-like rectangular features method often known as the Viola-Jones method

[![Haar cascade face detection](http://accord-framework.net/images/samples/accord-vision-face-detection-(viola-jones).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZZG2yATtgpIjj_Iw)

<sub>Haar cascade face detection.</sub>


## Face Tracking (Camshift)

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZYaTSZLZoBAbxWOw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Vision/Face%20tracking%20(Camshift))
 
Face (or object) tracking using Viola-Jones for face detection and Camshift as the object tracker. Can be used in RGB and HSL color spaces (may require some tuning for HSL)

[![Face tracking with the Camshift algorithm](http://accord-framework.net/images/samples/accord-vision-face-tracking-(camshift).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZYaTSZLZoBAbxWOw)

<sub>Face tracking with the Camshift algorithm.</sub>


## Head-based Controller

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZWsyVT2PDOD-2Obg)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Vision/Controller%20(interface%20control))

Sample application demonstrating how to use the Accord.Vision.Controls.Controller component to provide joystick-like controls for a Windows Form application. Its component design makes adding support for head-based controlling as easy as dragging and dropping a component into a Form.

[![Controlling a computer interface using computer vision](http://img.youtube.com/vi/tqAfqJsW2Wo/0.jpg)](http://www.youtube.com/watch?v=tqAfqJsW2Wo)

<sub>Controlling a computer interface using computer vision.</sub>


## Color glove segmentation and tracking

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZaGFbZx3l5O7l0KA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/master/Samples/Vision/Gloves%20(Color%20tracking))

How to segment and track color objects using a simple and inexpensive HSL-based color tracker.

[![Color-based video tracking](http://accord-framework.net/images/samples/accord-vision-face-tracking-(camshift).png)](https://1drv.ms/u/s!AoiTwBxoR4OAoLZaGFbZx3l5O7l0KA)
<sub>Color-based video tracking.</sub>


## Dynamic Virtual Wall

 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZX6ClUgGPQThAvmA)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Vision/Dynamic%20Virtual%20Wall%20(Kinect))

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZb_PZXGkO-FePLYw"><img src="http://accord-framework.net/images/samples/accord-video-dynamic-virtual-wall.png" width="400" alt="Dynamic virtual wall sample application" /></a> 
<br /><sub>Dynamic virtual wall sample application.</sub>



## Motion Detector
 * Download the [application](https://1drv.ms/u/s!AoiTwBxoR4OAoLZb_PZXGkO-FePLYw)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Vision/Motion%20detection)

<a href="https://1drv.ms/u/s!AoiTwBxoR4OAoLZb_PZXGkO-FePLYw"><img src="http://accord-framework.net/images/samples/accord-video-motion-detector.png" width="400" alt="Motion detector sample application" /></a> 
<br /><sub>Motion detector sample application.</sub>




