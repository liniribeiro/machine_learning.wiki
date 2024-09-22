When your data has several steps of process before getting into the final output.

raw data -> data cleaning -> ml 

POC and production phases

POC:
 - Goal is decide if the application is workable and worth deploying
 - Focus on getting the prototype work
 - Its ok if the data pre-processing is manual, but take extensive notes/comments

Production phase:
 - After project utility is established, use more sophisticated tools to make sure the data pipeline is replicable
 - Ex: tensorflow, transform, apache beam, airflow



Data pipeline example:
![Screenshot 2024-09-22 at 12 38 32](https://github.com/user-attachments/assets/f3bf6bc2-5b6a-4f1d-9927-901c8cc81e73)

We need to keep track of data provenance (where the data came from) and lineage (Sequence of steps to the end of the pipeline)

Having an extense documentations is good to track the provenance and lineage, but to build robust and maintainable systems there are sophisticated tools that help us to keep track of what happen at the pipeline, without to much unnecessary complexity.
Tensorflow transform one example.

TIP:
Make extensive usage of meta-data
Meta-data is data about data
meta-data can be very usefull

Useful for:
 - Error analysis: Spotting unexpected effects
 - Keep track of data provenance 


## Scoping

Define Project
- What project should we work on?
- What are the metrics for success?
- What are the resources needed? (Data, time, people)

## Scoping process
 





