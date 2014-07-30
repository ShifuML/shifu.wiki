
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
                                               
### 2. PMML Neural Network Model
#### 2.1 [PMML Neural Network](http://www.dmg.org/v4-2-1/NeuralNetwork.html#xsdElement_NeuralNetwork)
    *  Skeleton
                            
           <PMML xmlns="http://www.dmg.org/PMML-4_2" version="4.2">
               <DataDictionary numberOfFields="32">
                   <DataField name="id" optype="ordinal" dataType="string"/>
                   <DataField name="diagnosis" optype="categorical" dataType="string"/>
                   <DataField name="mean_radius" optype="continuous" dataType="double"/>
           	… 
              </DataDictionary>
               <NeuralNetwork modelName="demoModel" functionName="regression">
                   <MiningSchema>
                       <MiningField name="id" usageType="supplementary" optype="ordinal"/>
                       <MiningField name="diagnosis" usageType="target" optype="categorical"/>
                       <MiningField name="mean_radius" usageType="active" optype="continuous"/>
           		…	
                   </MiningSchema>
                   <ModelStats>… </ModelStats>
                   <Targets>
                       <Target field="diagnosis" optype="categorical">
                           <TargetValue value="M" displayValue="Malignant"/>
                           <TargetValue value="B" displayValue="Benign"/>
                       </Target>
                   </Targets>
                   <LocalTransformations>
                       <DerivedField name="diagnosis_transformed" optype="categorical" dataType="string">
                           <MapValues outputColumn="1">
                               <FieldColumnPair field="diagnosis" column="0"/>
                               <InlineTable>
                                   <row>M 1</row>
                                   <row>B 0</row>
                               </InlineTable>
                           </MapValues>
                       </DerivedField>
                       <DerivedField name="mean_radius_transformed" optype="continuous" dataType="double">
                           <NormContinuous field="mean_radius">
                               <LinearNorm orig="0.0" norm="-4.00761373022065"/>
                               <LinearNorm orig="14.12049119718311" norm="0.0"/>
                           </NormContinuous>
                       </DerivedField>
                       … 
                       <DerivedField name="bias" optype="continuous" dataType="double">
                           <Constant>1</Constant>
                       </DerivedField>
                   </LocalTransformations>
                   <NeuralInputs>
                       <NeuralInput id="0,0">
                           <DerivedField name="mean_radius_transformed" optype="continuous" dataType="double">
                               <FieldRef field="mean_radius_transformed"/>
                           </DerivedField>
                       </NeuralInput>
                       … 
                       <NeuralInput id="bias">
                           <DerivedField name="bias" optype="continuous" dataType="double">
                               <FieldRef field="bias"/>
                           </DerivedField>
                       </NeuralInput>
                   </NeuralInputs>
                   <NeuralLayer numberOfNeurons="45" activationFunction="logistic">
                       <Neuron id="1,0" bias="0.0">
                           <Con from="0,0" weight="0.3037207148"/>
           		… 
                           <Con from="bias" weight="0.9403597911"/>
                       </Neuron>
           		… 
                   </NeuralLayer>
                   <NeuralOutputs numberOfOutputs="1">
                       <NeuralOutput outputNeuron="3,0">
                           <DerivedField optype="continuous" dataType="double">
                               <FieldRef field="diagnosis"/>
                           </DerivedField>
                       </NeuralOutput>
                   </NeuralOutputs>
               </NeuralNetwork>
           </PMML>

