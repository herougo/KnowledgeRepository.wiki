#### Measuring Feature Importance

- Run Random Forest and report the feature importance values 
- Run logistic regression and report the features in order of the absolute values of the weights 
- https://blog.datadive.net/selecting-good-features-part-iv-stability-selection-rfe-and-everything-side-by-side/

  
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

#### Kinds of Deep Learning Plots

- loss
  - "bouncy loss" could mean noisy/small data
  - no decrease => not training
  - U-shape of validation loss means overfitting on the right side
  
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

#### Improving GPU Training Speed

- CPU-disk is a bottleneck
  - try loading a group of batches from the disk at once into memory, then use that to feed into the GPU
  - ideally, load from disk in a separate thread
- use float32 instead of float64 (almost 2x speed up)
  - cs 231n recommends float32 b/c of space and time
- if training a particular part of the model, you can just train that then set_weights later

#### Other Ways to Improve Model Training Speed

- smaller model (ie less parameters)
- saving weights less often
- minimize time between batch updates
  - having data loaded to memory on a different thread

#### Improving Model Accuracy

- [37 Reasons why your Neural Network is not working](https://blog.slavv.com/37-reasons-why-your-neural-network-is-not-working-4020854bd607)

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

#### Properties of Bad Data Sets

- For classification, having many more training examples for one class vs another 


#### Techniques for Constructing Clean, Diverse Data Sets   

- 

#### Practical Applications of K-means

- 

#### Practical Applications of k Nearest Neighbour

- 

#### How to train on a million labelled images

- 

#### Labelling Data Quickly

- group labelling
- Henri proposals
  - Whatever Jeremy Howard's algorithm in the TED talk is
  - train a model on the labelled data and for each class, have a human manually mark the incorrect labels

#### Hyperparameter Tuning

- early stopping patience: if it's too high and there's a lot of noise, it can over shoot the bottom the U-shape

#### Dealing with Small/Noisy Data

- Lili suggestion: use Tau score over multiple models with the rankings of the validation scores as well as the test scores

#### How to Interpret/use tSNE plots

- Henri proposal
  - clustering may mean something
- https://distill.pub/2016/misread-tsne/
  - hyperparameters matter
  - cluster sizes mean nothing
  - distances between clusters might not mean anything
  - you can see some shapes, sometimes
  - for topology, you may need more than one plot