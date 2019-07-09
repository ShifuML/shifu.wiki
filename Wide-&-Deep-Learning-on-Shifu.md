![Wide & Deep Learning on Shifu](https://1.bp.blogspot.com/-Dw1mB9am1l8/V3MgtOzp3uI/AAAAAAAABGs/mP-3nZQCjWwdk6qCa5WraSpK8A7rSPj3ACLcB/s1600/image04.png)
*Logo of Wide & Deep is copyright from [Google AI Blog](https://ai.googleblog.com).

# Why Wide & Deep Learning? 
The human brain is a sophisticated learning machine, forming rules by memorizing everyday events (“sparrows can fly” and “pigeons can fly”) and generalizing those learnings to apply to things we haven't seen before (“animals with wings can fly”). Perhaps more powerfully, memorization also allows us to further refine our generalized rules with exceptions (“penguins can't fly”). As we were exploring how to advance machine intelligence, we asked ourselves the question—can we teach computers to learn like humans do, by combining the power of memorization and generalization?

It's not an easy question to answer, but by jointly training a wide linear model (for memorization) alongside a deep neural network (for generalization), one can combine the strengths of both to bring us one step closer. At Google, it was called Wide & Deep Learning. It's useful for generic large-scale regression and classification problems with sparse inputs (categorical features with a large number of possible feature values), such as recommender systems, search, and ranking problems.

# How to use Wide & Deep model in Shifu? 
```json
 "train" : {
    "baggingNum" : 1,
    "baggingWithReplacement" : false,
    "baggingSampleRate" : 1.0,
    "validSetRate" : 0.1,
    "numTrainEpochs" : 1000,
    "isContinuous" : true,
    "workerThreadCount" : 4,
    "algorithm" : "WDL",
    "params" : {
        "wideEnable" : true,
        "deepEnable" : true,
        "embedEnable" : true,
        "Propagation" : "B",
        "LearningRate": 0.5,
        "NumHiddenLayers": 1,
        "NumEmbedColumnIds": [2,3,5,6,7,9,10,11,12,13,14,16,17,20,21,22,23,24,25,32,35,37,40,124,125,128,129,238,266,296,298,300,319,384,390,391,402,403,406,407,408,409,410,411,412,413,414,415,416,417,418,420,421,441,547,549,550,552,553,554,555,627,629],
        "ActivationFunc": ["tanh"],
        "NumHiddenNodes": [30],
        "WDLL2Reg": 0.01
    },
    "customPaths" : { }
  }
```

# Overview of Wide & Deep Learning in Shifu
![Wide & Deep](https://github.com/wuhaifengdhu/shifu/blob/add_wdl_learning_rate/images/wiki/wideAndDeep.png)
## How does Wide & Deep Learning work