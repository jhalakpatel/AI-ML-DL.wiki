## Convolution Neural Networks Intutions:

Insights:
1. [Using a combination of Weight Matrix and Activation (Non-Linear) function we can learn any arbitrary function](http://neuralnetworksanddeeplearning.com/chap4.html)
2. Convolution is a subset of Weight Matrix Multiplication operation with the input layer - thus it can also learn any arbitrary function. Also convolutions are great with Image Feature learning. Thus can learn any arbitrary image features. Great!!!
3. Convolution are position invariant - but at the same time they care of the relative position or lacation
4. While doing MaxPooling, we are reducing number of information (generally half) - thus number of filter increases after Maxpooling layer.
5. [Weight Initialization in CNN](http://andyljones.tumblr.com/post/110998971763/an-explanation-of-xavier-initialization)
6. Softmax Intuition: we want to learn one hot encoded output, thus softmax will push the output probs to very high values and very low values (they may or not may be closer to 1), thus making learning faster. Also log loss layer (cross entropy loss) function is log based function, having exponential function in the softmax max (exp(i) / exp(all is)) makes sense due as they are inverse of each other
7. No Filter in CNN can be identical, as it is not optimal to learn the same filter. SGD wont allow it.
8. Dealing with Large Images - foveation can be used (inspired from human eye) to do divide the image into low resolution and high resolution regions. Also we can build something like attention model (using RNN?? active research) - to refocus the attention of the network to do infer or train or learn weights.
9. Retraining: Depending upon how the new features we want to learn differ from the current model - we need to retrain. for simple catsdogs model from imagenet - we can simply retrain the last dense layer. for statefarm - we can retrain all the dense layer. convolution layer retraining is not required as convolution layer basically learns spatial location - so no retraining is required. While retraining, we do not start with random weights - we start with imagenet optimal weights.




## Visualizing == Deeper and Better Understanding
1. [Convolution Operation on a Image](http://setosa.io/ev/image-kernels/)
2. [Visualizing CNN Paper](https://arxiv.org/pdf/1311.2901v3.pdf)
3. [DeepViz](https://github.com/bruckner/deepViz)