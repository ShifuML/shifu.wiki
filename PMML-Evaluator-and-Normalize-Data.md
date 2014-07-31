### PMML Evaluator
Table of Content

[The name of Mining Fields and Local Transformation Derived Fields](the-name-of-mining-fields-and-local-transformation-derived-fields)

[Normalize data](normalize-data)

[Discussion of the functionName attribute for PMML model](#discussion-of-the-functionname-attribute-for-pmml-model)



#### The name of Mining Fields and Local Transformation Derived Fields
1. PMML Evaluator will first check whether the field is an input field, if the field is an input, it will return the value directly. 
2. If the field is not an input field, it will check the local derived fields in local transformation and returns the value after the transforamtion, that is, the normalized data.

```
class ExpressionUtil {
	static	public FieldValue evaluate(FieldName name, EvaluationContext context){
		Map.Entry<FieldName, FieldValue> entry = context.getFieldEntry(name); //input fields
		if(entry == null){
			DerivedField derivedField = context.resolveDerivedField(name); //get local derived fields
			if(derivedField == null){
				return null;
			}
			FieldValue value = evaluate(derivedField, context);
			// Make the calculated value available for re-use
			context.declare(name, value);
			return value;
		}
		return entry.getValue();
	}
}
```
#### Normalize data
* Example of normalizing data in SparkLogisticRegressionToPMMLTest
  Sample code in SparkLogisticRegressionToPMMLTest
```
	private void evaluateInputs(SparkTestDataGenerator evalInput) {
		for (Map<FieldName, String> map : evalInput.getEvaluatorInput()) {
			ModelEvaluationContext context = new ModelEvaluationContext(null, evaluator);
			context.declareAll(map);
			Vector vector = new DenseVector(evalInput.normalizeData(context));
			Assert.assertEquals(getPMMLEvaluatorResult(map),mlModel.predict(vector), DELTA);
		}
	}
```

Sample code in SparkTestDataGenerator

```
   	public double[] normalizeData(ModelEvaluationContext context) {
		Model model = pmml.getModels().get(0);
		List<DerivedField> derivedFields = model.getLocalTransformations().getDerivedFields();
		List<Double> transformed = new ArrayList<Double>();
		for (DerivedField df : derivedFields) {
			if (df.getExpression() instanceof NormContinuous) {
				NormContinuous norm = (NormContinuous) df.getExpression();
				transformed.add(Double.parseDouble(NormalizationUtil.normalize(norm, context.getField(norm.getField())).getValue().toString()));
			}
                   ...
		}
		int len = transformed.size();
		double[] result = new double[len];
		for (int i = 0; i < len; i++)
			result[i] = transformed.get(i);
		return result;
	}
```

#### Discussion of the functionName attribute for PMML model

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
