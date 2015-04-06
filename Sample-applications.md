This page enlists the sample applications that come with the framework, including their download links and source code locations.

# Audio

## Audio beat detector

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-fourier-(fft).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Audio/Beat%20detection)

A simple beat detector that listens to an input device and tries to detect peaks in the audio signal. It is a statistics-based beat detector in the sense it searches local energy peaks which may contain a beat.

[![Audio beat detector and metronome sample application](http://accord-framework.net/images/samples/accord-audio-tempodetector.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-fourier-(fft).zip)<br /><sub>Audio beat detector and metronome.</sub>



## Spectrum analyzer (Fourier)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-fourier-(fft).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Audio/Fourier%20(FFT))

The Fourier sample application shows how to capture sounds from a capture device (such as a microphone jack) using the Accord.NET Framework. The signal can be analyzed, processed and transformed using the framework's Fourier and Hilbert transform functions.

[![Fourier spectrum analyzer sample application](http://accord-framework.net/images/samples/accord-audio-fourier.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-fourier-(fft).zip)<br /><sub>Fourier spectrum analyzer sample application</sub>



## Wave Recorder

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-recording.zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Audio/Recorder)

The Wave Recorder sample application demonstrates how to use the [IAudioOutput](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioOutput.htm) and [IAudioSource](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioSource.htm) interfaces to capture and output sound. This is just a sample application, however. The intent of the framework is not to allow building of audio players, but to support the use of audio signals in machine learning and statistics experiments.

[![Wave recorder sample application](http://accord-framework.net/images/samples/accord-audio-recording.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-recorder.zip)<br /><sub>Wave recorder sample application.</sub>



# Imaging

## Classification (Bag-of-Words and SVM)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-classification-(bow).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Clustering%20(K-Means))

Shows how to perform image classification using the [Bag-of-Visual-Words (BoW)](http://accord-framework.net/docs/html/T_Accord_Imaging_BagOfVisualWords.htm) model
with [SURF features](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm) and the [Binary Split algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_BinarySplit.htm).

The BoW model is used to transform the many SURF feature points in a image in a single, fixed-length feature vector. The feature vector is then used to train [Support Vector Machines (SVMs)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm) using a [variety of kernels](http://accord-framework.net/docs/html/N_Accord_Statistics_Kernels.htm).

[![Image classification sample application](http://accord-framework.net/images/samples/accord-imaging-classification.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-classification-(bow).zip)<br /><sub>Image classification sample application.</sub>



## Corners detection (FAST)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(fast).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Corners%20(FAST))

The FAST sample application demonstrates how to perform corners detection using the [http://accord-framework-net/docs/html/T_Accord_Imaging_FastCornersDetector.htm FAST corners detector]. As the name implies, the FAST  detector is one of the fastest corners detectors available.

[![Corner point detection with the FAST algorithm](http://accord-framework.net/images/samples/accord-imaging-fast.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(fast).zip)<br /><sub>Corner point detection with the FAST algorithm.</sub>

The current code is based on the excellent [Edward Rosten's implementation](http://www.edwardrosten.com/work/fast.html), and is dual licensed under the [permissive BSD license](http://en.wikipedia.org/wiki/BSD_licenses).



## Corners detection (Harris)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(harris).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Corners%20(Harris))

The Harris sample application demonstrates how to perform corners detection using the [Harris algorithm](http://crsouza.blogspot.com/2010/05/harris-corners-detector-in-c.html).

[![Corner point detection with the Harris algorithm](http://accord-framework.net/images/samples/accord-imaging-harris.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(harris).zip)<br /><sub>Corner point detection with the Harris algorithm.</sub>

The current implementation supports both [Harris and Nobel corner measures](http://accord-framework.net/docs/html/T_Accord_Imaging_HarrisCornerMeasure.htm). Harris can be enabled by checking the checkbox next to the ''k'' parameter, which is only needed for Harris. The Nobel measure does not require setting any parameters.

A suitable choice for the threshold parameter when using Harris measure may range around 10,000 to 30,000, while when using Nobel it may range around 20 to 100. Best sigma values are usually higher than 0.3 and lesser than 5.0.

## Corners detection (SURF)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(surf).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Corners%20(SURF))

The SURF sample application shows how to use the [Speeded-Up Robust Features (SURF) Detector](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm).

[![Interest point detection with the SURF algorithm](http://accord-framework.net/images/samples/accord-imaging-surf.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(surf).zip)<br /><sub>Interest point detection and description with the SURF algorithm.</sub>

[![SURF features computed on each image](http://accord-framework.net/images/samples/accord-imaging-surf-flower.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-corners-(surf).zip)<br /><sub>SURF features computed on each image.</sub>

The current implementation is based on the excellent [OpenSURF library](http://www.chrisevansdev.com/computer-vision-opensurf.html) by Christopher Evans. The framework version, however, comes with further performance optimizations.



## Image stitching (FREAK)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(freak).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Panorama%20(FREAK))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [FREAK feature detector](http://accord-framework.net/docs/html/T_Accord_Imaging_FastRetinaKeypointDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [k-nearest neighbor matching](http://accord-framework.net/docs/html/T_Accord_Imaging_KNearestNeighborMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using the FREAK feature detection and extraction algorithm.](http://accord-framework.net/images/samples/accord-imaging-panorama-freak.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(freak).zip)<br /><sub>Image stitching using the FREAK feature detection and extraction algorithm.</sub>



## Image stitching (Harris)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(harris).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Panorama%20(Harris))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [Harris corners detector](http://accord-framework.net/docs/html/T_Accord_Imaging_HarrisCornersDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [correlation window matching](http://accord-framework.net/docs/html/T_Accord_Imaging_CorrelationMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using Harris corners detection and correlation matching.](http://accord-framework.net/images/samples/accord-imaging-panorama-harris.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(harris).zip)<br /><sub>Image stitching using Harris corners detection and correlation matching.</sub>

For more details about the method, please be sure to read the accompanying article on how to perform [automatic image stitching by interest point matching in C#](http://www.codeproject.com/Articles/95453/Automatic-Image-Stitching-with-Accord-NET).



## Image stitching (SURF)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(surf).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Panorama%20(SURF))

Demonstrates how to perform automatic image stitching by interest point matching. The actual stitching uses many parts of the framework, such as the [SURF feature detector](http://accord-framework.net/docs/html/T_Accord_Imaging_SpeededUpRobustFeaturesDetector.htm), [RANSAC](http://accord-framework.net/docs/html/T_Accord_Imaging_RansacHomographyEstimator.htm), [k-nearest neighbor matching](http://accord-framework.net/docs/html/T_Accord_Imaging_KNearestNeighborMatching.htm), homography estimation and [linear gradient image blending](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_Blend.htm).

[![Image stitching using SURF features and k-nearest neighbor matching.](http://accord-framework.net/images/samples/accord-imaging-panorama-surf.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-panorama-(surf).zip)<br /><sub>Image stitching using SURF features and k-nearest neighbor matching.</sub>



## Wavelets

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-wavelets.zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Imaging/Wavelets)

The Wavelet sample application shows how to use the [Wavelet transform filter](http://accord-framework.net/docs/html/T_Accord_Imaging_Filters_WaveletTransform.htm) to process images using [wavelet transforms](http://accord-framework.net/docs/html/N_Accord_Math_Wavelets.htm) such as the [Haar](http://accord-framework.net/docs/html/T_Accord_Math_Wavelets_Haar.htm) and [CDF9/7](http://accord-framework.net/docs/html/T_Accord_Math_Wavelets_CDF97.htm).

[![Wavelets sample application.](http://accord-framework.net/images/samples/accord-imaging-wavelets.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-imaging-wavelets.zip)<br /><sub>Wavelets sample application.</sub>




# Machine Learning

## Handwriting (Multi-class SVM)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-handwriting-(svms).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Handwriting%20(K-Means))

This sample application shows how to teach [Multi-class Support Vector Machines](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm) using [Sequential Minimal Optimization](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimization.htm) to recognize handwritten digits from the UCI's Optdigits dataset.

[![Handwritten digits recognition with SVMs](accord-machinelearning-handwriting-svm.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-handwriting-(svms).zip)<br /><sub>Handwritten digits recognition with SVMs.</sub>



## Classification (Kernel SVMs)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-classification-(svms).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Classification%20(SVMs))

This sample application shows how to use [Kernel Support Vector Machines (kSVMs)](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_KernelSupportVectorMachine.htm) to solve a classification problem. The sample application comes with default sample data with can be loaded in the File -> Open menu.

[![Data classification with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-classification-svm.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-classification-(svms).zip)<br /><sub>Data classification with SVMs.</sub>

After a sample data has been loaded, one can configure the settings and create a learning machine in the second tab. The picture below shows the decision surface for the Ying-Yang classification data generated by an heuristically initialized Gaussian-kernel SVM after it has been trained using Sequential Minimal Optimization (SMO). The framework offers an extensive list of kernel functions to choose from.





## Classification (Naive Bayes)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-naive-bayes.zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Naive%20Bayes)

This application shows how to use [Naive Bayes](http://accord-framework.net/docs/html/T_Accord_MachineLearning_Bayes_NaiveBayes.htm) for binary classification tasks.

[![Data classification with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-classification-nbayes.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-naive-bayes.zip)<br /><sub>Data classification with Naive Bayes.</sub>


## Classification (Naive Bayes)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-naive-bayes.zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Naive%20Bayes)

This application shows how to use [Naive Bayes](http://accord-framework.net/docs/html/T_Accord_MachineLearning_Bayes_NaiveBayes.htm) for binary classification tasks.

[![Data classification with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-classification-nbayes.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-naive-bayes.zip)<br /><sub>Data classification with Naive Bayes.</sub>



# Statistics

## Handwriting recognition (KDA)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-statistics-handwriting-(kda).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Statistics/Handwriting%20(KDA))

This sample application shows how to perform handwritten digit recognition using [Kernel Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_KernelDiscriminantAnalysis.htm) and [Linear Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LinearDiscriminantAnalysis.htm).

[![Recognition of handwritten digits with KDA](http://accord-framework.net/images/samples/accord-statistics-handwriting-kda.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-statistics-handwriting-(kda).zip)

<sub>Handwritten digits with KDA sample application</sub>