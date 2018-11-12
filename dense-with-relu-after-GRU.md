the network structure is almost the same as origin. 
*     l2 mfcc 1 -> GRU -> Dense(1024)->BN/relu----|
*                                                    |--->ABS Concat->Dense(1024, relu)->Dense(1, sigmoid)
*     l2 mfcc 2 -> GRU -> Dense(1024)->BN/relu----|  

the result is:
* Train loss: 0.6688 - acc: 0.5838
* Eval        0.8662        0.54
* Test        0.7496        0.63
* Train loss: 0.6945 - acc: 0.5175
* Eval        0.6921        0.59
* Test        0.7051        0.49
* Train loss: 0.2400 - acc: 0.9078
* Eval        1.3026        0.69
* Test        0.9893        0.72
* Train loss: 0.6946 - acc: 0.5187
* Eval        0.6876        0.55
* Test        0.6809        0.63
* Train loss: 0.6221 - acc: 0.6460
*             0.7825        0.51
*             0.8636        0.38
* Train loss: 0.6668 - acc: 0.5883
*             0.6991        0.45
*             0.7039        0.47
* Train loss: 0.4135 - acc: 0.8277
*             0.9597        0.48
*             0.898889      0.54
* Train loss: 0.3615 - acc: 0.8390
*             0.7626        0.68
*             0.7226        0.69
* Train loss: 0.6425 - acc: 0.6100
*             0.7828        0.54
*             0.7249        0.55
* Train loss: 0.1297 - acc: 0.9466
*             0.4927        0.84
*             0.7813        0.7
We can see that in most cases, the network is not convergent. According to Echo, it could be poor weight/parameter initialized. 
