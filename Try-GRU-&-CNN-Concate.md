network structure：

### l2 mfcc 1 -> GRU -> Dense(1024)->BN/relu-> | 
###                                            | ->Concate->|
### l2 mfcc 1 -> CNN ->CNN -> Dense->BN/relu-> |            |
###                                                         |--->ABS Concat->Dense(1024, relu)->Dense(1, sigmoid)
### l2 mfcc 2 -> GRU -> Dense(1024)->BN/relu-> |            |
###                                            | ->Concate->|
### l2 mfcc 1 -> CNN ->CNN -> Dense->BN/relu-> |




Waiting ...