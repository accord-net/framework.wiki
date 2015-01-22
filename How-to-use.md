# How to use

## Loading data

If you plan to load data into your application (which is most likely the case), then you should consider adding a reference to the Accord.IO library into your project. This library provides data readers for formats like Excel, comma-separated values, matlab matrix files, LibSVM and LibLinear's data formats, and others. If you are interested in loading sounds into your application, consider adding a reference to the [Accord.Audio.Formats library](http://accord-framework.net/docs/html/N_Accord_Audio_Formats.htm).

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

<sub>**Note:** If you plan to read files from the latest versions of Microsoft Excel in .xls or .xlsx formats, please be sure to have the [Microsoft Access Database Engine 2010 Redistributable, available here](http://www.microsoft.com/en-us/download/details.aspx?id=13255). In order to use ACE in both 32-bit and 64-bit applications, you need to install both redistributables from the Microsoft website. To install them both, you need to use the /passive command line switch to prevent the installation from failing once it detects another component version already installed. After downloading the executables, run the following two commands:

    C:\Users\You\Downloads\AccessDatabaseEngine.exe /passive
    C:\Users\You\Downloads\AccessDatabaseEngine_x64.exe /passive

</sub>


### Matrices

The framework can load any MATLAB-compatible .mat file using the [MatReader class](http://accord-framework.net/docs/html/T_Accord_IO_MatReader.htm). 

### Images

Images can be loaded in the standard .NET Framework way. However, one might be interested into converting images from matrices and vice-versa; in this case, the classes in the [Accord.Imaging.Converters namespace](http://accord-framework.net/docs/html/N_Accord_Imaging_Converters.htm). 

### Sounds

Sounds can be loaded from files or recorded on-the-fly using a capture device.

### Video

Video capturing is done using AForge.NET.

## Manipulating matrices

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

## Finding similarity groups in data

## Visualizing your results

### Chart controls
### Data-binding

Some framework objects can be data-bound to WPF or Windows Forms controls. Examples are all the statistical analysis classes ([PCA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_PrincipalComponentAnalysis.htm), [LDA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LinearDiscriminantAnalysis.htm), [PLS](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_PartialLeastSquaresAnalysis.htm), [KPCA](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_KernelPrincipalComponentAnalysis.htm), ...), statistical distributions and hypothesis tests.

## Specifying statistical distributions

## Testing your hypothesis

## Persisting models to disk