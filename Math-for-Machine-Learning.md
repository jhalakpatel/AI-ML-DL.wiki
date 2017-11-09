# Math Basics
1. [Basic Tensor Operations](https://hackernoon.com/learning-ai-if-you-suck-at-math-p4-tensors-illustrated-with-cats-27f0002c9b32)
2. [Principal Component Analysis](https://georgemdallas.wordpress.com/2013/10/30/principal-component-analysis-4-dummies-eigenvectors-eigenvalues-and-dimension-reduction/): When dealing with high dimensions, but the information can be captured in lower dimensions i.e. data has low intrinsic dimensionality which makes the algorithm scalable and lifts the curse of high dimensions. PCA is useful for eliminating higher dimensions. 

      [Intuitions](https://stats.stackexchange.com/questions/2691/making-sense-of-principal-component-analysis-eigenvectors-eigenvalues): Principal components are the directions in which data has the highest variance. The direction of the first principal component is given by the first eigenvector of the covariance matrix.
PCA is not selecting some characteristics and discarding the others. Instead, it constructs some new characteristics that turn out to summarize our list 


3. Single Value Decomposition (SVD)
4. Eigen Values and Eigen-Vectors: Eigen-Vectors can be used as a bases for representing any vector (for eg) in N dimension space. 
For a general setting, we have a system, which takes N dim input "x", applies some Linear Transformation i.e. "A", we are interested in knowing output y = Ax. Now matrix multiplication is computationally intensive. How to deal with it.
Eigen-Vectors to the rescue. Eigen-Vectors are the vectors which do not change direction when a Linear Transformation "A" is applied to it. Thus, A. (Eigen-Vector) = Lambda (some constant) x Eigen-Vector.
Thus Eigen-Vector i.e. V is only scaled.
Now for any system, we V is the bases, any input x can be represented as linear combination of V. 
x = bV. So, y = Ax --> A (bV) --> b (AV) --> b . Lambda . V. Thus easier to calculate the transformation.
Useful Links For Intution: [1](https://math.stackexchange.com/questions/1814197/i-need-an-intuitive-explanation-of-eigenvalues-and-eigenvectors) [2](https://math.stackexchange.com/questions/243533/how-to-intuitively-understand-eigenvalue-and-eigenvector)

5. Euclidean Distance
6. [Affine Transformation](https://en.wikipedia.org/wiki/Affine_transformation)
7. [Kronecker Product - Outer Product of Matrices](https://en.wikipedia.org/wiki/Kronecker_product)
8. Covariance Matrix - 
9. [Winograd Algorithm](https://en.wikipedia.org/wiki/Coppersmith%E2%80%93Winograd_algorithm)


## Blogs
1. [Matrix Factorization](https://sites.google.com/site/igorcarron2/matrixfactorizations)

## Videos
1. [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

## CheatSheet
1. [Linear Algebra CheatSheet](https://medium.com/towards-data-science/linear-algebra-cheat-sheet-for-deep-learning-cd67aba4526c)

## Aside
1. [Time Complexity of Mathematical-Arithmetic Operations](https://en.wikipedia.org/wiki/Computational_complexity_of_mathematical_operations)