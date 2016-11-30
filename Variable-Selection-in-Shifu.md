## Statistic Based Variable Selection

In stats step, KS and IV value are computed per each feature and used for variable selection. According to number of features to be selected, sort by KS or IV from large to small to do variable selection.

  * KS – What is the maximum difference in the cumulative distribution functions of the good’s/bad’s on a given feature? “Regions”/bins of impact
  * IV – Information Value – Overall strong split characteristics -- How well a variable can distinguish between categories of the response?

## Sensitivity Analysis for Variable Selection

![Sensitivity Analysis](https://github.com/ShifuML/shifu/blob/develop/images/wiki/se.PNG)

This solution works well in neural network model variable selection.

  * Train a model at first
  * Per each instance in training data, each time drop one feature and compute new score, based on such score, compute diff with original score
  * For all training data, compute mean and stddev per each diff and sort in descending for mean
  * Remove 5% configuration by user
  * Redo the same cycle until meets final number of features.
