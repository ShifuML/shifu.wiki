# Why Tensorflow on SHIFU?
Tensorflow has very rich community. Many state-of-art machine learning model are implemented by it. Intergration with tensorflow could make SHIFU not only just support NN and GBDT, but also support more modern models. Giving modeler more potential to improve performance. Besides, python-based Tensorflow could give SHIFU an opportunity to provdie python editor. It would be more flexible and free than Configuration.

# How to Create SHIFU package with Tensorflow
1. Download shifu code from https://github.com/ShifuML/shifu/tree/develop
2. mvn install under shifu project. In this step, make sure to install shifu.jar into local maven repository
3. Download shifu-tensorflow from https://github.com/ShifuML/shifu-tensorflow
4. ./package-shifu.sh under shifu-tensorflow
5. And then you will get a "shifu-0.12.1-SNAPSHOT-hdp-yarn.tar.gz" which is shifu with tensorflow
6. Rest would be same as original shifu installing.

# How to start a Tensorflow training job
Running Tensorflow in SHIFU is very easy. If you are running Shifu NN, just change ModelConfig.json: "train"->"algorithm" to "Tensorflow".
Any other parameters could be unchanged.

# Advanced Usage
## SHIFU_HOME/conf/global-default.xml: 
Here we config timeout, worker memory etc. Once parameters has "<!-- Could change by User -->"it mean you can change it.
1. shifu.task.executor.jvm.opts: This is each worker's java memory. Not means memory that tensorflow could use.
2. shifu.ps.memory: Memory of Parameter server
3. shifu.ps.vcores: CPU Core of Parameter server
4. shifu.ps.instances: Number of Parameter server
5. shifu.worker.memory: Memory of each tensorflow worker
6. shifu.worker.vcores: CPU Core of each tensorflow worker
7. shifu.worker.instances: number of workers. We DO NOT recommend user to change it. instead shifu will change it by the number of input files.

## SHIFU_HOME/scripts/ssgd_monitor.py
It is tensorflow python script which is executed on each worker/ps container.
If user want to use more advanced model instead of NN, you could change this file directly.
Here is reference you need: https://www.tensorflow.org/api_docs/python。

# ![](C:\Users\webai\Desktop\Fault-tolerance.PNG)

