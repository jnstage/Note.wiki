## numpy.mean
```py
X_mean = Numpy.mean(X[:, :] ,0).reshape(1, -1)
# X[:, :] -> input array
# 0 -> axis=0 对每一列做mean; 1-> axis=1 对每一行做mean; NONE -> 对整体做mean
```
## numpy.std
```py
# standard deviation
X_std  = Numpy.std(X[:, :], 0).reshape(1, -1)
```
