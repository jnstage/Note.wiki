## random.seed
### Numpy.random.seed()
seed() 用于指定随机数生成时所用算法开始的整数值。
1. 如果使用相同的seed( )值，则每次生成的随即数都相同；
2. 如果不设置这个值，则系统根据时间来自己选择这个值，此时每次生成的随机数因时间差异而不同。
3. 设置的seed()值仅一次有效

### Numpy.random.random()

### Numpy.random.randint()
```py
#10x10 0-10 int matrix
a=Numpy.random.randint(0,10,size=[10,10])
```
### Numpy.random.shuffle
```py
randomize=np.arange(10)
randomize
```
```sh
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```
```py
Numpy.random.shuffle(randomize)
randomize
```
```sh
array([5, 3, 8, 4, 0, 6, 2, 7, 9, 1])
```
