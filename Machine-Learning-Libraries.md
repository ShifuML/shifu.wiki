### Table of Content

* [Machine learning libraries and models](#machine-learning-libraries-and-models)
* [The usage of different models](#the-usage-of-different-models)
* [Machine learning libraries](#machine-learning-libraries)
* [Useful Links for dataset and tutorial](#useful-links)

### Machine learning libraries and models

|Framework| Neural Network| Logistic Regression|Decision Tree   | Support Vector Machine | 
|--------|--------|--------|-------|-------|
| [Encog](http://www.heatonresearch.com/encog) | Yes with multiple optimizations|Yes | Yes in C#,coming soon for Java version|Yes, use libsvm|
|[WEKA](http://www.cs.waikato.ac.nz/ml/weka/)|Yes|Yes |Yes with several variants|Yes|
|[Mahout](https://mahout.apache.org/users/basics/algorithms.html)|Yes|Yes|Random Forest|Yes |
|[Spark](http://spark.apache.org/docs/latest/mllib-guide.html)|No|Yes|Yes|Yes|
|[H2o](http://docs.0xdata.com/resources/algoroadmap.html)|No|Yes|Random Forest|No|
|[Hama](https://hama.apache.org)|Yes|Yes|No|No|


###  The usage of different models

<iframe src="//www.slideshare.net/slideshow/embed_code/37553621" width="427" height="356" frameborder="0" marginwidth="0" marginheight="0" scrolling="no" style="border:1px solid #CCC; border-width:1px; margin-bottom:5px; max-width: 100%;" allowfullscreen> </iframe> <div style="margin-bottom:5px"> <strong> <a href="https://www.slideshare.net/LisaHua/machine-learning-models" title="Machine learning models" target="_blank">Machine learning models</a> </strong> from <strong><a href="http://www.slideshare.net/LisaHua" target="_blank">Lisa Hua</a></strong> </div>

|Framework|model|class name|parent class/interface|Training method|retrieve training result|evalution method|Basic Data Structure|Notes|
|----|----|---|----|----|----|---|----|----|---|
|Encog|Neural Network|BasicNetwork|NeuralNetwork|propagation.iteration()|getWeights():double[]|compute()|MLData: Double[], MLDataSet: Set<Double[]>|Various training and propagation methods|
|Encog|Logistic Regression|BasicNetwork|NeuralNetwork|propagation.iteration()|getWeights():double[]|compute()||
|Spark|Logistic Regression|LogisticRegressionModel|GeneralLinearModel, ClassificationModel|train(RDD data)|weights():double[]|predict(RDD<Vector>):RDD<Double>|RDD: Resilient Distributed Dataset|weights: intercept followed by weight list|
|Mahout|Neural Network|MultilayerPerceptron|NeuralNetwork|trainOnline(Vector instance)|getWeightMatrices():Matrix|getOutput(Vector):Vector|Vector, Matrix: List <Vector> |1.inputVector:inputFields followed by actualValues <br />2.bias=1 comes as the first neuron in each non-final layer|
|Mahout|Logistic Regression|OnlineLogisticRegression|AbstractOnlineLogisticRegression|train(Vector actual, Vector instance)|getBeta(): Matrix|classifyScalar(Vector instance):double||



### Machine learning libraries
####  [Encog](http://www.heatonresearch.com/encog)
Encog support multiple neural network variants and SVM. It mainly focuses on classification with neural network.

 Encog facilitates various "patterns"(such as ART and RBF) with different training and propagation techniques, to support a variety of advanced algorithms.
 
#### [WEKA](http://www.cs.waikato.ac.nz/ml/weka/)
 WEKA is  a collection of machine learning algorithms for data mining tasks.It covers almost all common algorithms such as decision tree, regression and clustering.
 
 WEKA supports PMML right now.
 
#### [Mahout](https://mahout.apache.org/users/basics/algorithms.html)
 
 Mahout focuses on scalability.  It contains a set of algorithms for clustering, classification and collaborative filtering. It is strong in recommendation.
 
#### [Spark](http://spark.apache.org/docs/latest/mllib-guide.html)

Spark is a fast memory-optimized execution engine with Python/Java/Scala APIs. MLlib is Spark implementation of some common machine learning algorithms, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

It supports logistic regression, SVM, and decision tree, advanced neural network algorithms are coming soon.

MLlib is mainly developed via Scala.
 
#### [H2o](http://docs.0xdata.com/resources/algoroadmap.html)
 
 H2o is an engine to run machine learning at scale, with RESTful API and user interface.  It’s an in-memory data engine specifically designed for running various types of statistical computations.
 
It support Random Forest, regression and classification algorithms such as Gradient Boosted Trees and Generalized linear model, K-means clustering, and deep learning.

#### [Hama](https://hama.apache.org)
 
 Apache Hama is another project that does advanced analytics beyond MapReduce. Hama uses Bulk Synchronous Parallel model on the top of Hadoop, which can be more effective than "plain" MapReduce.
 
  To run such iterative data analysis applications more efficiently, Hama offers pure Bulk Synchronous Parallel computing engine. Hama has Logistic Regression and Neural Network model right now.
  
### Useful Links
#### Machine Learning Tutorials
[Unsupervised Feature Learning and Deep Learning](http://ufldl.stanford.edu/wiki/index.php/UFLDL_Tutorial)
#### Input Datasets
[UCI Machine Learning Dataset](http://archive.ics.uci.edu/ml/datasets.html)