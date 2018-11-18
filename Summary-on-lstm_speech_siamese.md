the lstm siamese actually is not lstm, it is based on GRU. 

The network struct
*     normalized mfcc 1 -> GRU -> Dense(1024)->BN/Sigmoid----|
*                                                            |--->ABS Concat->Dense(1024, relu)->Dense(1, sigmoid)
*     normalized mfcc 2 -> GRU -> Dense(1024)->BN/Sigmoid----|  

we did two tests. 
* 1. * 1, keep the training data "the same words pair" and "the different words pair" the same size. 
* 1. *    in siamese_test_on_group, the sigmoid output is more like bigger than .5. 

* 1. * 2, training data  "the same words pair" size is way smaller than "the different words pair". 
* 1. *    in siamese_test_on_group, the sigmoid output is more like closer to 0. 

with these two tests, we can say the model cannot really take enough features to differential "the same words
 pair" and "the different words pair". when there is more "same", the sigmoid output is more like bigger than .5. when there is more "different", the sigmoid output is closer to 0. 
  
in siamese test, because it is binary classification, the test accuracy for test 1 is most likely close to .75
1, even it is random totally, the accuracy will be .5. while it more like takes all different and same to be bigger than .5. that means the whole accuracy will more likely close to .75. 
2, in the test, it will take all same and different to different, the final accuracy is still more likely bigger than .75

while in the siamese_test_on_group, because we try to find out the exactly word, the accuracy drops dramatically. 

the conclusion
* 1, the model fail this task. we will close this model. 
* 2, we have to find more expressive model. or if we can build a model which can accept different number of input, we may still try one shot on speech command. 


