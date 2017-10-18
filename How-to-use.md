# How to use

## Loading data

If you plan to load data into your application (which is most likely the case), then you should consider adding a reference to the Accord.IO library into your project. This library provides data readers for formats like Excel, comma-separated values, matlab matrix files, LibSVM and LibLinear's data formats, and others. If you are interested in loading sounds into your application, consider adding a reference to the [Accord.Audio.Formats library](http://accord-framework.net/docs/html/N_Accord_Audio_Formats.htm).

Alternatively, if you would like to test your algorithms against some well known datasets or data collections, you can also include a reference to the Accord.DataSets library into your project. This library provides classes that can automatically download popular data collections from the web and convert them into formats used across the framework. For example, using dataset classes, you can effortlessly obtain the Free Spoken Digits Dataset, the [Iris dataset](https://accord-framework.net/docs/html/T_Accord_DataSets_Iris.htm), the [Pendigits dataset](http://accord-framework.net/docs/html/T_Accord_DataSets_Pendigits.htm), [MNIST](http://accord-framework.net/docs/html/T_Accord_DataSets_MNIST.htm), and [many others](DataSets).

### Tables

#### Excel and Excel compatible files (such as .csv)
To import a table from Excel or .CSV files, you can use the [ExcelReader class](http://accord-framework.net/docs/html/T_Accord_IO_ExcelReader.htm) class. To load the contents of "Sheet1" located in "worksheet.xlsx", use:

```csharp
DataTable table = new ExcelReader("worksheet.xlsx").GetWorksheet("Sheet1");
```

In order to convert a DataTable to a framework matrix, we can use
```csharp
double[,] matrix = table.ToMatrix();
```

If you would like to convert a DataTable to a jagged array, we can use
```csharp
double[][] jagged = table.ToJagged();
```

<sub>**Note:** If you plan to read files from the latest versions of Microsoft Excel in .xls or .xlsx formats, please be sure to have the [Microsoft Access Database Engine 2010 Redistributable, available here](http://www.microsoft.com/en-us/download/details.aspx?id=13255). In order to use ACE in both 32-bit and 64-bit applications, you need to install both redistributables from the Microsoft website. To install them both, you need to use the /passive command line switch to prevent the installation from failing once it detects another component version already installed. After downloading the executables, run the following two commands:

    C:\Users\You\Downloads\AccessDatabaseEngine.exe /passive
    C:\Users\You\Downloads\AccessDatabaseEngine_x64.exe /passive

</sub>


### Matrices

The framework can load any MATLAB-compatible .mat file using the [MatReader class](http://accord-framework.net/docs/html/T_Accord_IO_MatReader.htm). It can also parse matrices written in MATLAB, Octave, Mathematica and C#/NET formats directly from text. Examples are shown below.

```csharp
// From free-text format
double[,] a = Matrix.Parse(@"1 2
                             3 4");

// From MATLAB/Octave format
matrix[,] b = Matrix.Parse("[1 2; 3 4]", OctaveMatrixFormatProvider.InvariantCulture);

// From C# multi-dimensional array format
string str = @"double[,] matrix = 
               {
                  { 1, 2 },
                  { 3, 4 },
                  { 5, 6 },
               }";

double[,] c = Matrix.Parse(str, CSharpMatrixFormatProvider.InvariantCulture);
```


### Images

Images can be loaded in the standard .NET Framework way. However, one might be interested into converting images from matrices and vice-versa; in this case, the classes in the [Accord.Imaging.Converters namespace](http://accord-framework.net/docs/html/N_Accord_Imaging_Converters.htm). 

Otherwise, if you would like to apply image processing filters to standard images such as [Lena Söderberg's picture](https://en.wikipedia.org/wiki/Lenna), you can use the [TestImages dataset](http://accord-framework.net/docs/html/T_Accord_DataSets_TestImages.htm).

### Sounds

Sounds can be loaded from files or recorded on-the-fly using a capture device. For examples on how to record audio on-the-fly, please refer to the [audio recording](https://github.com/accord-net/framework/wiki/Sample-applications#wave-recorder), [beat detection](https://github.com/accord-net/framework/wiki/Sample-applications#audio-beat-detector) and [FFT sample applications](https://github.com/accord-net/framework/wiki/Sample-applications#spectrum-analyzer-fourier). 

If you are looking into a quick way to load audio samples into your application, please refer to the Signal.FromFile method.

If you would like to use an audio database in your machine learning applications, please see the FreeSpokenDigitsDataset documentation page.

### Video

Video capturing is done using AForge.NET.

## [Manipulating matrices](Mathematics)

The framework provides matrix manipulation routines through extension methods. Just import the Accord.Math namespace into your source file and all common .NET datatypes will be extended with several extension methods related to mathematics. *Please see the [Mathematics](Mathematics) page for more examples and details*.

![Matrix operations in the Accord.NET Framework through extension methods.](http://accord-framework.net/images/samples/accord-math-matrixoperations-img.png)

One common task in matrix manipulation is to [decompose a matrix](http://en.wikipedia.org/wiki/Matrix_decomposition) into various forms. Some examples of the decompositions supported by the framework are listed below. Those decompositions can be used to solve linear systems, compute matrix inverses and pseudo-inverses and extract other useful information about data.

<table>
<tbody align="left">
<tr>
<th>Decompositions</th>
<th>Multidimensional</th>
<th>Jagged</th>
</tr>
<tr>
<td>
Cholesky
</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_CholeskyDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_CholeskyDecompositionF.htm">float</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_CholeskyDecompositionD.htm">decimal</a>)</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_JaggedCholeskyDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_JaggedCholeskyDecompositionF.htm">float</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_JaggedCholeskyDecompositionD.htm">decimal</a>)</td>
</tr>
<tr>
<td>Eigenvalue (EVD)</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_EigenvalueDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_EigenvalueDecompositionF.htm">float</a>)</td>
<td></td>
</tr>
<tr>
<td>Generalized Eigenvalue [<a href="http://crsouza.blogspot.com.br/2010/06/generalized-eigenvalue-decomposition-in.html">1</a>]</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_GeneralizedEigenvalueDecomposition.htm">double</a>)</td>
<td></td>
</tr>
<tr>
<td>Nonnegative Factorization</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_NonnegativeMatrixFactorization.htm">double</a>)</td>
<td></td>
</tr>
<tr>
<td>LU</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_LuDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_LuDecompositionF.htm">float</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_LuDecompositionD.htm">decimal</a>)</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_JaggedLuDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_LuDecompositionF.htm">float</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_JaggedLuDecompositionD.htm">decimal</a>)</td>
</tr>
<tr>
<td>QR</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_QrDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_QrDecompositionF.htm">float</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_QrDecompositionD.htm">decimal</a>)</td>
<td></td>
</tr>
<tr>
<td>Singular value (SVD)</td>
<td>(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_SingularValueDecomposition.htm">double</a>)(<a href="http://accord-framework.net/docs/html/T_Accord_Math_Decompositions_SingularValueDecompositionF.htm">float</a>)</td>
<td></td>
</tr>
</tbody>
</table>


## Data preprocessing

Before attempting to learn a machine learning model, a good practice is to preprocess, normalize and clean your data. One of the simplest ways to normalize data is by [transforming them to Z-scores](http://accord-framework.net/docs/html/M_Accord_Statistics_Tools_ZScores_2.htm). In order to transform your data to Z-Scores, you can use the following method:

```csharp
double[][] scores = Accord.Statistics.Tools.ZScores(inputs);
```

In case you would like to [subtract the mean from your data, you can use the Center method](http://accord-framework.net/docs/html/M_Accord_Statistics_Tools_Center_4.htm)

```csharp
double[][] centered = Accord.Statistics.Tools.Center(inputs);
```
And to [divide by the standard deviation you can use the Standardize method](http://accord-framework.net/docs/html/M_Accord_Statistics_Tools_Standardize_4.htm)

```csharp
double[][] standard = Accord.Statistics.Tools.Standardize(inputs);
```

## Learning from input and output pairs

The framework adopts an interface similar to Python's Scikit-learn package. If you would like to learn a new classifier or regression model that is able to map a set of given inputs to a set of corresponding outputs, you can first identify the algorithm that you would like to use ([SVMs are a good initial choice](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimization.htm)), create it:

```csharp
// As an example, we will try to learn a decision machine 
// that can replicate the "exclusive-or" logical function:

double[][] inputs =
{
    new double[] { 0, 0 }, // the XOR function takes two booleans
    new double[] { 0, 1 }, // and computes their exclusive or: the
    new double[] { 1, 0 }, // output is true only if the two booleans
    new double[] { 1, 1 }  // are different
};

int[] xor = // this is the output of the xor function
{
    0, // 0 xor 0 = 0 (inputs are equal)
    1, // 0 xor 1 = 1 (inputs are different)
    1, // 1 xor 0 = 1 (inputs are different)
    0, // 1 xor 1 = 0 (inputs are equal)
};

// Now, we can create the sequential minimal optimization teacher
var learn = new SequentialMinimalOptimization<Gaussian>()
{
    UseComplexityHeuristic = true,
    UseKernelEstimation = true
};
```

And then you will be able to call the universal .Learn() method which is common for all learning algorithms:
```csharp
// And then we can obtain a trained SVM by calling its Learn method
SupportVectorMachine<Gaussian> svm = learn.Learn(inputs, xor);
```

The .Learn() method will use the learning algorithm you have chosen to create a new machine learning model. In the case of [SequentialMinimalOptimization<Gaussian>](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimization.htm), this will end up creating a new [SupportVectorMachine<Gaussian>](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_SupportVectorMachine_1.htm) object. The nice thing about the framework is that you do not even need to know about how a SVM works to be able to use it (although this would be highly advisable in case you would like to use it for something other than a toy example). All classification models in the framework implement the .Decide() method, which can be used to obtain class predictions for any new data you would like to present the model to:
```
// Finally, we can obtain the decisions predicted by the machine:
bool[] prediction = svm.Decide(inputs);
```

Different models can predict different kinds of data. If you need to predict ```bool[]``` vectors, then Support Vector Machines should be your first choice. If you need to predict ```int[]``` class labels, then you are invited to take a look at [multi-class](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MulticlassSupportVectorMachine.htm) and [multi-label Support Vector Machines](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MultilabelSupportVectorMachine.htm).

If you would like easier examples that you could just download to your computer, press F5 and see some classification problems being solved in action, please refer to the [Classsification (SVMs)](https://github.com/accord-net/framework/wiki/Sample-applications#classification-kernel-svms), [Classification (Naive Bayes)](https://github.com/accord-net/framework/wiki/Sample-applications#classification-naive-bayes), Classification (Decision Trees)[https://github.com/accord-net/framework/wiki/Sample-applications#classification-decision-trees], or [Handwriting Recognition with SVMs](https://github.com/accord-net/framework/wiki/Sample-applications#handwriting-multi-class-svm) sample applications to get up and running in no time.

More examples for classification problems are also given in the [Classification page here in the wiki](https://github.com/accord-net/framework/wiki/Classification).

## Finding similarity groups in data

Let's say that you would like to separate your data into different groups. It looks like you are trying to build a classifier for your data, except that you do not really know in advance the real class labels for each of the data groups you are trying to identify. In those cases, we need to use a machine learning algorithm that is able to learn the different classes for the data in an unsupervised manner, i.e. without being told which classes or features it should look for.

Unsupervised classification algorithms are also known as [clustering algorithms](https://github.com/accord-net/framework/wiki/Clustering). Clustering algorithms receive input data from your classification problem, but try to make as few as possible assumptions about its expected output. If you know in advance how many data groups should be present in your data, you might want to take a look at clustering algorithms such as [K-Means](http://accord-framework.net/docs/html/T_Accord_MachineLearning_KMeans.htm), K-Medoids or [Binary-Split](http://accord-framework.net/docs/html/T_Accord_MachineLearning_BinarySplit.htm) clustering algorithms:

```csharp
```

In situations where you do not know in advance how many classes should be expected from your data, but you have some idea about how spread your data clusters should be, then you might want to take a look at the [MeanShift class](http://accord-framework.net/docs/html/T_Accord_MachineLearning_MeanShift.htm):

```csharp
```

For more details and examples for clustering algorithms, please see the [Clustering page at this wiki](Clustering).

## Measuring performance and visualizing your results

Once you have learned your model using the .Learn() method and obtained its predictions for your input data using the .Decide() method, you might want to be able to check how far those predictions were from the values you were expecting. For supervised classification algorithms such as SVMs, NaiveBayes or DecisionTrees, you can use 

```csharp
```



### Chart controls

### Data-binding

Some framework objects can be data-bound to WPF or Windows Forms controls. Examples are all the statistical analysis classes ([PCA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_PrincipalComponentAnalysis.htm), [LDA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LinearDiscriminantAnalysis.htm), [PLS](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_PartialLeastSquaresAnalysis.htm), [KPCA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_KernelPrincipalComponentAnalysis.htm), ...), statistical distributions and hypothesis tests.

## Specifying statistical distributions

## Testing your hypothesis

## Persisting models to disk