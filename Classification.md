# Standard classification problems

In a classification problem, we would typically have some input vectors *x* and some desired output labels *y*. Let's consider then a simple classification problem called the yin-yang problem. In this problem, we have two classes of elements. Elements belonging to the positive class, shown in blue; and elements belonging to the negative class, shown in red.

<img src="http://accord-framework.net/images/guides/tutorials/yin-yang.png" width="400" />

This [data can be downloaded in Excel format here](https://github.com/accord-net/framework/raw/development/Samples/MachineLearning/Classification%20(SVMs)/Resources/examples.xls). In order to load this data into an application, let's use the ExcelReader class together with some extensions methods from the Accord.Math namespace. Add the following _using namespace_ clauses on top of your source file:

```csharp
using Accord.Controls;
using Accord.IO;
using Accord.Math;
using Accord.Statistics.Distributions.Univariate;
using Accord.MachineLearning.Bayes;
```

Then, let's write the following code:

```csharp
// Read the Excel worksheet into a DataTable
DataTable table = new ExcelReader("examples.xls").GetWorksheet("Classification - Yin Yang");

// Convert the DataTable to input and output vectors
double[][] inputs = table.ToArray<double>("X", "Y");
int[] outputs = table.Columns["G"].ToArray<int>();

// Plot the data
ScatterplotBox.Show("Yin-Yang", inputs, outputs).Hold();
```

After we run and execute this code, we will get the following scatter plot shown on the screen:

<img src="http://accord-framework.net/images/guides/tutorials/yin-yang.png" width="400" />

# Models

## Naive Bayes
Naive Bayes classifiers are simple probabilistic classifiers based on Bayes' theorem with strong independence assumptions between the features. 

p(A|B) = p(B|A) * p(A) / p(B)                                                                                          
p = probability                                                                                                         | = given that
'*' = multiplied by                                                                                              
B is a consequent of some antecedent A                                                                            

```csharp
// In our problem, we have 2 classes (samples can be either
// positive or negative), and 2 inputs (x and y coordinates).

var nb = new NaiveBayes<NormalDistribution>(classes: 2,
    inputs: 2, prior: new NormalDistribution());

// The Naive Bayes expects the class labels to 
// range from 0 to k, so we convert -1 to be 0:
//
outputs = outputs.Apply(x => x < 0 ? 0 : x);

// Estimate the Naive Bayes
double error = nb.Estimate(inputs, outputs);

// Classify the samples using the model
int[] answers = inputs.Apply(nb.Compute);

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("Naive Bayes results", inputs, answers)
    .Hold();
```

<img src="http://accord-framework.net/images/guides/tutorials/results-bayes.png" width="400" />

## Support Vector Machines
SVMs are supervised learning models with associated learning algorithms that analyze data and recognize patterns, used for classification and regression analysis. 

### Linear
In the Linear SVM the ideia is design a hyperplane that classifies the training vectors in two classes.

```csharp
// Create a linear binary machine with 2 inputs
var svm = new SupportVectorMachine(inputs: 2);

// Create a L2-regularized L2-loss optimization algorithm for
// the dual form of the learning problem. This is *exactly* the
// same method used by LIBLINEAR when specifying -s 1 in the 
// command line (i.e. L2R_L2LOSS_SVC_DUAL).
//
var teacher = new LinearCoordinateDescent(svm, inputs, outputs);

// Teach the vector machine
double error = teacher.Run();

// Classify the samples using the model
int[] answers = inputs.Apply(svm.Compute).Apply(System.Math.Sign);

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("LinearSVM results", inputs, answers);
```

<img src="http://accord-framework.net/images/guides/tutorials/results-lsvm.png" width="400" />

### Kernel
Kernel methods enable them to operate in high-dimensional, implicit feature space without ever computing the coordinates of the data in that space.

```csharp
// Estimate the kernel from the data
var gaussian = Gaussian.Estimate(inputs);

// Create a Gaussian binary support machine with 2 inputs
var svm = new KernelSupportVectorMachine(gaussian, inputs: 2);

// Create a new Sequential Minimal Optimization (SMO) learning 
// algorithm and estimate the complexity parameter C from data
var teacher = new SequentialMinimalOptimization(svm, inputs, outputs)
{
    UseComplexityHeuristic = true
};

// Teach the vector machine
double error = teacher.Run();

// Classify the samples using the model
int[] answers = inputs.Apply(svm.Compute).Apply(System.Math.Sign);

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("GaussianSVM results", inputs, answers);
```
<img src="http://accord-framework.net/images/guides/tutorials/results-ksvm.png" width="400" />
```
// Grab the index of multipliers higher than 0
int[] idx = teacher.Lagrange.Find(x => x > 0);

// Select the input vectors for those
double[][] sv = inputs.Submatrix(idx);

// Plot the support vectors selected by the machine
ScatterplotBox.Show("Support vectors", sv).Hold();
```
<img src="http://accord-framework.net/images/guides/tutorials/results-ksvm-sv.png" width="400" />

## Decision Trees
The goal is to create a model that predicts the value of a target variable by learning simple decision rules inferred from the data features.

```csharp
// In our problem, we have 2 classes (samples can be either
// positive or negative), and 2 continuous-valued inputs.
DecisionTree tree = new DecisionTree(
                inputs: new List<DecisionVariable>
                    {
                        DecisionVariable.Continuous("X"),
                        DecisionVariable.Continuous("Y")
                    },  
                classes: 2);

C45Learning teacher = new C45Learning(tree);

// The C4.5 algorithm expects the class labels to
// range from 0 to k, so we convert -1 to be zero:
//
outputs = outputs.Apply(x => x < 0 ? 0 : x);

double error = teacher.Run(inputs, outputs);

// Classify the samples using the model
int[] answers = inputs.Apply(tree.Compute);

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("Decision Tree results", inputs, answers)
    .Hold();
``` 

<img src="http://accord-framework.net/images/guides/tutorials/results-tree.png" width="400" />

## Neural Networks
The word network in the term 'artificial neural network' refers to the inter–connections 
between the neurons in the different layers of each system. 

```csharp
// Since we would like to learn binary outputs in the form
// [-1,+1], we can use a bipolar sigmoid activation function
IActivationFunction function = new BipolarSigmoidFunction();

// In our problem, we have 2 inputs (x, y pairs), and we will 
// be creating a network with 5 hidden neurons and 1 output:
//
var network = new ActivationNetwork(function,
inputsCount: 2, neuronsCount: new[] { 5, 1 });

// Create a Levenberg-Marquardt algorithm
var teacher = new LevenbergMarquardtLearning(network)
{
      UseRegularization = true
};

// Because the network is expecting multiple outputs,
// we have to convert our single variable into arrays
//
var y = outputs.ToDouble().ToArray();

// Iterate until stop criteria is met
double error = double.PositiveInfinity;
double previous;

do
{
   previous = error;

   // Compute one learning iteration
   error = teacher.RunEpoch(inputs, y);

} while (Math.Abs(previous - error) < 1e-10 * previous);


// Classify the samples using the model
int[] answers = inputs.Apply(network.Compute).GetColumn(0).Apply(System.Math.Sign);

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("Network results", inputs, answers)
.Hold();
```
<img src="http://accord-framework.net/images/guides/tutorials/Network-results.png" width="400" />

See [Resilient Backpropagation](http://accord-framework.net/docs/html/T_Accord_Neuro_Learning_ParallelResilientBackpropagationLearning.htm).

## Logistic Regression

Logistic regression measures the relationship between the categorical dependent variable
and one or more independent variables by estimating probabilities using a logistic function.

```csharp
// In our problem, we have 2 inputs (x, y pairs)
var logistic = new LogisticRegression(inputs: 2);

// Create a iterative re-weighted least squares algorithm
var teacher = new IterativeReweightedLeastSquares(logistic);

// Logistic Regression expects the output labels 
// to range from 0 to k, so we convert -1 to be 0:
//
outputs = outputs.Apply(x => x < 0 ? 0 : x);

// Iterate until stop criteria is met
double error = double.PositiveInfinity;
double previous;

do
{
   previous = error;

   // Compute one learning iteration
   error = teacher.Run(inputs, outputs);

} while (Math.Abs(previous - error) < 1e-10 * previous);

// Classify the samples using the model
int[] answers = inputs.Apply(logistic.Compute).Apply(Math.Round).ToInt32();

// Plot the results
ScatterplotBox.Show("Expected results", inputs, outputs);
ScatterplotBox.Show("Logistic Regression results", inputs, answers)
 .Hold();
```
<img src="http://accord-framework.net/images/guides/tutorials/LogisticRegression-results.png" width="400" />

See [Logistic Regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_LogisticRegression.htm).

# Variations

## Multi-label problems

In some problems, samples can belong to more than one single class at a time. Those problems are denoted *multiple label* classification problems and can be solved in different manners. One way to attack a multi-label problem is by using a 1-vs-all support vector machine.

```csharp
// Sample data
// The following is simple auto association function
// where each input correspond to its own class. This
// problem should be easily solved by a Linear kernel.

// Sample input data
double[][] inputs =
{
	new double[] { 0 },
	new double[] { 3 },
	new double[] { 1 },
	new double[] { 2 },
};

// Outputs for each of the inputs
int[][] outputs =
{
	new[] { -1,  1, -1 },
	new[] { -1, -1,  1 },
	new[] {  1,  1, -1 },
	new[] { -1, -1, -1 },
};


// Create a new Linear kernel
IKernel kernel = new Linear();

// Create a new Multi-class Support Vector Machine with one input,
//  using the linear kernel and for four disjoint classes.
var machine = new MultilabelSupportVectorMachine(1, kernel, 3);

// Create the Multi-label learning algorithm for the machine
var teacher = new MultilabelSupportVectorLearning(machine, inputs, outputs);

// Configure the learning algorithm to use SMO to train the
//  underlying SVMs in each of the binary class subproblems.
teacher.Algorithm = (svm, classInputs, classOutputs, i, j) =>
new SequentialMinimalOptimization(svm, classInputs, classOutputs)
{
	// Create a hard SVM
	Complexity = 10000.0
};

// Run the learning algorithm
double error = teacher.Run();

int[][] answers = inputs.Apply(machine.Compute);

```

See [Multi-label SVM](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_MultilabelSupportVectorMachine.htm).

## Sequence classification

A sequence classification problem is a classification problem where input vectors can have varying length. Those problems can be attacked in multiple ways. One of them is to use a classifier that has been specifically designed to work with sequences. The other one is to extract a fixed number of features from those varying length vectors, and then use them with any standard classification algorithms, such as support vector machines.

For an example on how to transform sequences into fixed length vectors, see [Dynamic Time Warp Support Vector Machine](http://accord-framework.net/docs/html/T_Accord_Statistics_Kernels_DynamicTimeWarping.htm).

```csharp

// Declare some testing data
int[][] inputs = new int[][]
{
    new int[] { 0,1,1,0 },   // Class 0
    new int[] { 0,0,1,0 },   // Class 0
    new int[] { 0,1,1,1,0 }, // Class 0
    new int[] { 0,1,0 },     // Class 0

    new int[] { 1,0,0,1 },   // Class 1
    new int[] { 1,1,0,1 },   // Class 1
    new int[] { 1,0,0,0,1 }, // Class 1
    new int[] { 1,0,1 },     // Class 1
};

int[] outputs = new int[]
{
    0,0,0,0, // First four sequences are of class 0
    1,1,1,1, // Last four sequences are of class 1
};

// We are trying to predict two different classes
int classes = 2;

// Each sequence may have up to two symbols (0 or 1)
int symbols = 2;

// Nested models will have two states each
int[] states = new int[] { 2, 2 };

// Creates a new Hidden Markov Model Classifier with the given parameters
HiddenMarkovClassifier classifier = new HiddenMarkovClassifier(classes, states, symbols);

// Create a new learning algorithm to train the sequence classifier
var teacher = new HiddenMarkovClassifierLearning(classifier,

// Train each model until the log-likelihood changes less than 0.001
modelIndex => new BaumWelchLearning(classifier.Models[modelIndex])
{
    Tolerance = 0.001,
    Iterations = 0
});

// Train the sequence classifier using the algorithm
double likelihood = teacher.Run(inputs, outputs);

int[] answers = inputs.Apply(classifier.Compute);

```

For examples of sequence classifiers, see [Hidden Markov Classifier Learning](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Markov_Learning_HiddenMarkovClassifierLearning.htm) and [Hidden Conditional Random Field Learning](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Fields_Learning_HiddenResilientGradientLearning_1.htm).

```csharp
 // Suppose we would like to learn how to classify the
// following set of sequences among three class labels: 
int[][] inputSequences =
{
    // First class of sequences: starts and
    // ends with zeros, ones in the middle:
    new[] { 0, 1, 1, 1, 0 },        
    new[] { 0, 0, 1, 1, 0, 0 },     
    new[] { 0, 1, 1, 1, 1, 0 },     
 
    // Second class of sequences: starts with
    // twos and switches to ones until the end.
    new[] { 2, 2, 2, 2, 1, 1, 1, 1, 1 },
    new[] { 2, 2, 1, 2, 1, 1, 1, 1, 1 },
    new[] { 2, 2, 2, 2, 2, 1, 1, 1, 1 },
 
    // Third class of sequences: can start
    // with any symbols, but ends with three.
    new[] { 0, 0, 1, 1, 3, 3, 3, 3 },
    new[] { 0, 0, 0, 3, 3, 3, 3 },
    new[] { 1, 0, 1, 2, 2, 2, 3, 3 },
    new[] { 1, 1, 2, 3, 3, 3, 3 },
    new[] { 0, 0, 1, 1, 3, 3, 3, 3 },
    new[] { 2, 2, 0, 3, 3, 3, 3 },
    new[] { 1, 0, 1, 2, 3, 3, 3, 3 },
    new[] { 1, 1, 2, 3, 3, 3, 3 },
};

// Now consider their respective class labels
int[] outputLabels =
{
    /* Sequences  1-3 are from class 0: */ 0, 0, 0,
    /* Sequences  4-6 are from class 1: */ 1, 1, 1,
    /* Sequences 7-14 are from class 2: */ 2, 2, 2, 2, 2, 2, 2, 2
};

// Create the Hidden Conditional Random Field using a set of discrete features
var function = new MarkovDiscreteFunction(states: 3, symbols: 4, outputClasses: 3);
var classifier = new HiddenConditionalRandomField<int>(function);

// Create a learning algorithm
var teacher = new HiddenResilientGradientLearning<int>(classifier)
{
    Iterations = 50
};

// Run the algorithm and learn the models
teacher.Run(inputSequences, outputLabels);

int[] answers = inputSequences.Apply(classifier.Compute);

```