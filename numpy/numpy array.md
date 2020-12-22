## Numpy.array
 ### csv -> numpy array

```py
Numpy.array([line.strip('\n').split(',')[1:] for line in f], dtype = float)
```
