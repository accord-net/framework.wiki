The framework comes with a collection dataset classes that can be used to retrieve popular datasets or data collections from the web into your development machine. 

# Test Images

The [TestImages class](http://accord-framework.net/docs/html/T_Accord_DataSets_TestImages.htm) can be used to retrieve common image processing test images, such as [Lena Söderberg's picture](https://en.wikipedia.org/wiki/Lenna):

```csharp
// Let's load an example image, such as Lena,
// from a standard dataset of example images:
var images = new TestImages(path: localPath);
Bitmap lena = images["lena.bmp"];

// Create a new Histogram of Oriented Gradients with the default parameter values:
var hog = new HistogramsOfOrientedGradients(numberOfBins: 9, blockSize: 3, cellSize: 6);

// Use it to extract descriptors from the Lena image:
List<double[]> descriptors = hog.ProcessImage(lena);

// Now those descriptors can be used to represent the image itself, such
// as for example, in the Bag-of-Visual-Words approach for classification.
```

# Test Videos

The [TestVideos class](http://accord-framework.net/docs/html/T_Accord_DataSets_TestVideos.htm) provides small sample clips to test pedestrian detection, face recognition and tracking.

```csharp
// Let's test the tracker using a sample video from 
// the collection of test videos in the framework:
TestVideos ds = new TestVideos(basePath);
string fileName = ds["walking.mp4"];
```

Please check the documentation page for the [TestVideos class](http://accord-framework.net/docs/html/T_Accord_DataSets_TestVideos.htm) for a more complete example demonstrating how to use a sample video to test an object tracker.

# Free Spoken Digits Dataset

The [FreeSpokenDigitsDataset class](http://accord-framework.net/docs/html/T_Accord_DataSets_FreeSpokenDigitsDataset_RecordCollection.htm) can be used to retrieve audio samples from the [Free Spoken Digits Dataset project](https://github.com/Jakobovski/free-spoken-digit-dataset).

```csharp
// Create a new Bag-of-Audio-Words (BoW) model
var bow = BagOfAudioWords.Create(numberOfWords: 32);
// Note: a simple BoW model can also be created using
// var bow = new BagOfAudioWords(numberOfWords: 10);

// Get some training images
FreeSpokenDigitsDataset fsdd = new FreeSpokenDigitsDataset(basePath);
string[] trainFileNames = fsdd.Training.LocalPaths;
int[] trainOutputs = fsdd.Training.Digits;

// Compute the model
bow.Learn(trainFileNames);
```

For a more complete example on how to perform audio classification using Bag-of-Audio-Words, please refer to the [documentation for the BagOfAudioWords class](http://accord-framework.net/docs/html/T_Accord_Audition_BagOfAudioWords.htm).

# Others

For a list of the datasets currently available in the framework, please refer to the [Accord.DataSets documentation page](http://accord-framework.net/docs/html/N_Accord_DataSets.htm). Those datasets should include, but are not limited to:

 - [Chunking dataset](http://accord-framework.net/docs/html/T_Accord_DataSets_Chunking.htm)
 - [Fisher's Iris (normal)](http://accord-framework.net/docs/html/T_Accord_DataSets_Iris.htm)
 - [Fisher's Iris (sparse)](http://accord-framework.net/docs/html/T_Accord_DataSets_SparseIris.htm)
 - [MNIST](http://accord-framework.net/docs/html/T_Accord_DataSets_MNIST.htm)
 - [News20](http://accord-framework.net/docs/html/T_Accord_DataSets_News20.htm)
 - [Nursery](http://accord-framework.net/docs/html/T_Accord_DataSets_Nursery.htm)
 - [Parkinsons](http://accord-framework.net/docs/html/T_Accord_DataSets_Parkinsons.htm)
 - [Pendigits](http://accord-framework.net/docs/html/T_Accord_DataSets_Pendigits.htm)
 - [RCV1v2](http://accord-framework.net/docs/html/T_Accord_DataSets_RCV1v2.htm)
 - [Servo](http://accord-framework.net/docs/html/T_Accord_DataSets_Servo.htm)
 - [Wine](http://accord-framework.net/docs/html/T_Accord_DataSets_Wine.htm)
 - [Wisconsin's Diagnostic Breast Cancer Dataset](http://accord-framework.net/docs/html/T_Accord_DataSets_WisconsinDiagnosticBreastCancer.htm)
 - [Wisconsin's Original Breast Cancer Dataset](http://accord-framework.net/docs/html/T_Accord_DataSets_WisconsinOriginalBreastCancer.htm)
 - [Wisconsin's Prognostic Breast Cancer](http://accord-framework.net/docs/html/T_Accord_DataSets_WisconsinPrognosticBreastCancer.htm)
 - [Yin-Yang](http://accord-framework.net/docs/html/T_Accord_DataSets_YinYang.htm)

