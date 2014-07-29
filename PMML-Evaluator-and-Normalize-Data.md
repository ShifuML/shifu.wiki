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