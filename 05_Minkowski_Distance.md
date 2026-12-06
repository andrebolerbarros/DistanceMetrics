# Minkowski Distance

Minkowski Distance is a metric in a normed vector space which can be considered as a generalized form of both the Euclidean distance and the Manhattan distance. It is parameterized by a value $p$.

## Formula

$$ d(x,y) = \left( \sum_{i=1}^n |x_i - y_i|^p \right)^{\frac{1}{p}} $$

## Visual Intuition

It represents a family of distances controlled by the parameter $p$. The shape of a "unit circle" (points at a distance of 1 from the origin) changes with $p$:
*   $p = 1$: Equivalent to Manhattan distance (diamond shape unit circle).
*   $p = 2$: Equivalent to Euclidean distance (circular unit circle).
*   $p = \infty$: Equivalent to Chebyshev distance (square unit circle).

## When to Use It

*   **Generalization:** When you want to experiment with different distance metrics algorithmically by treating $p$ as a hyperparameter to tune.
*   **Adjusting Influence:** Useful when you need to adjust the influence of large differences. Higher values of $p$ place more emphasis on the largest difference among features.
*   **Different Norms:** When dealing with data that inherently requires different mathematical norms.

## Python (scikit-learn / SciPy)

```python
import numpy as np
from sklearn.metrics import pairwise_distances

X = np.array([[0.0, 0.0], [1.0, 1.0]])
Y = np.array([[3.0, 4.0]])

pairwise_distances(X, Y, metric='minkowski', p=1)   # Manhattan: [[7.], [5.]]
pairwise_distances(X, Y, metric='minkowski', p=2)   # Euclidean: [[5.], [3.606]]
pairwise_distances(X, Y, metric='chebyshev')         # p -> infinity: [[4.], [3.]]
```

*Note:* Minkowski distance is a true metric only for $p \ge 1$; for $0 < p < 1$ the triangle inequality fails. As $p \to \infty$ it becomes the Chebyshev distance, $\max_i |x_i - y_i|$.
