The input 
    50000 pairs of data, [mfcc1, mfcc2, pairs]. mfcc1 and mfcc2 ware two mfcc data calculated by librosa and then do normalization. Pairs here is 0 for different words, 1 for the same words.     

The network struct
*     normalized mfcc 1 -> GRU -> Dense(1024)->BN/Sigmoid----|
*                                                            |--->ABS Concat->Dense(1024, relu)->Dense(1, sigmoid)
*     normalized mfcc 2 -> GRU -> Dense(1024)->BN/Sigmoid----|  

The result
    L2 normalize
* Train loss: 0.4473 - acc: 0.7818
* Eval        0.6685        0.63
* Test        0.6215        0.67
* Train loss: 0.1992 - acc: 0.9129
* Eval        0.5007        0.75
* Test        0.7183        0.77
* Train loss: 0.1567 - acc: 0.9331
* Eval        0.3887        0.85
* Test        0.7133        0.75
* Train loss: 0.6891 - acc: 0.5309
* Eval        0.6967        0.54
* Test        0.6617        0.63
* Train loss: 0.1681 - acc: 0.9282
* Eval        0.5043        0.84
* Test        0.6614        0.76

Z-score 
* Train loss: 0.6746 - acc: 0.5792
* Eval        0.6448        0.68
* Test        0.6621        0.59
* Train loss: 0.6636 - acc: 0.5654
* Eval        0.6839        0.54
* Test        0.6970        0.55
* Train loss: 0.5204 - acc: 0.7075
* Eval        0.8016        0.59
* Test        0.7346        0.56

the data set is not the same. it is hard to say the result meaningful.

Conclusion 
   According to the result, L2 is doing better than Z-score. 

Next Step 
   1, choose L2 as the default norm. 
   2, try new network
    