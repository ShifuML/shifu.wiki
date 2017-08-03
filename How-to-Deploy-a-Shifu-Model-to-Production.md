Shifu is not only a model training framework which is used to train a high-performance machine learning model, but also a good execution framework to support different kinds of model format. The major formats are two, one is PMML- standard machine learning model description, the other is native binary model format. PMML format and native format are both supported in LR/NN/RF/GBDT algorithms. 

## PMML 

### How to Export to a PMML Model

After model is trained well in train step, by export command you can export to pmml format 

```bash
shifu export -t pmml
```

An example of NN exported PMML model can be found in [NN PMML](https://github.com/zhangpengshan/shifu-nn-run-example/blob/master/nn-model-run-example/src/main/resources/model/ATOM17_SEG3_35.pmml). By using [jPMML](https://github.com/jpmml/jpmml), such model is executed well, sample code can be found in [NN Example Code](https://github.com/zhangpengshan/shifu-nn-run-example/blob/master/nn-model-run-example/src/main/java/ml/shifu/nn/Main.java). 

An example of tree ensemble model (RF/GBDT) can be found in [Tree PMML Model](https://github.com/ShifuML/shifu/blob/develop/src/test/resources/dttest/model/model-5.pmml). Such model can also be executed by [jPMML](https://github.com/jpmml/jpmml). 

## Native Binary Format










 