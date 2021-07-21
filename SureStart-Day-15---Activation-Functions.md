Today, we learned about the different activation functions used for hidden layers and the output layer of the function. The rectified linear unit (ReLU) function has a lot of advantages over the Sigmoid and Tanh functions, as it 

- requires less computational power
- can output a true zero value (this helps to accelerate the learning and simplifies the model)
- makes the neural network easier to optimize (it's easier when the behaviour is linear)
- successfully trains deep multi-layer neural networks during backpropagation using a nonlinear activation function.


A use of the ReLU activation function is for overcoming the vanishing gradient problem. This is wanted, as models will learn faster and have a better performance. 

Source: https://machinelearningmastery.com/rectified-linear-activation-function-for-deep-learning-neural-networks/ 