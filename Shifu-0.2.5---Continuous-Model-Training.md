### Continuous Model Training
Continuous model training is a key feature to train a new model based on existing model.

### Parameter in ModelConfig.json
train:isContinuous, by default it is false.

### Notes
If current model configuration is not the same as the previous one. Shifu will train models starting from scratch. In varselect for sensitivity analysis, isContinous is always false no matter how you set.
