### PMML Evaluator

#### Example of PMMLEncogNNAdapter

1. PMMLEncogNNAdapterTest

              private void evaluateInputs(EncogTestDataGenerator evalInput) {
		log.info(" evaluate Encog LR adapter with " + evalInput.getEvaluatorInput().size()
				+ " inputs");
		 for (Map<FieldName, String> map : evalInput.getEvaluatorInput()) {
				 ModelEvaluationContext context = new ModelEvaluationContext(null,
				 evaluator);
				 context.declareAll(map);
				 MLData data = evalInput.normalizeData(context);
               
			Assert.assertEquals(
					getPMMLEvaluatorResult(map),
					mlModel.compute(data).getData(0), DELTA);
		         }
	       }
 
	
	       private double getPMMLEvaluatorResult(Map<FieldName, String> inputData) {
		@SuppressWarnings("unchecked")
		Map<FieldName, Double> evalMap = (Map<FieldName, Double>) evaluator
				.evaluate(inputData);
		for (Map.Entry<FieldName, Double> entry : evalMap.entrySet()) {
			return entry.getValue();
		}
		return 0;
	       }

2. Normalize data via EncogTestDataGenerator

          
	        public MLData normalizeData(ModelEvaluationContext context) {
		Model model = pmml.getModels().get(0);
		List<DerivedField> derivedFields = model.getLocalTransformations()
				.getDerivedFields();

		List<Double> transformed = new ArrayList<Double>();
		for (DerivedField df : derivedFields) {
			if (df.getExpression() instanceof NormContinuous) {
				NormContinuous norm = (NormContinuous) df.getExpression();
				transformed.add(Double.parseDouble(NormalizationUtil
						.normalize(norm, context.getField(norm.getField()))
						.getValue().toString()));
			}
		}
		return getEncogMLDataSet(transformed);
	   }

#### How to retrieve field value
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

class ModelEvaluationContext {
	// how to retrieve local derived fields
	public DerivedField resolveDerivedField(FieldName name){
		ModelEvaluator<?> modelEvaluator = getModelEvaluator();
		DerivedField derivedField = modelEvaluator.getLocalDerivedField(name);
		if(derivedField == null){
			ModelEvaluationContext parent = getParent();
			if(parent != null){
				return parent.resolveDerivedField(name);
			}
			return modelEvaluator.getDerivedField(name);
		}
		return derivedField;
	}
}

```
### How to normalize data

```
    private double transform(DerivedField derivedField, Object origin) {
        Expression expression = derivedField.getExpression();
        // TODO: finish the list
        if (expression instanceof NormContinuous) {
            return NormalizationUtil.normalize((NormContinuous) expression,
                    Double.parseDouble(origin.toString()));
        } else if (expression instanceof Discretize) {
            return Double.parseDouble(DiscretizationUtil.discretize(
                    (Discretize) expression,
                    Double.parseDouble(origin.toString())));
        } else {
            throw new RuntimeException("Invalid Expression(Field: "
                    + derivedField.getName().getValue() + ")");
        }
    }
    //example, use the normalized data and construct the input for the Encog Framework
    public MLData normalizeData(ModelEvaluationContext context) {
        Model model = pmml.getModels().get(0);
        List<String> selectedFields = PMMLAdapterCommonUtil
                .getSchemaSelectedFields(model.getMiningSchema());
        List<DerivedField> derivedFields = model.getLocalTransformations()
                .getDerivedFields();
        List<Double> transformed = new ArrayList<Double>();
        for (DerivedField df : derivedFields) {
            if (selectedFields.contains(df.getName().getValue())) {
                transformed.add(transform(df,
                        context.getFields().get(df.getName()).getValue()));
            }
        }
        return getEncogMLDataSet(transformed);
    }
```
