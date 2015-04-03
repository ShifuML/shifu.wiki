# Persist Sensitivity Analysis Output to HDFS

In Shifu 0.2.4, sensitivity analysis is used for variable selection. While sensitivity report is not persisted. In Shifu 0.2.5, when variable is selected, the report output will be stored into HDFS folder: "/user/${user}/ModelSets/%{dataset_name}/varselectStats/se-r-00000".
