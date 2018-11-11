Welcome to the OneShot_SpeechCommand wiki!

1, Because speech data is time sequence. it is obvious that sequence network works better than conv network. 

2, concatenate layer before siamese, concatenating two inputs is not better than ABS. don't know why. 
    the test accuracy concat vs abs=>0.47 vs 0.68
3, big batch size will accelerate training. basically it is not helping for test accuracy. 

4, adding one more dense layer after concat is not helpful to test accuracy. 
