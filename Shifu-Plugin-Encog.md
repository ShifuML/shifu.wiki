### 1. Encog EG file format

#### 1.1 [EG file](http://www.heatonresearch.com/wiki/EG_File) 
           
           encog,BasicNetwork,java,3.1.0,1,1328887171549
           [BASIC]
           [BASIC:PARAMS]
           [BASIC:NETWORK]
           beginTraining=0
           endTraining=3
           hasContext=f
           inputCount=30
           layerCounts=1,46,31
           layerFeedCounts=1,45,30
           layerIndex=0,1,47
           output=0,0,0,0,0,0,0, ...
           outputCount=1
           weightIndex=0,46,1441
           weights=##0
           ##double#3511
           -0.661653975,-0.1598418241,-0.1579810695,0.184999618, ...
           -0.2078151175,-0.851479728,-0.3689467346,-0.4818813258, ...
           ...
           ##end
           biasActivation=0,1,1,1
           [BASIC:ACTIVATION]
           "ActivationSigmoid"
           "ActivationSigmoid"
           "ActivationSigmoid"
           "ActivationLinear"

  By default, Encog models are stored in the format of EG file. **Depending on different Encog neural network structure, some  changes are needed** to load the EG file using ```PersistBasicNetwork```:

           PersistBasicNetwork networkReader = new PersistBasicNetwork();
		try {
			mlModel = (BasicNetwork) networkReader.read(new FileInputStream(modelPath));
		} catch (FileNotFoundException e) {
			e.printStackTrace();
		}


  * Remove the first line: e.g.,   ```encog,BasicNetwork,java,3.1.0,1,1328887171549```
  * If the length of the weight list is less than 2048, Encog will write it to multiple lines, we should append multiple lines of weights into one line and remove some fields: e.g. ```weights=##0    ##double#3511  ..##end``` should be changed to ```weights=   -0.7086695506,....``` 

#### 1.2 [BasicNetwork EG file](http://www.heatonresearch.com/wiki/BasicNetwork_EG_File) and [Feedforward Structure](http://www.heatonresearch.com/wiki/Weight#Feedforward_Structure)

![Feedforward Structure](http://www.heatonresearch.com/w/images/0/05/Method-ff-2.png)

 * The neural layers in Encog   ```NeuralNetwork```   class are listed in a reversed order. 


### 3. Encog NeuralNetwork conversion
#### 3.1  Convert from Encog NeuralNetwork model to PMML
           public class PMMLEncogNeuralNetworkModel  implements ModelToPMMLBuilder<org.dmg.pmml.NeuralNetwork, org.encog.neural.networks.BasicNetwork> {
           	private FlatNetwork network;
           	public org.dmg.pmml.NeuralNetwork adaptMLModelToPMML(org.encog.neural.networks.BasicNetwork bNetwork, org.dmg.pmml.NeuralNetwork pmmlModel) {
           		pmmlModel = new NeuralNetworkModelIntegrator().adaptPMMLStatsModel(pmmlModel);
           		double[] weights = network.getWeights();
           		for (int i = 0; i < numLayers - 1; i++) {
           			NeuralLayer layer = new NeuralLayer();
           			int layerID = numLayers - i - 1;
           			for (int j = 0; j < layerFeedCount[i]; j++) {
           				Neuron neuron = new Neuron(String.valueOf(layerID + "," + j));
           				neuron.setBias(0.0);// bias of each neuron, set to 0
           				for (int k = 0; k < layerFeedCount[i + 1]; k++) {
           					neuron.withConnections(new Connection(String.valueOf(layerID - 1 + "," + k),weights[weightID++]));
           				}// weights
           				neuron.withConnections(new Connection(biasValue,weights[weightID++]));
           			}// bias neuron for each layer
           			layer.withNeurons(neuron);
           			}// finish build Neuron
           			layerList.add(layer);
           		}// finish build layer
           		// reserve the layer list to fit fot PMML format
           		Collections.reverse(layerList);
           		pmmlModel.withNeuralLayers(layerList);
           		// set neural output based on target id
           		pmmlModel.withNeuralOutputs(PMMLAdapterCommonUtil.getOutputFields(pmmlModel.getMiningSchema(), numLayers - 1));
           		return pmmlModel;
           	}



#### 3.2 Convert from PMML to Encog NeuralNetwork model
         
           public class EncogNeuralNetworkBuilder implements
           		PMMLToModelBuilder<BasicNetwork, NeuralNetwork> {
           	BasicNetwork mlModel = new BasicNetwork();
           	private NeuralNetwork pmmlModel;
           	private List<HashMap<String, Integer>> neuronMap = new ArrayList<HashMap<String, Integer>>();
           	@Override
           	public BasicNetwork createMLModelFromPMML(NeuralNetwork pmmlModel) {
           		this.pmmlModel = pmmlModel;
           		readNeuronInputLayer();
           		initNNLayer();
           		setWeight();
           		return mlModel;
           	}
      
           	private void initNNLayer() {
           		List<NeuralLayer> layerList = pmmlModel.getNeuralLayers();
           		for (NeuralLayer layer : layerList) {
           			mlModel.addLayer(new BasicLayer(transformActivationFunction(layer.getActivationFunction()), true, layer.getNeurons().size()));
           		}
           		mlModel.getStructure().finalizeStructure();
           	}
           
           	private void setWeight() {
           		List<NeuralLayer> layerList = pmmlModel.getNeuralLayers();
           		HashMap<String, Integer> prevNameLocMap;
           		int lenLayer = layerList.size();
           		// get each layer
           		for (int layerID = 0; layerID < lenLayer; layerID++) {
           			NeuralLayer layer = layerList.get(layerID);
           			prevNameLocMap = neuronMap.get(layerID);
           			// create new nameLocMap
           			HashMap<String, Integer> nameLocMap = new HashMap<String, Integer>();
           			int neuronNum = layer.getNeurons().size();
           			for (int nID = 0; nID < neuronNum; nID++) {
           				Neuron neuron = layer.getNeurons().get(nID);
           				// add to nameLocMap
           				nameLocMap.put(neuron.getId(), nID);
           				for (Connection con : neuron.getConnections()) {
           					if (!prevNameLocMap.containsKey(con.getFrom()))
           						System.out.println(con.getFrom());
           					mlModel.setWeight(layerID,
           							prevNameLocMap.get(con.getFrom()), nID,
           							con.getWeight());
           				}
           			}// end of each neuron
           			nameLocMap.put("bias", neuronNum);
           			neuronMap.add(nameLocMap);
           		}// end of a neural layer
           	}
           }
  