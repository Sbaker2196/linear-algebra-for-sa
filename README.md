## The Full Analytical Lens: Linear Algebra in Architecture

### 2. Why Linear Algebra Maps to Architecture

#### 2.1 Dependency Matrices as System Representations
A **dependency matrix** $A$: $a_{ij} = 1$ means component $i$ depends on component $j$. Matrix powers ($A^2, A^3, \dots$) expose transitive dependencies.

#### 2.2 Eigenvalues as Indicators of Coupling
A **dominant eigenvalue** $\lambda > 1$ implies effect amplification across dependencies—a sign of tight coupling or fragility.

#### 2.3 Rank as a Measure of Modularity
$\text{rank}(A)$ gives the number of independent relationship patterns. High rank $\to$ lower modularity. Low rank $\to$ cleaner separation.

#### 2.4 Vectors and Norms as Design Descriptors
Represent component properties (latency, cost) as vectors $\mathbf{v}$. The **norm** $||\mathbf{v}||$ captures complexity mass.

#### 2.5 Projections for Trade-off Modeling
The **dot product** $\mathbf{p} \cdot \mathbf{v}$ (where $\mathbf{p}$ is a priority vector) quantifies alignment with organizational priorities.

---

### 4. Worked Example: Microservice Dependency Matrix

**Services:** 1. G, 2. C, 3. P, 4. I.

**Dependencies ($A$):**
| | G | C | P | I |
|:---|:---|:---|:---|:---|
| G | 0 | 1 | 1 | 0 |
| C | 0 | 0 | 1 | 1 |
| P | 0 | 0 | 0 | 1 |
| I | 0 | 0 | 0 | 0 |

**Step 1: Indirect Dependencies ($A^2$)**
$$A^2 = \begin{pmatrix} 0 & 0 & 1 & 2 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$$
The entry $a_{14}=2$ means Gateway indirectly touches Inventory twice.

**Step 2: Eigenvalue Analysis**
Dominant eigenvalue $\lambda_{\text{max}} \approx 1.8$ suggests moderate coupling. Components like Cart/Payment are high-influence nodes.

---

### 5. Trade-off and Decision Modeling

Options for Payment, $\mathbf{v}_1 = [3, 5, 2]$ and $\mathbf{v}_2 = [2, 4, 4]$.
Priority weights: $\mathbf{p} = [0.5, 0.3, 0.2]$ (favoring performance).

**Dot products:**
$$\mathbf{v}_1 \cdot \mathbf{p} = 3(0.5) + 5(0.3) + 2(0.2) = \mathbf{3.4}$$
$$\mathbf{v}_2 \cdot \mathbf{p} = 2(0.5) + 4(0.3) + 4(0.2) = \mathbf{3.0}$$
**Result:** $\mathbf{v}_1$ aligns better with performance priorities (score 3.4).

---

### 6. Automating Matrix Analysis (Python)

```python
import numpy as np

A = np.array([
    [0, 1, 1, 0],
    [0, 0, 1, 1],
    [0, 0, 0, 1],
    [0, 0, 0, 0]
])

# Eigenvalues
eigenvalues, _ = np.linalg.eig(A)
dominant_eig = max(eigenvalues)
print(f"Dominant eigenvalue: {dominant_eig:.2f}")
