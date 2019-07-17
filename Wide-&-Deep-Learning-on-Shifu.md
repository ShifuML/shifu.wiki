![Wide & Deep Learning on Shifu](https://1.bp.blogspot.com/-Dw1mB9am1l8/V3MgtOzp3uI/AAAAAAAABGs/mP-3nZQCjWwdk6qCa5WraSpK8A7rSPj3ACLcB/s1600/image04.png)
*Logo of Wide & Deep is copyright from [Google AI Blog](https://ai.googleblog.com).

# Why Wide & Deep Learning? 
Deep learning is widely used in the machine learning area for its stronger ability in generalization. But when considering memorization, it may not as efficient as wide models. So can we combine the wide and deep model together? That's a brilliant idea lead to the wide and deep model. A detail introduction about the wide & Deep learning models you can see this [google blog](https://ai.googleblog.com/2016/06/wide-deep-learning-better-together-with.html).

We have implemented the wide & deep learning model(WDL) in Shifu based on the following consideration: 
1. Provide user ability to use wide and deep learning model in Shifu with limited changes in the config file. 
2. Provide user a choice for large amounts of sparse features and category features. We have implemented the model with feature well support sparse inputs and embed inputs.
3. The wide and deep learning model is the first step for this category of models. Based on this, we will adopt more models into shifu, such as wide and GBDT models. 


# How to use Wide & Deep model in Shifu? 
Running WDL in SHIFU is very easy. The only change from Shifu NN is ModelConfig.json: "train"->"algorithm" to "WDL" and specify the "NumEmbededColumnIds".
![WDL Configuration](https://github.com/wuhaifengdhu/shifu/raw/add_wdl_learning_rate/images/wiki/wdl-config.PNG)

Compared with Shifu native NN, more parameters can be tuned in train#params part if 'WDL' is selected in train#algorithm:

# Overview of Wide & Deep Learning in Shifu
![Wide & Deep](https://github.com/wuhaifengdhu/shifu/blob/add_wdl_learning_rate/images/wiki/wideAndDeep.png)
## How does Wide & Deep Learning work