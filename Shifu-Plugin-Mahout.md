### Notice 

#### Neural Network

1. In Mahout, the ```bias=1``` comes as the first neuron in each layer that has bias neuron. Refer to the function ```trainByInstanceGradientDescent``` in the class ```org.apache.mahout.classifier.mlp.NeuralNetwork```. 

```
 private Matrix[] trainByInstanceGradientDescent(Vector trainingInstance) {
    int inputDimension = this.layerSizeList.get(0) - 1;

    Vector inputInstance = new DenseVector(this.layerSizeList.get(0));
    inputInstance.set(0, 1); // add bias
    for (int i = 0; i < inputDimension; ++i) {
      inputInstance.set(i + 1, trainingInstance.get(i));
    }...
}
```
2. InputVector is the field vector followed by the actual vector. The ```len(inputVector) = len(fieldVector)+len(actual vector)```.


3. Since ```squashFunctionList``` in Mahout ```NeuralNetwork``` class is not accessible from outside, by default, we set ```squashFunction```  (ActivationFunction) to ```sigmoid```. 

 Currently, Mahout only supports ```identity``` and ```sigmoid``` activation functions.

```
  public static DoubleFunction getDerivativeDoubleFunction(String function) {
    if (function.equalsIgnoreCase("Identity")) {
      return derivativeIdentityFunction;
    } else if (function.equalsIgnoreCase("Sigmoid")) {
      return Functions.SIGMOIDGRADIENT;
    } else {
      throw new IllegalArgumentException("Function not supported.");
    }
  }
```