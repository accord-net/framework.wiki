# Standard regression problems

In a regression problem, we would typically have some input vectors *x* and some desired output values *y*. Note that, differently from [classification](Classification) problems, here the output values y are not restricted to be class labels, but can rather be **continuous variables or vectors**.

# Models

## Linear Regression

Let's say we have some univariate, continuous sets of input data,
and a corresponding univariate, continuous set of output data, such
as a set of points in R². A simple linear regression is able to fit
a line relating the input variables to the output variables in which
the minimum-squared-error of the line and the actual output points
is minimum.


```
// Declare some sample test data.
double[] inputs = { 80, 60, 10, 20, 30 };
double[] outputs = { 20, 40, 30, 50, 60 };

// Use Ordinary Least Squares to learn the regression
OrdinaryLeastSquares ols = new OrdinaryLeastSquares();

// Use OLS to learn the simple linear regression
SimpleLinearRegression regression = ols.Learn(inputs, outputs);

// Compute the output for a given input:
double y = regression.Transform(85); // The answer will be 28.088

// We can also extract the slope and the intercept term
// for the line. Those will be -0.26 and 50.5, respectively.
double s = regression.Slope;     // -0.264706
double c = regression.Intercept; // 50.588235
```

See [Simple Linear Regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_Linear_SimpleLinearRegression.htm)

## Multivariate Linear Regression

See [Multivariate Linear Regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_Linear_MultivariateLinearRegression.htm)

## Multiple Linear Regression

See [Multiple Linear Regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_Linear_MultipleLinearRegression.htm) and [Partial Least Squares](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_PartialLeastSquaresAnalysis.htm)

## Logistic Regression 

See [Logistic regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_LogisticRegression.htm), [Logistic Regression Analysis](http://accord-framework.net/docs/html/T_Accord_Statistics_Analysis_LogisticRegressionAnalysis.htm) and [Generalized Linear Models](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_GeneralizedLinearRegression.htm).

## Multinomial Logistic Regression (Softmax) 

See [Multinomial Logistic Regression](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_MultinomialLogisticRegression.htm).

## Support Vector Machines

See [Sequential Minimal Optimization for Regression](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_SequentialMinimalOptimizationRegression.htm), [L1-regularized logistic regression](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_ProbabilisticCoordinateDescent.htm), [L2-regularized logistic regression in the dual](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_ProbabilisticDualCoordinateDescent.htm) and [L2-regularized L2-loss logistic regression](http://accord-framework.net/docs/html/T_Accord_MachineLearning_VectorMachines_Learning_ProbabilisticNewtonMethod.htm).

## Neural Networks

See [Levenberg-Marquardt with Bayesian Regularization](http://accord-framework.net/docs/html/T_Accord_Neuro_Learning_LevenbergMarquardtLearning.htm) and [Resilient Backpropagation](http://accord-framework.net/docs/html/T_Accord_Neuro_Learning_ParallelResilientBackpropagationLearning.htm).

# Variations

## Regression models censored in time

See [Cox's Proportional Hazards Model](http://accord-framework.net/docs/html/T_Accord_Statistics_Models_Regression_ProportionalHazards.htm)