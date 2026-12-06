# Distance Metrics in Machine Learning

This folder contains theoretical notes and practical guides for various distance metrics commonly used in Machine Learning. Choosing the right way to measure similarity or dissimilarity between data is crucial for the performance of many algorithms (e.g., K-Nearest Neighbors, Clustering, Anomaly Detection).

## Overview & Quick Reference

| Metric | Primary Use Case (Mnemonic) | Formula Concept |
|---|---|---|
| [Euclidean Distance](01_Euclidean_Distance.md) | Continuous numerical data | Straight line between points |
| [Manhattan Distance](02_Manhattan_Distance.md) | Grid-based data | Moves on a grid (horizontal + vertical) |
| [Cosine Similarity](03_Cosine_Similarity.md) | Text / embeddings | Angle between vectors (Direction over magnitude) |
| [Mahalanobis Distance](04_Mahalanobis_Distance.md) | Correlated features | Elliptical distance (adjusted for covariance) |
| [Minkowski Distance](05_Minkowski_Distance.md) | Generalization | Controlled by $p$ (Generalizes Manhattan & Euclidean) |
| [Jaccard Distance](06_Jaccard_Distance.md) | Sets / Binary features | Intersection over union |
| [Hamming Distance](07_Hamming_Distance.md) | Equal-length strings | Counts positions that differ |

## Running the code snippets

Each note ends with a short, self-contained Python example using NumPy, SciPy and scikit-learn (versions tested are in [`requirements.txt`](./requirements.txt)):

```bash
python -m pip install -r requirements.txt
```

## References

- Deza, M. M. & Deza, E. *Encyclopedia of Distances*. Springer.
- Mahalanobis, P. C. (1936). On the generalised distance in statistics. *Proceedings of the National Institute of Sciences of India* 2(1), 49–55.
- Jaccard, P. (1912). The distribution of the flora in the alpine zone. *New Phytologist* 11(2), 37–50.
- Hamming, R. W. (1950). Error detecting and error correcting codes. *Bell System Technical Journal* 29(2), 147–160.
- [scikit-learn: pairwise metrics](https://scikit-learn.org/stable/modules/metrics.html) and [SciPy: `scipy.spatial.distance`](https://docs.scipy.org/doc/scipy/reference/spatial.distance.html) documentation.

## License

MIT — see [`LICENSE`](./LICENSE).
