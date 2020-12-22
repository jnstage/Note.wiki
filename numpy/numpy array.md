## csv -> numpy array
Np.array([line.strip('\n').split(',')[1:] for line in f], dtype = float)
