# Mahalanobis Distance

Mahalanobis Distance is an effective multivariate distance metric that measures the distance between a point and a distribution (or, equivalently, between two points using the distribution's covariance), accounting for feature correlation and differing scales.

## Formula

$$ d(x,y) = \sqrt{(x - y)^T \Sigma^{-1} (x - y)} $$

Where $\Sigma$ is the covariance matrix of the data. The most common use measures a point $x$ against the centre $\mu$ of a distribution: $d(x,\mu) = \sqrt{(x - \mu)^T \Sigma^{-1} (x - \mu)}$.

## Visual Intuition

Elliptical distance. It transforms the space according to the covariance of the data. While Euclidean distance treats all features equally, forming spherical boundaries, Mahalanobis distance stretches the space along the principal components, effectively forming elliptical boundaries that adapt to the variance in the data.

## When to Use It

*   **Correlated Features:** Essential when the features in your dataset are highly correlated and you want to avoid double-counting the effect of redundant information.
*   **Anomaly Detection:** Very effective for finding multivariate outliers, as it measures how many standard deviations away a point is from the mean of a distribution.
*   **Scale-Invariant Clustering:** Clustering where features have vastly different variances and covariances.

## Python (scikit-learn / SciPy)

```python
import numpy as np
from scipy.spatial.distance import mahalanobis

rng = np.random.default_rng(0)
X = rng.multivariate_normal([0, 0], [[2.0, 1.2], [1.2, 1.0]], size=500)

mu = X.mean(axis=0)
VI = np.linalg.inv(np.cov(X, rowvar=False))   # inverse covariance matrix

point = np.array([2.0, -1.0])
mahalanobis(point, mu, VI)   # distance of `point` from the centre of the data

# scikit-learn alternative (note: returns the SQUARED distance):
# from sklearn.covariance import EmpiricalCovariance
# EmpiricalCovariance().fit(X).mahalanobis(point.reshape(1, -1))
```
