Welcome to the Data-Manifold-Convolution wiki!

# Data Manifold Convolution

This repository includes matlab functions (DMC_symmetric.m, DMC_asymmetric.m) which implement an operation I developed called **data manifold convolution** (DMC). DMC takes two sets of vectors, in a space of arbitrary dimensionality, and one parameter k, and computes a metric of their effective "overlap." Similar to ordinary convolution, DMC will output a higher value if the two sets of points coincide in their spatial distributions. Specifically, for two sets X and Y, DMC looks at the k-nearest neighbors of each point of X in set Y, and vice versa. It then averages the similarities between the points in X and its K-nearest neighbors in Y and vsv. The code here uses a radial basis function kernel/normal distribution-based similarity metric between pairs of points. 


![sdf](https://github.com/M-Lin-DM/Data-Manifold-Convolution/blob/master/conv_with_Npoints.PNG)

