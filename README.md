# Cluster Lab

An interactive, single-file clustering sandbox built in vanilla HTML/CSS/JS. Generate synthetic 2-D datasets, run five clustering algorithms side-by-side, compare quality metrics, and replay any experiment from a persistent run history — all without a server or build step.

**[Open `clustering-sandbox.html` directly in any browser — no install needed.](clustering-sandbox.html)**

---

## Screenshots

### Overlapping Blobs — compact Gaussian clusters
All five algorithms correctly separate three blobs. K-Means, Hierarchical and Mean Shift shine here. The Elbow Curve confirms k = 3.

![Blobs](docs/screenshot-blobs.png)

---

### Two Moons — non-convex crescent shapes
K-Means and Hierarchical (Ward) struggle with the curved boundary. DBSCAN and HDBSCAN cleanly separate the two crescents; Mean Shift also finds them when bandwidth is tuned correctly.

![Moons](docs/screenshot-moons.png)

---

### Two Tilted Lines — parallel diagonal structures
Elongated linear clusters at 45°. K-Means over-segments. DBSCAN and HDBSCAN correctly identify two lines; Hierarchical adapts with single/complete linkage.

![Lines](docs/screenshot-lines.png)

---

### Run History — reproducible experiments
Every dataset generation is logged with its seed, config and all algorithm metrics. One click replays any past run with identical data.

![Run History](docs/screenshot-history.png)

---

## Algorithms

### K-Means
Partitions data into **k** compact, spherical clusters by iteratively assigning points to the nearest centroid and recomputing centroids. Uses **K-Means++ initialisation** to reduce sensitivity to starting positions.

- **Parameters:** k (number of clusters), random seed
- **Auto-estimate:** sweeps k = 2–9, scores each with Silhouette + Elbow, picks the best combined signal
- **Strength:** fast, interpretable, excellent on well-separated Gaussian blobs
- **Weakness:** assumes convex clusters of similar size; fails on moons, rings, lines

### DBSCAN — Density-Based Spatial Clustering of Applications with Noise
Groups points that are densely packed together (within radius **ε** with at least **min_samples** neighbours). Points in low-density regions are labelled **noise** (−1).

- **Parameters:** ε (neighbourhood radius), min_samples
- **Auto-estimate:** k-distance knee heuristic to seed ε, then grid search scored by DBCV
- **Strength:** finds arbitrarily-shaped clusters; explicit noise handling; no need to specify k
- **Weakness:** struggles with varying density; ε is sensitive and data-scale dependent

### Hierarchical (Agglomerative)
Builds a tree of clusters by repeatedly merging the two closest groups. The **linkage criterion** defines "closest": Ward minimises within-cluster variance; Complete uses maximum pairwise distance; Average uses mean distance; Single uses minimum distance.

- **Parameters:** linkage (ward / complete / average / single), k
- **Auto-estimate:** sweeps k = 2–9 with Silhouette + Calinski-Harabasz scoring (Ward linkage)
- **Strength:** no need to specify k in advance; dendrogram reveals hierarchical structure
- **Weakness:** quadratic memory; Ward linkage still assumes convex clusters

### Mean Shift
Slides a kernel window over each point towards the local density peak (mode). Converges to cluster centres without specifying k — the number of clusters emerges naturally from the data's density landscape.

- **Parameters:** bandwidth (kernel radius)
- **Auto-estimate:** builds a grid around the k-NN heuristic estimate, runs Mean Shift at each bandwidth, picks the highest Silhouette score
- **Strength:** automatically finds k; works well on smooth, unimodal density clusters
- **Weakness:** bandwidth critically controls granularity; slow on large datasets

### HDBSCAN — Hierarchical DBSCAN
Extends DBSCAN into a hierarchy by building the **minimum spanning tree** on mutual reachability distances, condensing it into a cluster tree, and selecting stable clusters via the **Excess of Mass** criterion. Handles variable-density clusters and marks low-density points as noise.

