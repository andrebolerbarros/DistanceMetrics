# Euclidean Distance

Euclidean Distance measures the straight-line distance between two points in Euclidean space.

## Formula

$$ d(x,y) = \sqrt{\sum_{i=1}^n (x_i - y_i)^2} $$

## Visual Intuition

Imagine a straight line connecting two points $x$ and $y$ on a standard Cartesian coordinate system. It represents the shortest path between them.

## When to Use It

*   **Continuous Data:** Best suited for continuous numerical data in low-dimensional space.
*   **Magnitude Matters:** When both scale and the absolute magnitude of the data are important.
*   **Default Option:** Often the default choice for clustering algorithms like K-Means and distance-based algorithms like K-Nearest Neighbors (KNN).

## Python (scikit-learn / SciPy)

```python
import numpy as np
from sklearn.metrics.pairwise import euclidean_distances

X = np.array([[0.0, 0.0], [1.0, 1.0]])
Y = np.array([[3.0, 4.0]])

euclidean_distances(X, Y)   # shape (2, 1): distance from each row of X to each row of Y

# For two single vectors, SciPy is more direct:
from scipy.spatial.distance import euclidean
euclidean(X[0], Y[0])       # 5.0
```
