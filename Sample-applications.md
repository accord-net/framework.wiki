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

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-fourier-(fft).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Audio/Recorder)

The Wave Recorder sample application demonstrates how to use the [IAudioOutput](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioOutput.htm) and [IAudioSource](http://accord-framework.net/docs/html/T_Accord_Audio_IAudioSource.htm) interfaces to capture and output sound. This is just a sample application, however. The intent of the framework is not to allow building of audio players, but to support the use of audio signals in machine learning and statistics experiments.

[![Wave recorder sample application](http://accord-framework.net/images/samples/accord-audio-recorder.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-audio-recorder.zip)<br /><sub>Wave recorder sample application.</sub>

# Machine Learning

## Color clustering (KMeans and MeanShift)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-clustering-(k-means).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Clustering%20(K-Means))

This sample application shows how to use the [K-Means clustering algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_KMeans.htm) and the [mean shift clustering algorithm](http://accord-framework.net/docs/html/T_Accord_MachineLearning_MeanShift.htm) to perform [color clustering](http://crsouza.blogspot.com.br/2010/10/k-means-clustering.html), reducing the number of distinct colors in a given image.

[![Color clustering sample application](http://accord-framework.net/images/samples/accord-machinelearning-clustering-meanshift-kmeans.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-clustering-(k-means).zip)<br /><sub>Color clustering sample application.</sub>

## Handwriting recognition (Multi-class SVMs)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-handwriting-(svms).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/MachineLearning/Handwriting%20(SVMs))

This sample application shows how to perform handwritten digit recognition using [Multi-class Kernel Support Vector Machines](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm).

[![Recognition of handwritten digits with SVMs](http://accord-framework.net/images/samples/accord-machinelearning-handwriting-svm.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-machinelearning-handwriting-(svms).zip)
<sub>Handwritten digits with SVMs sample application</sub>

# Statistics

## Handwriting recognition (KDA)

 * Download the [application](http://dl.dropbox.com/u/32601472/accord/samples/accord-statistics-handwriting-(kda).zip)
 * Browse the [source code](https://github.com/accord-net/framework/tree/development/Samples/Statistics/Handwriting%20(KDA))

This sample application shows how to perform handwritten digit recognition using [Kernel Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_KernelDiscriminantAnalysis.htm) and [Linear Discriminant Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LinearDiscriminantAnalysis.htm).

[![Recognition of handwritten digits with KDA](http://accord-framework.net/images/samples/accord-statistics-handwriting-kda.png)](http://dl.dropbox.com/u/32601472/accord/samples/accord-statistics-handwriting-(kda).zip)

<sub>Handwritten digits with KDA sample application</sub>