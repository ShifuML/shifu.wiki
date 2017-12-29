## What is Variable Binning?

![Binning](https://github.com/ShifuML/shifu/blob/develop/images/wiki/binning.PNG)

  * EqualInterval
  * EqualTotal
  * EqualPositive
  * EqualNegative
  * DynamicBinning

## Default Binning Algorithm

Sort in MR is leveraged, while still performance issue in big data.

![Default Binning Algorithm](https://github.com/ShifuML/shifu/blob/develop/images/wiki/default-binning.PNG) 

## Histogram Binning Algorithm

![Histogram Binning Algorithm](https://github.com/ShifuML/shifu/blob/develop/images/wiki/histo-binning.PNG) 

## Dynamic Binning Algorithm

## How Binning is Used in Shifu?

  * KS Value
  * Information Value (IV)
  * [Woe Transform](https://github.com/ShifuML/shifu/wiki/Variable%20Transform%20in%20Shifu)
  * [Tree Model Training](https://github.com/ShifuML/shifu/wiki/Distributed%20Tree%20Ensemble%20Model%20Training%20in%20Shifu)

## Rebin Support in Shifu

 If binning is not good in stats step, we can also do rebin to merge some small bins together to make distribution better:
```shell
shifu stats -rebin -n 30 -ivr 0.98 -bic 2000
```
