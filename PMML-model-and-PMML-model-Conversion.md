Table of Content

[1. PMML Neural Network Model](#1-pmml-neural-network-model)

[2. PMML Logistic Regression Model](#2-pmml-logistic-regression-model)

    [Discussion of PMML model function Name](#pmml-model-function-name)
 
    [PMML-plugin Presentation](#pmml-plugin-presentation)

### 1. [PMML Neural Network Model](http://www.dmg.org/v4-2-1/NeuralNetwork.html#xsdElement_NeuralNetwork) 
                            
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
                           <MapValues outputColumn="transformed">
                                <FieldColumnPair field="diagnosis" column="origin"/>
                                <InlineTable>
                                    <row>
                                        <origin xmlns:ns2="http://www.dmg.org/PMML-4_2" xmlns="">M</origin>
                                        <transformed xmlns:ns2="http://www.dmg.org/PMML-4_2" xmlns="">1</transformed>
                                   </row>
                                   <row>
                                        <origin xmlns:ns2="http://www.dmg.org/PMML-4_2" xmlns="">B</origin>
                                        <transformed xmlns:ns2="http://www.dmg.org/PMML-4_2" xmlns="">0</transformed>
                                   </row>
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

### 2. PMML Logistic Regression Model

              <PMML xmlns="http://www.dmg.org/PMML-4_2" version="4.2">
                 <DataDictionary>...</DataDictionary>
                 <RegressionModel functionName="regression" targetFieldName="diagnosis" normalizationMethod="logit">
                    <MiningSchema>...</MiningSchema>
                    <ModelStats></ModelStats>
                    <Targets>...</Targets>
                    <LocalTransformatins>...</LocalTransformatins>
                    <RegressionTable intercept="0.0">
                       <NumericPredictor name="mean_radius_transformed" coefficient="0.42003812725775186"/>...
                       <NumericPredictor name=“bias” coefficient="0.42003812725775186"/>
                    </RegressionTable>
                 </RegressionModel>
              </PMML>
           

#### PMML model function Name 

The difference of setting it to ```classification``` and ```regression```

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

           public void testEvaluator() throws Exception {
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
               }


### PMML-plugin Presentation
[Shifu-plugin Presentation Slides](http://www.slideshare.net/LisaHua/shifu-plugintrainer-andpmmladapter)

It describes how the logistic regression model and neural network model is trained in Shifu-plugin-*, and how they are converted to PMML, and vice versa.