### 3. Encog NeuralNetwork conversion
#### 3.1  Convert from Encog NeuralNetwork model to PMML
           public class PMMLEncogNeuralNetworkModel  implements PMMLModelBuilder<org.dmg.pmml.NeuralNetwork, org.encog.neural.networks.BasicNetwork> {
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

##### Neural Network Function Name: The difference of setting it to ```classification``` and ```regression```

||regression|classificaton|notes|
|-----|------|--------|------|
|Specify function name|```<NeuralNetwork modelName="demoModel" functionName="regression">```|```<NeuralNetwork modelName="demoModel" functionName="classification">```|
|Output expression|```<FieldRef field="diagnosis_transformed"/>```|```  <NormDiscrete field="diagnosis_transformed" value="M"/><NormDiscrete field="diagnosis_transformed" value="B"/>```|The set of NormDiscrete instances refers to a certain input field that defines a function which maps a single input field to a set of normalized fields.|
|PMML evaluator|``` Map<FieldName, Double> regressionTerm = (Map<FieldName, Double>) evaluator.evaluate(maps);```|```  Map<FieldName, ClassificationMap<String>> classificationTerm = (Map<FieldName, ClassificationMap<String>>) evaluator.evaluate(maps);```|
                

 * Example: regression  ``` <NeuralNetwork modelName="demoModel" functionName="regression">```

                   <NeuralOutputs numberOfOutputs="1">
                       <NeuralOutput outputNeuron="2,0">
                           <DerivedField optype="continuous" dataType="double">
                               <FieldRef field="diagnosis"/>
                           </DerivedField>
                       </NeuralOutput>
                   </NeuralOutputs>
    
 * Example: classification ``` <NeuralNetwork modelName="demoModel" functionName="classification">```

           <NeuralOutputs numberOfOutputs="2">
            <NeuralOutput outputNeuron="2,0">
                <DerivedField optype="continuous" dataType="double">
                    <NormDiscrete field="diagnosis_transformed" value="M"/>
                </DerivedField>
            </NeuralOutput>
            <NeuralOutput outputNeuron="2,1">
                <DerivedField optype="continuous" dataType="double">
                    <NormDiscrete field="diagnosis_transformed" value="B"/>
                </DerivedField>
            </NeuralOutput>
           </NeuralOutputs>

Notes: 
* The computed activation of the output neurons is compared with the normalized values of the corresponding target fields;The difference between the neuron's activation and the normalized target field determines the prediction error. 
* For scoring the normalization for the target field is used to denormalize the predicted value in the output neuron. Therefore, each instance of Neuron which represent an output neuron, is additionally connected to a normalized field. 

Here is an example for using NeuralNetwork Evaluator

           public NeuralNetworkEvaluator createEvaluator() throws Exception {
                   PMML pmml = loadPMML(getClass());
                   NeuralNetworkEvaluator evaluator = new NeuralNetworkEvaluator(pmml);
                   InputStream is = getClass().getResourceAsStream("/pmml/wdbc.train");
                   List<Map<FieldName, String>> input = CsvUtil.load(is);
                   int index = 0;
                   for (Map<FieldName, String> maps : input) {
                       switch (evaluator.getModel().getFunctionName()) {
                           case REGRESSION:
                               Map<FieldName, Double> regressionTerm = (Map<FieldName, Double>) evaluator.evaluate(maps);
                               for (Double value : regressionTerm.values())
                                   System.out.println(index++ + "," + value * 1000);
                               break;
                           case CLASSIFICATION:
                               Map<FieldName, ClassificationMap<String>> classificationTerm = (Map<FieldName, ClassificationMap<String>>) evaluator.evaluate(maps);
                               for (ClassificationMap<String> cMap : classificationTerm.values())
                                   for (Map.Entry<String, Double> entry : cMap.entrySet())
                                       System.out.println(index++ + "," + entry.getValue() * 1000);
                       }
                   }
                   return evaluator;
               }



##### Convert from PMML to Encog NeuralNetwork model
           /**
            * EncogNeuralNetworkBuilder creates an Encog Neural Network model based on the
            * PMML Neural Network model
            */
           public class EncogNeuralNetworkBuilder implements
           		GenericMLModelBuilder<BasicNetwork, NeuralNetwork> {
           	BasicNetwork mlModel = new BasicNetwork();
           	private NeuralNetwork pmmlModel;
           	private List<HashMap<String, Integer>> neuronMap = new ArrayList<HashMap<String, Integer>>();
           	private HashMap<ActivationFunctionType, ActivationFunction> functionMap = new HashMap<ActivationFunctionType, ActivationFunction>() {
           		{
           			put(ActivationFunctionType.LOGISTIC, new ActivationSigmoid());
           			put(ActivationFunctionType.IDENTITY, new ActivationLinear());
           			put(ActivationFunctionType.TANH, new ActivationTANH());
           		}
           	};
           
           	@Override
           	public BasicNetwork createMLModelFromPMML(NeuralNetwork pmmlModel) {
           		this.pmmlModel = pmmlModel;
           		readNeuronInputLayer();
           		initNNLayer();
           		setWeight();
           		return mlModel;
           	}
           
           	private ActivationFunction transformActivationFunction(
           			ActivationFunctionType pmmlActivationFuncType) {
           		return functionMap.get(pmmlActivationFuncType);
           	}
           
           	private void initNNLayer() {
           		List<NeuralLayer> layerList = pmmlModel.getNeuralLayers();
           		for (NeuralLayer layer : layerList) {
           			mlModel.addLayer(new BasicLayer(transformActivationFunction(layer
           					.getActivationFunction()), true, layer.getNeurons().size()));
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
           
           	private void readNeuronInputLayer() {
           		// get input
           		HashMap<String, Integer> nameLocMap = new HashMap<String, Integer>();
           		List<NeuralInput> inputs = pmmlModel.getNeuralInputs()
           				.getNeuralInputs();
           		for (int i = 0; i < inputs.size(); i++) {
           			nameLocMap.put(inputs.get(i).getId(), i);
           		}
           		mlModel.addLayer(new BasicLayer(new ActivationLinear(), true, inputs
           				.size()));
           		neuronMap.add(nameLocMap);
           	}
           }
  