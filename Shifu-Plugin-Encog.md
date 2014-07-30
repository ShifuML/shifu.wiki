### Encog EG file format

1. [EG file](http://www.heatonresearch.com/wiki/EG_File) 

  By default, Encog models are stored in the format of EG file. **Depending on different versions of Encog, some  changes are needed** to load the EG file using ```PersistBasicNetwork```:
  * Remove the first line: e.g., encog,BasicNetwork,java,3.1.0,1,1328887171549
  * Append multiple lines of weights into one line and remove some : e.g. ```weights=##0    ##double#3511  ..##end``` should be changed to ```weights=   -0.7086695506,....``` 

2. [BasicNetwork EG file](http://www.heatonresearch.com/wiki/BasicNetwork_EG_File) and [Feedforward Structure](http://www.heatonresearch.com/wiki/Weight#Feedforward_Structure)
  
![Feedforward Structure](http://www.heatonresearch.com/w/images/0/05/Method-ff-2.png)

                                                    
* [PMML Neural Network](http://www.dmg.org/v4-2-1/NeuralNetwork.html#xsdElement_NeuralNetwork)
  Skeleton
                            
           <NeuralNetwork functionName=”regression”> (models)
            <MiningSchema></MiningSchema> (how to use the input data)
            <LocalTransformation></LocalTransformation> (specify derived field)
            <NeuralInput></NeuralInput> (Input layer, which field should be used)
            <NeuralLayers> (Layers,not include input layer and output layer)
             <NeuralLayer activationFunction=”logistic”>
              <Neuron id=”X,Y” bias=”0.0”>
               <Con from=”X-1,Y” weight=””> 
              </Neuron>
             </NeuralLayer>
            </NeuralLayers>
            <NeuralOutputs numberOfOutputs="1">
             <NeuralOutput outputNeuron="3,0"></NeuralOutput >
            </NeuralOutputs>
           </NeuralNetwork>




1. setWeight()

```
	public final void setWeight(final int fromLayer, final int fromNeuron,
			final int toNeuron, final double value) {
		this.structure.requireFlat();
		final int fromLayerNumber = getLayerCount() - fromLayer - 1;
		final int toLayerNumber = fromLayerNumber - 1;

		if (toLayerNumber < 0) {
			throw new NeuralNetworkError(
					"The specified layer is not connected to another layer: "
							+ fromLayer);
		}

		final int weightBaseIndex 
			= this.structure.getFlat().getWeightIndex()[toLayerNumber];
		final int count 
			= this.structure.getFlat().getLayerCounts()[fromLayerNumber];
		final int weightIndex = weightBaseIndex + fromNeuron
				+ (toNeuron * count);

		this.structure.getFlat().getWeights()[weightIndex] = value;
	}
```