# Manhattan Distance

Manhattan Distance (also known as Taxicab geometry, City Block distance, or L1 norm) measures distance based on a grid-like path.

## Formula

$$ d(x,y) = \sum_{i=1}^n |x_i - y_i| $$

## Visual Intuition

Imagine moving on a grid (only horizontal and vertical movements allowed). It reflects the path a taxi would have to take in a city with perfectly grid-like streets to get from point A to point B.

## When to Use It

*   **Grid-like Patterns:** E.g., navigating city blocks, or when movement is inherently restricted to axes.
*   **Diagonal Cost:** When diagonal movement is not allowed or has a disproportionately higher cost compared to axis-aligned movement.
*   **Robustness:** More robust to outliers compared to Euclidean distance because it doesn't square the differences, thus reducing the penalty for large individual feature differences.

## Python (scikit-learn / SciPy)

```python
import numpy as np
from sklearn.metrics.pairwise import manhattan_distances

X = np.array([[0.0, 0.0], [1.0, 1.0]])
Y = np.array([[3.0, 4.0]])

manhattan_distances(X, Y)   # shape (2, 1): [[7.], [5.]]

# For two single vectors, SciPy calls it "cityblock":
from scipy.spatial.distance import cityblock
cityblock(X[0], Y[0])       # 7.0
```
