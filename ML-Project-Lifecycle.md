![Screenshot 2024-09-19 at 18 07 34](https://github.com/user-attachments/assets/5d7f8f07-be42-4f78-a10b-1fcac37e591f)

# Scoping
1. Define the project, example: Speech recognition for voice search
2. Decide the key metrics: 
   - Accuracy, latency(how long does it take to transcribe the speech), throughput (how many requests we will handle)
3. Estimate resources and timeline:
    - how much time
    - how much compute resources
    - how much budget 
    - how long it will take to complete the project


# Data

1. Define the data: 
   - What data will be used?
   - Is the data labeled consistently?
   - Must do a pre-processing to collect and treat the data?

# Modeling

3 key inputs that goes into training a machine learning models are:
 - Code (algorithm/model)
 - hyperparameters
 - data 

The result of this is a Ml Model


ML Systems  = Code + Data 

The error analysis can tell you how improve your data to have a better model performance. 
We don´t need always have more data to have a better accuracy of the model, but with the error analysis we can see what. data we can change to perform better. 


**Model centric AI development x Data centric AI development**

Make sure that you are feeding your model a quality data
Its not just collect data, but use tools to improve the data in the best efficient way.

#### Key challenges 
AI systems = Code(algorithm/model) + Data

There are many project that the model does well and we must improve the data to have an accurate prediction

#### Model development is an iterative process 
![Screenshot 2024-09-20 at 11 43 44](https://github.com/user-attachments/assets/987bfb49-ba3f-4df4-8d3d-92f7e234fe2c)

Is important to make good choices while interacting in the loop of development, in how modify the data, model or the hyperparameters.

When building a model there are 3 key milestones that most projects should try to accomplish:
1. Doing well on training set (usually measured by average training error)
2. Doing well on dev/tests sets
3. Doing well on business metrics/projects goals

**Just doing well on the test sets isn't enough for many applications**

### Establish baseline of performance

Ways to establish baseline:
- Human Level Performance (HLP)
- Literature search - See what others Systems reports are to have a baseline
- Quick and dirty implementation  - to give you a sense of whats possible
- Performance of older system

Baselines helps to indicate what might be possible. 

### Getting started on modeling 
- Literature search to see what's possible (courses, blogs, open-source projects)
- Find open -source implementation if available
- A reasonable algorithm with good data will often outperform a great algorithm with no so good data.

### Sanity check for code and algorithm
- Try to overfit a small training dataset before training on a large one


## Error analysis and performance auditing

Examine and tag examples -> propose tags
Visual inspection example:
- specific class label (scratch, dent, etc.)
- Image properties (blury, dark, background)
- other meta-data: phone model, factory 

Product recommendations example: 
- user demographics
- product features/category

Useful metrics for tags:
- What fraction of errors has that tag?
- Of all the data with that tag, what fraction is misclassified?
- how fraction of all data has that tag?
- Hoe much room for improvement is there on data with that tag?

**Segment the data into different categories and use questions like the above to try to decide what prioritize to work on.**

##### Prioritizing what to work on

Decide on most important categories to work on based on:
- how much room for improvements there is
- how frequently that category appears
- how easy is to improve accuracy in that category
- how important is to improve in that category

Adding/improving data for specific categories

For categories that you want to prioritize:
- Collect more data
- Use data augmentation to get more data
- Improve label accuracy/data quality


#### Skewed datasets (distorcidos)

Combining precision + recall is one metric used for many applications, calculating F1 to know what model has best performance.

F1 also can help you to identify were to work on.


##### Performance auditing
Performance auditing before push model to production can help to catch problems.

**Auditing framework**

Check for fairness, accuracy and other problems.
1. Brainstorm the ways the system might go wrong
    - Performance on subset of data
    - how common are the errors
    - Performance on rare classes
2. Establish metrics to assess performance against there issues on appropriate slices of data
3. Get business/product owner buy-in. 

ps: tensorflow model analysis 



# Deployment

## Key challenges 
### ML Issues
Concept drift or data drift (Data changes)
    - Gradual change
    - Sudden shock

An example of concept drift is:
x = houses sizes
y = houses prices

Over time the houses get more expensive, and the same house size will have a higher price such as the big house. 

An example of data drift: 
Suddenly people start building larges or smaler houses and the input distribution of the  size x houses  changes over time.

So when deploying a ML System, one of the most important task will be often make sure that you detect and manage any changes both in concept drift (when the concept of x and y changes) or data drift (when the concept of x changes, even that the distribution of y does not change). 


### Software engineering issues 

**Checklist questions to help to manage software engineering issues:**
1. Do you need real time predictions or batch predictions?
2. Does your prediction system runs in the cloud or edge/Browser(cars, mobile, factories)?
3. Compute resources (CPU, GPU, memory)
    - Sometimes the prediction system sometimes must have same resources used for training, or we should compress or reduce the training complexity.
3. Latency, Throughput (QPS - Query per second) 
    - If we have a goal to have 1000 QPS we must make sure that we have the computer resources to do that. 
4. Logging
    - Is good log most data possible for analysis and review or for provide more data for training in the future
5. Security and privacy
  
First deployment of the model is only 50% of the work, the second part of the work is just starting after the deployment theres a lot of work to feed the data back and maybe update the model.


## Deployment Patterns

Common deployment cases: 
- New product/capability 
- Automate, assist with manual task 
- Replace previous ML system

Key ideas: 
- Gradual ramp up with monitoring
- rollback
 

Example: 

**Shadow mode**
ML systems shadows the human and runs in parallel
ML systems output not used for any decision this phase 
Used to check if the algorithm predictions are accurate and use that to decide if we will allow the ML system make predictions.

**Canary deployment**
Roll out to small fraction of traffic initially 
Monitor system ramp up traffic gradually 
Helps you to stop problems very quick

**Blue green deployment**
Old version of your software is called the blue version
And the new version is called green version
Router switch the traffic over for the greeen

Easy to enable rollback 

#### Degrees of automation
- Human only
- Shadow mode
- AI assistance
- Partial automation
- Full automation 


## Monitoring

##### Monitoring dashboard
- Server load
- Fraction of non-null output
- Fraction of missing input values

1. Brainstorm the things that could go wrong
2. Brainstorm a few  metrics that will detect the problem 

**Examples (Speech recognition):**
- Software metrics:
    - Memory, compute, latency, throughput, server load
- Input metrics (x):
    - Avg input length, input volume, num of missing values, avg image brightness,
- Output metrics (y):
    - time return null, times user re-do search, times user switch to typing, CTR

ML modeling and deployment are an iterative work
![Screenshot 2024-09-20 at 08 49 08](https://github.com/user-attachments/assets/6ee194fd-89f5-4f96-8ec9-98706b5cdf9b)

- Set thresholds for alarms 
- Adapt the metrics over time

**Model maintenance **
- Manual retraining
- Automatic retraining
Is only by monitoring the system that we can spot if theres a problem and go back to get more data to update our model to improve our system performance. 


## Pipeline Monitoring

- software metrics
- input and output metrics

