Welcome to the OneShot_SpeechCommand wiki!

# clarification of the problem
the problem is 
* 1, compare one wav input (word) to the stored several wav (command words), to judge which one is the best match one. 
* 2, train set can be not the same as inference set, say, the inference word and the stored words are not in the train set. the train set has to be big enough for the model to learn what features to make different of the words. 


the input is one wav input and stored several wav, the output is one hot vector with the length of stored words. 
the trick is that the length of input and output are not fixed. 

we can fix the length of output one hot vector with the limitation of max stored command words. let's say, no more than 100. the output one hot vector will be 100d. 

rnn can accept different length of input. may rnn be the first layer and following couples of cnn layers. 




# the original definition 
One shot speech command measure criteria

1, the test set is not part of the train set. 
   data set is from google speech command. pick out test words from all words list. the others words are for training. 

2, the test accuracy is above 85%. 