- **Parameters:** min_cluster_size (mcs), min_samples (ms)
- **Auto-estimate:** grid search over mcs candidates scaled to dataset size, scored by DBCV with cluster-count penalty
- **Strength:** no ε to tune; handles multi-density data; DBSCAN is a special case
- **Weakness:** computationally heavier (O(n²) pairwise); can fragment elongated structures at small mcs

---

## Metrics

| Metric | Range | Better | Algorithms |
|--------|-------|--------|-----------|
| **Silhouette** | −1 → +1 | Higher | All |
| **Calinski-Harabasz (CH)** | 0 → ∞ | Higher | All |
| **Davies-Bouldin (DB)** | 0 → ∞ | Lower | All |
| **Gap Statistic** | — | Higher gap vs. random | K-Means |
| **DBCV** | −1 → +1 | Higher | DBSCAN, HDBSCAN |

### Silhouette Score
For each point, compares its mean intra-cluster distance **a** to its mean distance to the nearest other cluster **b**: `(b − a) / max(a, b)`. Averaged across all points. Values near +1 mean tight, well-separated clusters; near −1 means points are in the wrong cluster.

### Calinski-Harabasz Index
Ratio of between-cluster scatter to within-cluster scatter. Higher values indicate dense, well-separated clusters. Biased towards convex clusters and tends to favour more clusters.

### Davies-Bouldin Index
Average over each cluster of the worst-case ratio of intra-cluster scatter to inter-cluster distance. Lower is better. Penalises clusters that are spread out or too close together.

### Gap Statistic
Compares the within-cluster dispersion to a null reference distribution (uniform random data). The optimal k is where the gap between real and random dispersion is largest. Shown as an interactive plot in the **Gap Statistic** tab.

### DBCV — Density-Based Cluster Validation *(Moulavi et al., 2014)*
Designed specifically for density-based clusters. Computes per-cluster **density sparseness** (via Prim's MST on mutual reachability distances) and compares it to **density separation** between clusters. Ranges from −1 to +1; higher means denser, better-separated clusters. More reliable than Silhouette for non-convex shapes.

---

## Synthetic Datasets

| Type | Description | Challenging for |
|------|-------------|-----------------|
| **Overlapping Blobs** | Gaussian clusters with configurable spread | Nothing — the baseline |
| **Two Moons** | Interlocking crescent shapes | K-Means, Hierarchical (Ward) |
| **Concentric Rings** | Nested circular structures | K-Means, Hierarchical (Ward) |
| **Two Lines** | Parallel horizontal lines | Algorithms assuming convex clusters |
| **Two Tilted Lines** | Same but rotated 45° | As above; also exposes axis-aligned assumptions |
| **Custom Blobs** | User-defined k, sample size and spread | Configurable difficulty |

---

## Features

- **Run All Algorithms** — one button triggers all five auto-estimators in sequence
- **Auto-estimate** on every algorithm — optimised parameter search, no manual tuning needed
- **Seed display & replay** — every dataset shows its seed; Run History tab lets you re-run any past experiment with identical data
- **Export run log** — downloads a plain-text file with full parameters and metrics for every session
- **Metrics Table tab** — colour-coded comparison of all metrics across all algorithms
- **Silhouette Plots tab** — per-algorithm silhouette bar charts
- **Gap Statistic tab** — interactive plot of gap vs. k
- **URL state** — current config is encoded in the URL hash; share or bookmark any experiment
- **Export CSV** — download the current dataset with cluster labels for all algorithms

---

## Usage

```bash
# Clone and open — no build step required
git clone https://github.com/aatabarezz/clustering-sandbox.git
open clustering-sandbox/clustering-sandbox.html
```

Or simply download [`clustering-sandbox.html`](clustering-sandbox.html) and open it in any modern browser.

---

## Tech Stack

Pure HTML · CSS · Vanilla JS · [Plotly.js](https://plotly.com/javascript/) (charts) · No frameworks · No build tools
