## Multiple Folders as Input

  Sometimes, data are organized like monthly folder /a/b/2016/02. If user would like to user 3 months of data to do training and later 2 months of data to do testing. Shifu supports such feature well by regex expression in dataPath:

```json
 "dataPath" : "/a/b/{2016/02,2016/03,2016/04}",
```
  

## Use specific queue instead of default queue. Resource in default queue is small and try another one.

```shell
File: $SHIFU_HOME/conf/shifuconfig
hadoopJobQueue=<your queue>
```

## 'workerThreadCount' in Shifu:

  In file your ModelConfig.json #train part, you can tune such parameter. Increase such count to 8 or even more sometimes cannot speed training jobs. The reason is that our training is CPU-bound. Set to more means use more threads in workers, if more tasks in one machine, cpu usage will be very high and the speed even can be slow down. Suggest default value with 4.

## Decrease ‘guagua.min.workers.ratio’ (by default 0.99)

  In file: $SHIFU_HOME/conf/shifuconfig. Bulk sync in each epochs is used to train model in Shifu. Means in each iteration, say 100 workers, master need wait for 100 workers done then start another epoch. To mitigate straggler workers, one config ‘guagua.min.workers.ratio’ config, by default in Shifu is 0.99 means each epoch will only wait for 99 workers and ignore the slowest one. Set it to small like 0.95 or even 0.90 may be very helpful especially for a busy cluster. But not too small which may not be good for accuracy.

## Increase ‘guagua.split.maxCombinedSplitSize’ (by default 268435456)

  In File: $SHIFU_HOME/conf/shifuconfig; If many workers in your training jobs, bagging num is also high. Sometimes you may cannot get enough workers in a busy cluster. Please try to increase this value to 536870912 to decrease workers to half.

## Continuous training: isContinuous

  In File: your ModelConfig.json #train part; If you’d like to train 1000 iterations, whole job may be 2 hours, for stability, you can train 500 iterations firstly and then start train step again to do continuous training if isContinuous is set to true.

## How to Support Two Types of Running with the Same Input?

  By specifying  your ModelConfig.json #train customizedPaths, Input training path can be changed to a dedicated folder path. This is flexible if you have a data set run to train and you'd like to trigger another training job with different parameters, you can copy ModelConfig and ColumnConfig to other data set and specify the training input data to the same data path. Which can make new shifu running start from training.

```json
    "customPaths" : { 
          "normalizedDataPath" : "/demo/tmp/NormalizedData/",
          "cleanedDataPath" : "/tmp/CleanedData/",
    }
```

## Can I Specify Different Validation Set and Not to Use Sampling to Get Validation Set?

  By set validationDataPath in dataSet part, schema should be the same as training dataHeader, then no matter how you set baggingSampleRate in training, such data set will be used as validation set.

```json
  "dataSet" : {
    "source" : "hdfs",
    "dataPath" : "/apps/risk/data/dev/",
    "dataDelimiter" : "\u0007",
    "headerPath" : "/apps/risk/data/dev/.pig_header",
    "headerDelimiter" : "\u0007",
    "validationDataPath" : "/apps/risk/data/validation/"
    ...
  }
```

## Where Can I Find All Configuration Supported in Shifu?

1. User-specified properties in ModelConfig.json, please check this [Meta Configuration File](https://github.com/ShifuML/shifu/blob/develop/src/main/resources/store/ModelConfigMeta.json)

2. System related properties in ${SHIFU_HOME}/conf/shifuconfig [here](https://github.com/ShifuML/shifu/blob/develop/src/main/resources/conf/shifuconfig).

## How to Verify if 'filterExpressions' Works?

'filterExpression' is a very important feature for user to be flexible to operate their input data set, while as issues in it is not easy to debug, a new feature can be used to test if it works or not:
https://github.com/ShifuML/shifu/wiki/Filter-Expressions-Testing-for-Train-Dataset-or-Eval-Dataset

## Model Checkpoint in Training

Two kinds of model checkpoint mechanism are supported native in Shifu training:
### 1. Temporal model per some epochs
Temporal models are stored into hdfs://<model sets folder>/<model set name>/tmp/modelsTmp/model0-100.nn (which means it is models in 100 epochs of training).  

### 2. Final model check pointed per some epochs
Final models are stored into hdfs://<model sets folder>/<model set name>/models/model0.nn. 
* For neural network training every (train#epochs)/25, model would be check-pointed in its final location hdfs://<model sets folder>/<model set name>/models/model0.nn.

```bash
-rw-r--r--   3 zhang supergroup       7047 2018-12-19 00:23 ModelSets/demo/tmp/modelsTmp/model0-100.nn
-rw-r--r--   3 zhang supergroup      13512 2018-03-16 01:48 ModelSets/demo/tmp/modelsTmp/model0-120.nn
-rw-r--r--   3 zhang supergroup      13501 2018-03-16 01:48 ModelSets/demo/tmp/modelsTmp/model0-140.nn
-rw-r--r--   3 zhang supergroup      13502 2018-03-16 01:48 ModelSets/demo/tmp/modelsTmp/model0-160.nn
-rw-r--r--   3 zhang supergroup      13486 2018-03-16 01:48 ModelSets/demo/tmp/modelsTmp/model0-180.nn
-rw-r--r--   3 zhang supergroup       7157 2019-05-14 02:57 ModelSets/demo/tmp/modelsTmp/model0-20.nn
-rw-r--r--   3 zhang supergroup      13509 2018-03-16 01:48 ModelSets/demo/tmp/modelsTmp/model0-200.nn
-rw-r--r--   3 zhang supergroup       7131 2019-05-14 02:57 ModelSets/demo/tmp/modelsTmp/model0-40.nn
-rw-r--r--   3 zhang supergroup       7049 2018-12-19 00:23 ModelSets/demo/tmp/modelsTmp/model0-60.nn
```

* For GBDT, every (train#params#trees/10) to store final GBDT model in hdfs://<model sets folder>/<model set name>/models/model0.gbt.

Q: How to eval one temporal model or one check-pointed model?
A: 
1. Replace the final model in the one in hdfs://<model sets folder>/<model set name>/models/ with hdfs://<model sets folder>/<model set name>/tmp/modelsTmp/model0-XXX.nn(gbt);
2. Download such temporal model to local <data set>/models folder and rename it to model0.nn or model0.gbt;
3. If using bagging, please be careful of if model0.nn or model1.nn, here 0 or 1 is bagging number;
4. When you download model from hdfs to local, probably you will see such error: Checksum Exception, please remove hdfs checksum file(.model0.nn.crc) in both local and hdfs model path.


