Bagging/cross validation/grid search are features supported well in Shifu. While most of such features leverage bagging to split training/validation data set. This page explains how Shifu sampling performs in different algorithms or in different feature scenarios.

## Cross Validation

Cross validation is enabled by this parameter:

     ```json

        "train" : {
           ...
           "numKFold" : 5,
           ...
        }

     ```

If 'numKFold' is set not to -1. The cross validation in training is enabled. With 5 set here, you will see 5 cross validation training job. No matter how other bagging parameters set, Cross validation will ignore them. While how data is selected.

### How Cross Validation Split Data into Training/Validation

In worker, hashcode of each record will be computed according to all selected features. The hashcode formular is:


     ```python
        ( hashcode(a) * 31 + hashcode(b) ) * 31 + hashcode(c)
     ```
