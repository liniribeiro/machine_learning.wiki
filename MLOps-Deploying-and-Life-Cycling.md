![Screenshot 2025-05-16 at 12 21 40](https://github.com/user-attachments/assets/72b5a093-5f05-4f27-aa9a-55d43f841665)

We need to think about deployment from the earliest stages of development.

Imagine we must deploy and maintain another colleague's machine-learning app and model.
Immediately, a number of concerns should come to our mind: 

### Infrastructure compatibility
  - Can this even run on the targeting infrastructure? 
  - You can build a model using a high memory usage, if you will run this model in a smartphone, for example.

### Transparency
_**Transparency**_ means theres no dilemma how we go from code + raw data to the final model 

  - Who trained this model? 
  - When? 
  - Using which script? 
  - What hyper-parameters? 
  - Versioned datasets + fully transparent pipelines (How to version datasets?)
> Without transparency & reproducibility is a big NO GO. Return it to the sender. 

### Reproducibility
**_Reproducibility_** means recreating the  exact model simple and straightforward 
 > Bonus points: log experiments in metadata store, so the future maintainers don't re-invent the wheel 

### Input Data validation
Data profiles expectations -> validating the user input data
[great_expectations](https://github.com/great-expectations/great_expectations) 

### Monitoring
One Concern is Performance deterioration: minimum requirement are log inputs and outputs of the model 

### Debugging
Lots of logs. There is no debugging without a detailed logging system in place.

### Tests
Do I feel comfortable making changes to this code? 
We should build tests
- unit tests
- integration tests
- load tests
- stress tests 
- deployment tests 


## Ml Pipeline Checklist

[] Is the code versioned
[] Is the data versioned ([DVC](https://dvc.org/) is a popular tool for data version) 
[] Train Model 
[] Save Model 
[] Create Data Profile 
[] Record the exact version of the training data [Data versioning for reproducibility]