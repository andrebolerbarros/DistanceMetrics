# Cosine Similarity (and Distance)

Cosine Similarity measures the cosine of the angle between two non-zero vectors in an inner product space. It focuses on the direction of the vectors rather than their magnitude.

## Formula

$$ \text{similarity}(x, y) = \frac{x \cdot y}{\|x\| \|y\|} $$

*Note: Cosine Distance is often defined as $1 - \text{Cosine Similarity}$.*

## Visual Intuition

The angle $\theta$ between vectors. 
*   If vectors point in the exact same direction, similarity is 1 (distance 0). 
*   If they are orthogonal (90 degrees), similarity is 0. 
*   If they point in opposite directions, similarity is -1.

## When to Use It

*   **Text Analysis:** Widely used in Natural Language Processing (NLP) for document similarity (e.g., comparing TF-IDF vectors or word embeddings).
*   **Sparse Data:** Excellent for sparse, high-dimensional data, such as user-item matrices in recommendation systems.
*   **Direction Over Magnitude:** When the overall magnitude of the vectors is less important than their directional alignment (e.g., determining if a long document and a short document discuss the same topic).

## Python (scikit-learn / SciPy)

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_distances, cosine_similarity

X = np.array([[1.0, 0.0], [1.0, 1.0]])
Y = np.array([[2.0, 0.0]])

cosine_similarity(X, Y)   # [[1.], [0.707...]]  (scale of Y does not matter)
cosine_distances(X, Y)    # 1 - similarity: [[0.], [0.292...]]
```

*Note:* $1 - \text{similarity}$ is not a true metric, because it can violate the triangle inequality. If you need a proper metric, use the angular distance $\arccos(\text{similarity}) / \pi$.
