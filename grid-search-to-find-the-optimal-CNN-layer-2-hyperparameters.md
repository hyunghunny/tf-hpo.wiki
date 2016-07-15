Based on the sample CNN example code at [TensorFlow Example](https://github.com/aymericdamien/TensorFlow-Examples), Followings are being proceeded between 15th ~ 17th of July:
  * Under the given conditions:
    * Dataset: MNIST handwritten dataset
    * Architecture: two max polling layers and one fully connected layer
    * Fixed Parameters:
      * learning_rate = 0.001
      * training_iters = 200000
      * batch_size = 128
      * display_step = 10  
      * dropout = 0.75 # Dropout, probability to keep units
      * filter size = 5 * 5  
  * Key Variables: the numbers of neurons in each layers. these number is one of followings: 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024. If all iterations are done, training will be 1000 times.
  * Output Metrics: It will be given by a log file with csv file format under /log folder. 
      * Iteration Count
      * Training Accuracy
      * Minibatch Loss
      * Elapsed time during 1280 iterations
      * Testing Accuracy after finishing 200000 trains  