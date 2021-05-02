## array []
[1,-1] -> line number = 1; column number be be caculated
[1:,:5] -> from 2. line to the last line, from 1. column to 5. column
## shape
```py
c = array([[1,1],[1,2],[1,3],[1,4]])
c.shape
```
```sh
(4 2)
```
c.shape[0] -> 行数  
c.shape[1] -> 列数
## Numpy.arange()
```py
# Parse csv files to numpy array
numpy.arange(5)
numpy.arange(1,5)
```
```sh
[0 1 2 3 4]
[1 2 3 4]
```
## Numpy.array
 ### csv -> numpy array
```py
# Parse csv files to numpy array
with open(X_train_fpath) as f:
    next(f)
    Numpy.array([line.strip('\n').split(',')[1:] for line in f], dtype = float)#
    #line.strip
```
