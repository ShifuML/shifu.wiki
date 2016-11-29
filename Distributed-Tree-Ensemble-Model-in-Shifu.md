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

## Configuration parameters of Tree Model in Shifu

```json
  "train" : {
    "baggingNum" : 5,
    "baggingWithReplacement" : true,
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


  