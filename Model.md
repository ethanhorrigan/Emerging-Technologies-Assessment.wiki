# Working examples of the Hand-Drawn images

* The Original Hand-Drawn Image

***

![Original](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/Model/OriginalImage.png)
* The Resized Image

***

![Resized](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/Model/ResizedImage.png)
* Finally, What the model had to predict

***

![Predict](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/Model/image.png)
# The MNIST Dataset

![Dataset](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/resources/Dataset.PNG)

Initially, I was using a downloaded dataset & gzip to open the dataset, but I opted for the keras.datasets instead as this was more efficient
This dataset is made up of images of handwritten digits, 28x28 pixels in size.

# Building the Model

* Pixel vector will serve as the input
* Followed by Two hidden 512 Hidden-Node Layers
* Add another fully-connected layer for the 10 possible output classes.
* For this Network I will use the Keras Sequential Model: https://keras.io/models/sequential/


![Network](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/resources/Network.png)

# Compiling the model
* Optimizers: https://keras.io/optimizers/
* Optimizer options: Adam or Adadelta?
* Adam
An algorithm for first-order gradient-based optimization of stochastic objective functions.
The method is straightforward to implement, is computationally efficient, has little memory requirements, 
Well suited for problems that are large in terms of data and/or parameters.

* Adadelta
Per-dimension learning rate method for gradient descent.
We show promising results compared to other 
methods on the MNIST digit classification task using a single machine and on a large scale voice dataset in a distributed cluster environment.

## Which Optimizer?
I chose Adam after reading this article: https://medium.com/octavian-ai/which-optimizer-and-learning-rate-should-i-use-for-deep-learning-5acb418f9b2
* Adam learns the fastest.
* Adam is more stable than the other optimizers, it doesn’t suffer any major decreases in accuracy.

# Training the Model

* Specify how many times to iterate on the training set (epochs) 
* How many samples to use for one update to the model's weights (batch size). 
* Generally, the bigger the batch, the more stable updates will be
I tried 20 epochs to start but this was overkill so opted for 10 epochs instead

![Train](https://github.com/ethanhorrigan/Emerging-Technologies-Assessment/blob/master/resources/Train.PNG)