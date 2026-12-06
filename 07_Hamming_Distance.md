# Hamming Distance

Hamming Distance measures the distance between two sequences of equal length by counting the number of positions at which the corresponding symbols are different.

## Formula

$$ d(x,y) = \sum_{i=1}^n \mathbf{1}_{x_i \neq y_i} $$

*(Where the indicator function $\mathbf{1}$ is 1 if $x_i \neq y_i$, and 0 otherwise)*

## Visual Intuition

Compares sequences position by position.

Example:
```text
x: 1 0 1 0 0
y: 1 1 0 1 1
   ^ ^ ^ ^ ^
   = X X X X
```
In this sequence, there are mismatches at the 2nd, 3rd, 4th, and 5th positions. The total Hamming Distance would be 4.

## When to Use It

*   **Categorical Data:** When features are categorical, it acts as a simple mismatch counter (useful for nearest neighbors on categorical variables).
*   **Error Detection:** Historically and commonly used in telecommunication for error detection and correction.
*   **Equal Length Strings:** Comparing binary strings, DNA sequences, or aligned text strings of the identical length.

## Python (scikit-learn / SciPy)

```python
import numpy as np
from scipy.spatial.distance import hamming

x = np.array([1, 0, 1, 0, 0])
y = np.array([1, 1, 0, 1, 1])

hamming(x, y)             # 0.8: the PROPORTION of positions that differ
hamming(x, y) * len(x)    # 4.0: the number of differing positions (the count above)

# Pairwise version (also returns proportions):
# from sklearn.metrics import pairwise_distances
# pairwise_distances(np.vstack([x, y]), metric='hamming')
```
