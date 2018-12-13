It is noted running LOCI model on MacOS with Python 2.7 may fail. 

One potential cause is the following code, as np.count_nonzero returns int instead of an array: [Issue Report](https://github.com/yzhao062/pyod/issues/36).