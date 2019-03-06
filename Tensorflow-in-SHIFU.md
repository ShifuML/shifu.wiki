# Why Tensorflow in SHIFU
Tensorflow has very rich community. Many state-of-art machine learning model are implemented by it. Intergration with tensorflow could make SHIFU not only just support NN and GBDT, but also support more modern models. Giving modeler more potential to improve performance. Besides, python-based Tensorflow could give SHIFU an opportunity to provdie python editor. It would be more flexible and free than Configuration.

# How to Create SHIFU package with Tensorflow
1. Download shifu code from https://github.com/ShifuML/shifu/tree/master
2. mvn install under shifu project. In this step, make sure to install shifu.jar into local maven repository
3. Download shifu-tensorflow from https://github.com/ShifuML/shifu-tensorflow
4. ./package-shifu.sh under shifu-tensorflow
5. And then you will get a "shifu-0.12.1-SNAPSHOT-hdp-yarn.tar.gz" which is shifu with tensorflow
6. Rest would be same as original shifu installing.

# How to start a Tensorflow training job
Running Tensorflow in SHIFU is very easy. Just change ModelConfig.json: "train"->"algorithm" to "Tensorflow".
Any other parameters could be unchanged.

# Advanced Usage
conf/global-default.xml: here we config timeout, worker memory etc.
1. 


