  Starting from Shifu 0.9.0, Shifu has provided native and distributed support on tree ensemble models like Random Forest (RF) and Gradient Boosted Trees (GBT or GBM).
  
## Pros of Shifu's tree ensemble implementation:

  * Distributed model training based on Hadoop to accelerate training process
  * Large scale data volume and more than 2000 features are supported well in Shifu
  * Native support for categorical features, no need feature transformation
  * Easy to deploy compressed model of trees to production
  * Very good model performance especially in GBT
  * Bagging of GBT/RF are supported well and improve model performance well.

## Introduction of tree ensemble implementation in Shifu

![Iteration of Tree Ensemble Model Building](https://github.com/ShifuML/shifu/blob/develop/images/wiki/distributed-trees.PNG)

  * Data are split by records and into multiple workers;
  * Master chooses nodes and send to workers for node statistics;
  * When node statistics collected into master, tree is grown in master and generate new nodes which will be sent to workers for next node statistics. If tree is stopped according to max depth or others like minInfoGain, and number of trees set in params are done, the whole model training are then stopped.
  * Every iteration worker receives current tree updates and predict new nodes and do statistics; binning is important here as statistics are all on bins.
  * Different between RF and GBT is that, RF are all trained together while GBT each time only one tree is trained later new residency will be trained as a new tree.

## Configuration parameters of Tree Model in Shifu

```json
  "train" : {
    "baggingNum" : 5,                   # number of bagging jobs
    "baggingWithReplacement" : true,    # if sampling with replacement, in GBT, this is disabled why in RF, this is enabled by default
    "baggingSampleRate" : 1,
    "validSetRate" : 0.2,
    "numTrainEpochs" : 1000,
    "epochsPerIteration" : 1,
    "trainOnDisk" : false,
    "isContinuous" : false,
    "workerThreadCount" : 4,
    "algorithm" : "GBT",
    "params" : {
        "TreeNum":500,
        "FeatureSubsetStrategy": "ALL",
        "MaxDepth": 7,
        "Impurity":"variance",
        "LearningRate": 0.1,
        "MinInstancesPerNode": 1,
        "MinInfoGain": 0.0,
        "Loss": "squared"
    },
    ...
  },
```

## Model Format and Model Deployment

TODO


  