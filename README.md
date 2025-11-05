# Quantifying Software Architecture: An Analytical Lens via Linear Algebra

**(A Thought Experiment)**

I created this as a thought experiment to explore whether software architecture can be made more *quantifiable* — to support design decisions with data instead of just intuition or heuristics. I prefer to stay anonymous; I’d appreciate feedback, critiques, or extensions to the idea. This is a starting point, not a finished paper.

---

## 💡 Executive Summary

Modern software systems have evolved into sprawling ecosystems of microservices, APIs, and distributed components. As these systems grow, so does the invisible web of dependencies that binds them together.

Architecture diagrams capture structure, but they rarely capture ***influence*** — how changes, failures, and design decisions ripple through a system. This post introduces a simple analytical lens for software architecture based on **linear algebra**. By representing architectural elements as vectors and matrices, we can measure and reason about properties such as coupling intensity, modular independence, and design trade-offs.

Using basic matrix operations, we can:

* Reveal hidden dependency chains and **transitive coupling**.
* Identify the most influential or fragile components through **eigenvalue analysis**.
* Assess modularity and architectural drift via **matrix rank**.
* Compare design alternatives as weighted vectors aligned with organizational priorities.

---

## 1. Introduction

Architecture is the control surface of software complexity. Every dependency, interface, and service boundary contributes to a system’s behavior at scale. Yet, as architectures expand, their internal dynamics become opaque.

This post explores how **linear algebra** can express architectures as systems of relationships: components $\to$ **vectors**, dependencies $\to$ **matrices**. Matrix powers ($A^2, A^3, \dots$) reveal transitive effects; eigenvalues surface dominant influence; rank measures modular independence; projections quantify trade-offs.

---

## 2. Why Linear Algebra Maps to Architecture

### 2.1 Dependency Matrices as System Representations
A **dependency matrix** $A$ represents how components depend on one another.
$$a_{ij} = 1 \text{ means component } i \text{ depends on component } j.$$
Matrix powers ($A^2, A^3, \dots$) expose transitive dependencies.

### 2.2 Eigenvalues as Indicators of Coupling
An **eigenvalue** $\lambda$ measures how much a system amplifies change along a direction. A **dominant eigenvalue** $\lambda > 1$ implies effect amplification across dependencies — a sign of tight coupling or fragility.

### 2.3 Rank as a Measure of Modularity
$\text{rank}(A)$ gives the number of independent relationship patterns. **High rank** $\to$ overlapping dependencies $\to$ lower modularity. **Low rank** $\to$ cleaner separation.

### 2.4 Vectors and Norms as Design Descriptors
Represent component properties (latency, cost, maintainability) as vectors $\mathbf{v}$. The **norm** $||\mathbf{v}||$ captures overall magnitude (complexity mass) useful for comparisons.

### 2.5 Projections for Trade-off Modeling
Represent design options as vectors $\mathbf{v}$ and priorities as a weight vector $\mathbf{p}$. The **dot product** $\mathbf{p} \cdot \mathbf{v}$ quantifies alignment with organizational priorities.

---

## 3. Core Concept Summary

| Linear Algebra Concept | Architectural Analogy | Typical Use |
| :----------------------- | :---------------------- | :---------------------------------- |
| Vector | Properties of a component (latency, cost, load) | Trade-off analysis |
| Matrix | Relationships between components | Dependency mapping, coupling detection |
| Eigenvalue | Degree of system coupling/influence | Identify critical components |
| Rank | Effective modularity | Detect architectural drift |
| Projection | Evaluate along business priorities | Decision scoring |
| Norm | Overall impact of a design | Complexity scoring |

---

## 4. Worked Example: Microservice Dependency Matrix

**Services:** 1. Gateway (G), 2. Cart (C), 3. Payment (P), 4. Inventory (I)

**Dependencies ($1 = \text{depends on}$):**

| | G | C | P | I |
|:---|:---|:---|:---|:---|
| G | 0 | 1 | 1 | 0 |
| C | 0 | 0 | 1 | 1 |
| P | 0 | 0 | 0 | 1 |
| I | 0 | 0 | 0 | 0 |

**Interpretation:** Gateway $\to$ Cart and Payment. Cart $\to$ Payment and Inventory. Payment $\to$ Inventory. Gateway $\to$ Cart $\to$ Payment $\to$ Inventory is a transitive chain.

### Step 1: Indirect Dependencies
Compute $A^2$ to see 2-hop paths.
$$A^2 = \begin{pmatrix} 0 & 0 & 1 & 2 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$$
The entry $a_{14}=2$ means the **Gateway** (row 1) indirectly touches **Inventory** (column 4) twice (two different paths).

### Step 2: Eigenvalue Analysis
Dominant eigenvalue $\lambda_{\text{max}} \approx 1.8$ suggests moderate coupling. Components aligned with the dominant eigenvector (e.g., Cart, Payment) are high-influence nodes.

### Step 3: Design Implications
* Refactor candidate: Payment (may amplify failures).
* Decouple Gateway (async queues or APIs).
* Consider domain boundary adjustments ($\text{Cart} + \text{Payment} \to \text{"Order"}$ domain).

---

## 5. Trade-off and Decision Modeling

Two redesign options for Payment (Latency/Perf, Cost, Maintainability):
* $\mathbf{v}_1 = [3, 5, 2]$
* $\mathbf{v}_2 = [2, 4, 4]$

Priority weights: $\mathbf{p} = [0.5, 0.3, 0.2]$

**Dot products:**
$$\mathbf{v}_1 \cdot \mathbf{p} = 3(0.5) + 5(0.3) + 2(0.2) = \mathbf{3.4}$$
$$\mathbf{v}_2 \cdot \mathbf{p} = 2(0.5) + 4(0.3) + 4(0.2) = \mathbf{3.0}$$
**Interpretation:** $\mathbf{v}_1$ aligns better with the current organizational priorities (higher $3.4$ score). $\mathbf{v}_2$ favors maintainability (lower $3.0$ score).

---

## 6. Automating Matrix Analysis (Python)

```python
import numpy as np

services = ["Gateway", "Cart", "Payment", "Inventory"]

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

# Indirect dependencies
A2 = np.linalg.matrix_power(A, 2)
print("\nIndirect dependencies (A^2):\n", A2)
