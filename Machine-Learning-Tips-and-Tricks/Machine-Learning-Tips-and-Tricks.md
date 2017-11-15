#### Measuring Feature Importance

- Run Random Forest and report the feature importance values 
- Henri proposals
  - Run logistic regression and report the features in order of the absolute values of the weights 

  
#### Measuring Performance

- Accuracy 
- Accuracy per class 
- Recall, Precision 
- F1 score 
- Confusion Matrix 
#### What to Plot for a New Data Set
 
- Run K-means for multiple k and plot k vs final cost 
- Henri proposals 
  - For each feature, plot a scatter plot of that feature vs the target output 
  - Run dimension reduction (ie tSNE, PCA) and plot the points in 2D where each point has its colour defined by its class  
  - Try logistic regression using only that feature as input and report the accuracy 


#### What to Plot for a Set of Hyperparameter Search Results

- 

#### What to Plot for Deep Learning

- Loss function and accuracy over time 
- Run 1 forward pass through the network and for each layer, display a histogram of the outputs from the forward pass 
  - See slide 45: [http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture6.pdf](http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture6.pdf) 

  
#### What to Plot for Reinforcement Learning

- Episode length over time 
- Episode reward over time 
- Entropy: dropping down too fast =&gt; policy becoming deterministic =&gt; no exploration =&gt; no learning 
- KL Divergence? 
  
#### Practical Reinforcement Learning Advice

- Nuts and Bolts of RL Experimentation: [https://www.youtube.com/watch?v=8EcdaCk9KaQ](https://www.youtube.com/watch?v=8EcdaCk9KaQ) 
  - Slides: [https://drive.google.com/file/d/0BxXI_RttTZAhc2ZsblNvUHhGZDA/view](https://drive.google.com/file/d/0BxXI_RttTZAhc2ZsblNvUHhGZDA/view)

#### TensorBoard Tricks

- 

#### Properties of good features

- Henri proposals
  - Decision boundaries between classes are clear (not mixed) 
  - Classification can be learned using a linear classifier of the features 
  - High on a “feature importance” measure 
  - Hard to overfit on the data using those features 
  - Have some intuitive interpretation? 
  - In a “relatively uniform” distribution for defining decision boundaries 
    - For example, if data has values around 1, 2, and 1000 and there is a key distinction between 1 and 2, normalizing by subtracting the mean and dividing by the standard deviation would mean the distance between them is small


#### How to Identify Outliers

- 

#### Properties of  Bad Data Sets

- For classification, having many more training examples for one class vs another 


#### Techniques for Constructing Clean, Diverse Data Sets   

- 

#### Practical Applications of K-means

- 

 