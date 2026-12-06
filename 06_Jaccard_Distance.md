# Jaccard Distance

Jaccard Distance measures dissimilarity between sample sets. It is complementary to the Jaccard Similarity Coefficient, and is defined as the difference of the sizes of the union and the intersection of two sets divided by the size of the union.

## Formula

$$ d(x,y) = 1 - \frac{|x \cap y|}{|x \cup y|} $$

*(Note: The term $\frac{|x \cap y|}{|x \cup y|}$ is the Jaccard Similarity, also known as Intersection over Union or IoU).*

## Visual Intuition

Intersection over union. Visualize a Venn diagram representing two sets: the similarity is the area of their overlap divided by the total area covered by both sets combined.

## When to Use It

*   **Binary / Set-Based Data:** Perfect for comparing sets of items (e.g., comparing the shopping baskets of two customers).
*   **Comparison of Discrete Features:** Working with categorical features that have been one-hot encoded or represent present/absent states.
*   **Document Similarity:** Based on the sets of unique words present in the documents (ignoring frequency entirely, unlike Cosine Similarity applied to TF-IDF).

## Python (scikit-learn / SciPy)

```python
import numpy as np
from sklearn.metrics import pairwise_distances

# Rows are items, columns are presence/absence of a feature (booleans)
X = np.array([[1, 1, 0, 0],
              [1, 0, 1, 0]], dtype=bool)

pairwise_distances(X, metric='jaccard')   # off-diagonal = 1 - 1/3 = 0.667

# For two single vectors, SciPy:
from scipy.spatial.distance import jaccard
jaccard(X[0], X[1])                        # 0.667
```

*Note:* `sklearn.metrics.jaccard_score` is a classification score comparing predicted and true labels, not a pairwise distance between samples. Input to the distance functions should be boolean or binary.
