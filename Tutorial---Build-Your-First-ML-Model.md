## Pipeline in Shifu

TODO (Add Shifu Pipeline Image)

## How to Install Shifu

* Get latest Shifu build from [shifu download page](http://www.shifu.ml/project/download/).

    Two versions are supported, one is shifu-*-cdh-20.tar.gz which is for Hadoop version 1. The other one is shifu-*-hdp-yarn.tar.gz which is for Hadoop version 2 which is YARN platform  and tested well from Hadoop 2.2.x to Hadoop 2.7.x.

* Or build new package by [source code] (https://github.com/ShifuML/shifu) (Use 'mvn clean install' after you download source code)

* Unzip Shifu package and then configure env parameters

    `SHIFU_HOME=<folder you unzip Shifu package>`

    `PATH=${SHIFU_HOME}/bin:$PATH`

* Validate Your Installation 

   `shifu version`
  
   Shifu version and build messages will be displayed in console

## How to Run Shifu Pipeline

Shifu will parse your Hadoop platform settings and set all Hadoop conf for Shifu runtime. All logics are in bash ${SHIFU_HOME}/bin/shifu

* `shifu new <dataset name>`

    This command will create a new dataset folder for training, in the new folder, You will find some auto-created files:
    1. ModelConfig.json: Some input and model pipeline configurations and which will be discussed more later.
       
       ```json
         "basic" : {
            "name" : "turorial",
            "author" : "shifu",
            "description" : "Created at 2016-11-28 20:08:31",
            "version" : "0.2.0",
            "runMode" : "DIST",
            "postTrainOn" : false,
            "customPaths" : { }
         },
         "dataSet" : {
            "source" : "HDFS",
            "dataPath" : "hdfs:/user/shifu/DataSet1",
            "dataDelimiter" : "|",
            "headerPath" : "hdfs:/user/pengzhang/DataSet1/.pig_header",
            "headerDelimiter" : "|",
            "filterExpressions" : "",
            "weightColumnName" : "",
            "targetColumnName" : "diagnosis",
            "posTags" : [ "M" ],
            "negTags" : [ "B" ],
            "missingOrInvalidValues" : [ "", "*", "#", "?", "null", "~" ],
            "metaColumnNameFile" : "columns/meta.column.names",
            "categoricalColumnNameFile" : "columns/categorical.column.names"
          },
          ...
       ```
       
       * basic::name is the name of your data set and is the same as data set folder
       * basic::runMode can be 'local' or 'mapred'/'dist', by default is local which means run jobs on local machine; 'mapred'/'dist' means jobs are running in Hadoop platform
       * dataSet::source has two types: 'local' or 'hdfs' which means data in local or hadoop file system.
       * dataSet::dataPath is the data path for model training. If 'hdfs' source, dataPath should be files or folders in HDFS; Regex expression is supported here, for example: you can use such dataPath: hdfs:/user/shifu/{2016/01,2016/02}/trainingdata; you can take our example data in ${SHIFU_HOME}/example/cancer-judgement/ and push it into your HDFS for testing.
       * dataSet::headerPath: which is a file for data header, if it is null, first line of your dataPath will be parsed as headers.
       * dataSet::dataDelimiter & dataSet::headerDelimiter: how to parse headerPath and dataPath files
       * dataSet::filterExpressions: User-specified expressions like ' columnA == '2' ' are supported to filter data in stats and training
       * dataSet::weightColumnName: if your training or stats are based on weighted columns. For example in our risk training, it should be dollar columns which means our target is to save dollar-wise loss. If not set, it is unit-wised.
       * dataSet::targetColumnName: which column is your target column, please make sure it is successfully configured.
       * dataSet::posTags: elements in such list will be treated as positive like 1 in binary classification.
       * dataSet::negTags: elements in such list will be treated as negative like 0 in binary classification.
       * dataSet::missingOrInvalidValues: values in such list will be treated as invalid.
       * dataSet::metaColumnNameFile: meta column config file which is by default and created well in columns folder
       * dataSet::categoricalColumnNameFile: categorical column config files which list all categorical features and will be set in init step

    2. columns/categorical.column.names: Empty file which specifies categorical columns
    3. columns/Eval1score.meta.column.names: Empty file which specifies evaluation meta columns
    4. columns/forceremove.column.names: Empty file which specifies columns which will be forced to remove in model training
    5. columns/forceselect.column.names: Empty file which specifies columns which will be forced to selected in model training
    6. columns/meta.column.names: Empty file which specifies columns like ID column    
   
* `cd <dataset name>;shifu init`

     All next steps should be run in 

* `shifu stats`

* `shifu norm`

* `shifu varsel`

* `shifu train`

* `shifu eval`

   