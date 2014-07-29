## Models supported by different ML frameworks

|Framework| Neural Network| Logistic Regression|Decision Tree   | Support Vector Machine | 
|--------|--------|--------|-------|-------|
| [Encog](http://www.heatonresearch.com/encog) | Yes with multiple optimizations|Yes | Yes in C#,coming soon for Java version|Yes, use libsvm|
|[WEKA](http://www.cs.waikato.ac.nz/ml/weka/)|Yes|Yes |Yes with seleveral variants|Yes|
|[Mahout](https://mahout.apache.org/users/basics/algorithms.html)|Yes|Yes|Random Forest|Yes |
|[Spark](http://spark.apache.org/docs/latest/mllib-guide.html)|No|Yes|Yes|Yes|
|[H2o](http://docs.0xdata.com/resources/algoroadmap.html)|No|Yes|Random Forest|No|



##  Model Comparison

|Framework|model|class name|parent class/interface|Training method|retrieve training result|evalution method|Basic Data Structure|Notes|
|----|----|---|----|----|----|---|----|----|---|
|Encog|Neural Network|BasicNetork|NeuralNetwork|compute (MLDataSet data)|getWeights():double[]|compute()|MLData: Double[], MLDataSet: Set<Double[]>|Various training and propagation methods|
|Encog|Logistic Regression|BasicNetork|NeuralNetwork|compute (MLDataSet data)|getWeights():double[]|compute()||
|Spark|Logistic Regression|LogisticRegressionModel|GeneralLinearModel, ClassificationModel|train(RDD data)|weights():double[]|predict(RDD<Vector>):RDD<Double>|RDD: Resilient Distributed Dataset|weights: intercept followed by weight list|
|Mahout|Neural Network|MultilayerPerceptron|NeuralNetwork|trainOnline(Vector instance)|getWeightMatrices():Matrix|getOutput(Vector):Vector|Vector, Matrix: List <Vector> |1.inputVector:inputFields followed by actualValues <br />2.bias=1 comes as the first neuron in each non-final layer|
|Mahout|Logistic Regression|OnlineLogisticRegression|AbstractOnlineLogisticRegression|train(Vector actual, Vector instance)|getBeta(): Matrix|classifyScalar(Vector instance):double||



## Machine Learning Frameworks
###  [Encog](http://www.heatonresearch.com/encog)
Encog support SVM and multiple neural network variants. It mainly focuses on classification with neural network.

 Encog facilitates various "patterns"(such as ART and RBF) with different training and propagation techniques, to support a variety of advanced algorithms.
 
Encog is a trademark.The Encog framework is licensed under the Apache License 2.0.  
### [WEKA](http://www.cs.waikato.ac.nz/ml/weka/)
 WEKA is  a collection of machine learning algorithms for data mining tasks.It covers almost all common algorithms such as decision tree, regression and clustering. But some many advanced algorithms are missing.
 
 WEKA supports PMML right now.
 
 WEKA is issued under the GNU General Public License.  
 
### [Mahout](https://mahout.apache.org/users/basics/algorithms.html)
 
 Mahout focuses on scalability.  It contains a set of algorithms for clustering, classification and collaborative filtering. It is strong in recommendation.

Particularly, Logistic Regression and Random Forest are supported by Mahout.
 
 Mahout is under Apache License, Version 2.0.
 
### [Spark](http://spark.apache.org/docs/latest/mllib-guide.html)

Spark is a fast memory-optimized execution engine with Python/Java/Scala APIs. MLlib is Spark implementation of some common machine learning algorithms, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

It supports linear support vector machine (SVM), logistic regression and decision tree, advanced neural network algorithms are coming soon.

MLlib is mainly developed via Scala.
 
 
### [H2o](http://docs.0xdata.com/resources/algoroadmap.html)
 
 H2o is an engine to run machine learning at scale, with RESTful API and user interface.  It’s an in-memory data engine specifically designed for running various types of statistical computations.
 
It support Random Forest, regression and classification algorithms such as Gradient Boosted Trees and Generalized linear model, K-means clustering, and deep learning.

H2o is licensed under the Apache License Version 2.0.




 
## Related Projects
#### [Apatch Hama](https://hama.apache.org)
 
 Apache Hama is another project that does advanced analytics beyond MapReduce. Hama uses Bulk Synchronous Parallel model on the top of Hadoop, which can be more effective than "plain" MapReduce.
 
  To run such iterative data analysis applications more efficiently, Hama offers pure Bulk Synchronous Parallel computing engine. It does not contain any ML algorithms by itself.
  
  Hama is licensed under the Apache License 2.0. 
 
## Useful Links
### Machine Learning Tutorials
[Unsupervised Feature Learning and Deep Learning](http://ufldl.stanford.edu/wiki/index.php/UFLDL_Tutorial)
### Input Datasets
[UCI Machine Learning Dataset](http://archive.ics.uci.edu/ml/datasets.html)