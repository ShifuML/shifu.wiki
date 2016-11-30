## Grid Search in Shifu

If you set parameters in train#params to list, training in Shifu will be treated as Grid Search.

```json
    "params" : {
      "NumHiddenLayers" : [1, 2],
      "ActivationFunc" :  [ ["tanh"], [ "Sigmoid", "Sigmoid" ] ],
      "NumHiddenNodes" : [ [50], [45, 45 ] ],
      "LearningRate" : [0.1, 0.2],
      "Propagation" : "Q"
    },
```

All combinations will be treated as model training parameters and after a model is trained, last validation error is used to select the best one. At last, when you check your ModelConfig.json with best parameters setting well.

## Random Search in Shifu

If two many combinations in Shifu grid search and size is over 30, random search is enabled automatically to select by default 30 combinations and then train model and select best parameters by validation error.

Two parameters in shifuconfig can be tuned for grid search and random search.

```shell
 ## each round how many jobs can be running, if bagging is 10, two rounds of bagging with each one 5 guagua jobs 
shifu.train.bagging.inparallel=5

## if number of hyper parameter composite over such threshold, random search will be enabled. 
shifu.gridsearch.threshold=30
```

## One Sample for Tree Model Grid Search in Shifu

The same as NN, just set parameters in training to be list, training will be treated as grid search.

```json
     "params" : {
        "TreeNum":[10, 50, 100],
        "FeatureSubsetStrategy": ["ALL", 'ONETHIRD', "HALF"],
        "MaxDepth": 8,
        "MaxStatsMemoryMB": 256,
        "Impurity":"variance",
        "LearningRate": [0.1, 0.5, 0.05],
        "MinInstancesPerNode": 1,
        "MinInfoGain": 0.0,
        "Loss": "squared"
    },
```
