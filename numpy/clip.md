## numpy.clip()
```py
x=np.array([[1,2,3,5,6,7,8,9],[1,2,3,5,6,7,8,9]])
np.clip(x,3,8)
```
```sh
array([[3, 3, 3, 5, 6, 7, 8, 8],
       [3, 3, 3, 5, 6, 7, 8, 8]])
```
## Sigmoid function using numpy.clip
```py
def _sigmoid(z):
  numpy.clip(1 / (1.0 + np.exp(-z)), 1e-8, 1 - (1e-8))
```
## logistic regression function using Sigmoid
```py
_sigmoid(numpy.matmul(X, w) + b)
```
