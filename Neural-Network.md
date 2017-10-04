## Neural Network Basics:

1. Back Propagation: Reverse differentiation. Useful for calculating the gradient descent i.e. rate of change of output i.e. Loss function w.r.t. to inputs parameters e.g. weights. Makes neural network training very fast.
From Wikipedia, Backpropagation, an abbreviation for “backward propagation of errors”, is a common method of training artificial neural networks used in conjunction with an optimization method such as gradient descent. The method calculates the gradient of a loss function with respect to all the weights in the network (using chain rule, which make backprop powerful than forwardprop). The gradient is fed to the optimization method which in turn uses it to update the weights, in an attempt to minimize the loss function.

   1. [BackPropogation - Karpathy](http://cs231n.github.io/optimization-2/)
   2. [Why we need to learn BackPropagation](https://medium.com/@karpathy/yes-you-should-understand-backprop-e2f06eab496b)
   2. [BackProp - DeepLearningAndNeuralNetwork Blog](http://neuralnetworksanddeeplearning.com/chap2.html)
   3. [BackProp - Colah's Blog](http://colah.github.io/posts/2015-08-Backprop/)
   4. [BackProp - Quora](https://www.quora.com/How-do-I-understand-the-beauty-of-the-backpropagation-algorithm)

[[images/BackProp_Intuition.png]]

2. Gradient Descent:

3. Loss Function:

4. Batch Normalization:
   1. [Batch Norm with BackPropagation](https://kratzert.github.io/2016/02/12/understanding-the-gradient-flow-through-the-batch-normalization-layer.html)
   2. 

5. [Data Leakage](https://machinelearningmastery.com/data-leakage-machine-learning/) : When information outside the dataset is used to create the model. When data we are using to train has information about what we are trying to predict.