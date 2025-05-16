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
Reproducibility increase trust because it proves that we can control our model production process to the finest level of detail. 
The keys to ensuring reproducibility are:
- code versioning
- data versioning 
- Record this into the model metadata 
- monitoring: constantly checking if the model is behaving as expected. An important part in creating these expectations is called data profiling. 
![Screenshot 2025-05-16 at 15 58 26](https://github.com/user-attachments/assets/308de12a-4dc8-44f9-a53b-04f69347f987)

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
...

## Feature Stores 
Its a type of database, which stores data prepared specifically for ML models. 
Advanced feature stores are implemented as dual-databases, one for grabbing the training data and the other for making predictions. 
They help us to improve efficiency and consistency by allowing us to build a feature once, then reuse for different models. 


## Model build Pipelines 

A model pipeline is a term we use for a machine learning model which executes a sequence of data processing steps, like cleaning and feature extraction. 

The model BUILD pipeline is an automated workflow that, at the very least, loads a model or a model pipeline and the training dataset then trains the model and saves it for further use.

So, we can easily set up SOME model build pipeline, but to create one deserving of an **MLOps seal of approval**, it also needs to enable and facilitate deployment, reproducibility, monitoring, and CI/CD integration.

![Screenshot 2025-05-16 at 15 49 28](https://github.com/user-attachments/assets/cc27e130-ae85-4f88-96e0-fcaa53cafe84)

> The model build pipeline should not produce only the model but a complete model package, containing a variety of MLOps-critical artifacts.

