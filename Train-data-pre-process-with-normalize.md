thanks to echo for data pre-process

the objective is to get train/eval/test data settled. 
1, run WavMFCCLoader.wavs_to_mfcc_pair to get the mfcc data(mfcc1/mfcc2/pairs) for train, eval, test
2, run store_processed_data to put all data into npy files. 
   a, do normalization before store data into files. 
   b, z-score. 
   c, l2-normalize. 
   d, global. global mean
   e, max-min-scalar

   just look at the diagram of mfcc after normalize, z-score and l2-normalize looks work good. the diagram of two same commands looks similar.  
   
3, in the training, call load_processed_data to load data from npy files. 
   a, if the npy file is not created, create it by calling store_processed_data
