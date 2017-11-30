Shifu is not only a high-performance machine learning model training framework, but also a good execution framework to support different kinds of model formats. The major formats are two in Shifu, one is [PMML](http://dmg.org/pmml/v4-3/GeneralStructure.html) - standard machine learning model description, the other is native binary model format. PMML format and native format are both supported in LR/NN/RF/GBDT algorithms. 

## PMML 

### How to Export to a PMML Model

After model is trained well in train step, by using export command you can get a PMML models in local pmmls folder. 

```bash
shifu export -t pmml
```

Sample NN PMML model can be found in [NN PMML](https://github.com/zhangpengshan/shifu-nn-run-example/blob/master/nn-model-run-example/src/main/resources/model/ATOM17_SEG3_35.pmml). By using [jPMML](https://github.com/jpmml/jpmml), such model is executed well in prediction, sample code can be found in [NN Example Code](https://github.com/zhangpengshan/shifu-nn-run-example/blob/master/nn-model-run-example/src/main/java/ml/shifu/nn/Main.java)， which means in production you can deploy such PMML model by a PMML execution engine.

Sample tree ensemble model (RF/GBDT) can be found in [Tree PMML Model](https://github.com/ShifuML/shifu/blob/develop/src/test/resources/dttest/model/model-5.pmml). Such model can also be executed by [jPMML](https://github.com/jpmml/jpmml). 

## Native Binary Format

### GBDT/RF Binary Model

GBDT/RF is native binary model format in Shifu. After training such models can be found in your local models folder with postfix rf or gbt. The reason to compress the model is to get a smaller size in case of some applications like GBDT with 3000 trees. Our test in 3000 trees with depth 6 is about 4MB. Sample model can be found [here](https://github.com/ShifuML/shifu/blob/develop/src/test/resources/dttest/model/cam1.gbt). Binary execution engine code is [IndependentTreeModel](https://github.com/ShifuML/shifu/blob/develop/src/main/java/ml/shifu/shifu/core/dtrain/dt/IndependentTreeModel.java). The only dependency to depeloy such prediction engine is shifu-*.jar and guagua-*.jar, which is very easy to be integrated into your production code. Check here for [jar dependency](https://github.com/zhangpengshan/shifu-tree-run-example/blob/master/tree-model-run-example/src/main/bash/run.sh#L45). 

Compared with PMML format tree ensemble model, our execution engine performs much better for SLA. For 2000 depth-6 trees, the average execution time is 3ms while PMML is over 50ms.

Please check [code](https://github.com/zhangpengshan/shifu-tree-run-example) for such binary model scoring.

### NN Binary Format

As Encog is leveraged in NN training, the default model format is encog format like [example](https://github.com/ShifuML/shifu/blob/develop/src/test/resources/dttest/model/nn/encog.nn). While such Encog NN model doesn't contain feature transform part, to support a self-containable model, a binary format model is defined, check one sample [here](https://github.com/ShifuML/shifu/blob/develop/src/test/resources/dttest/model/nn/binary.nn). This binary model can be executed by [IndependentNNModel](https://github.com/ShifuML/shifu/blob/develop/src/main/java/ml/shifu/shifu/core/dtrain/nn/IndependentNNModel.java). The only dependencies are shifu-*.jar, guagua-*.jar, encog-core-3.0.0.jar and slf4j log jars.

The reason why binary format is to get smaller model and the average SLA is much better compared with PMML NN model. Our execution predicts a average 2ms NN model, while it is 10ms in jPMML engine. 

Please check [code](https://github.com/zhangpengshan/shifu-nn-run-example/blob/master/nn-model-run-example/src/main/java/ml/shifu/nn/IndeMain.java) for such binary model scoring.

### One Unified NN/RF/GBDT Bagging Model

In the before, if 5 bagging models are generated, they are independent model specs; and in production, such 5 models have to be deployed and executed independently. This causes two issues:
 1. Not easy to deploy
 2. Bad efficiency in prediction since every model needs to do transform before feeding into NN prediction.

To solve such issues, Shifu supports a unified NN/RF/GBDT Bagging model for both PMML and binary format by these two commands:

```bash
shifu export -t bagging
```

```bash
shifu export -t baggingpmml
```

The first bagging model, which is in local onebaggingmodel/model.bnn(model.brf or model.bgbt), is binary model can be executed by the same [IndependentNNModel](https://github.com/ShifuML/shifu/blob/develop/src/main/java/ml/shifu/shifu/core/dtrain/nn/IndependentNNModel.java) or [IndependentTreeModel](https://github.com/ShifuML/shifu/blob/develop/src/main/java/ml/shifu/shifu/core/dtrain/dt/IndependentTreeModel.java). The second command will export one PMML bagging model in pmmls folder.

One bagging native model is proved to be a good performance in production because of high-efficient prediction engine in Shifu and feature transform will be executed once no matter how many models. So far, although PMML unified bagging model is only one model spec but feature transform still not once.








 












 