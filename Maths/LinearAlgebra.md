# LINEAR ALGEBRA — Complete GATE Notes

---

## PART 1: The Big Picture

**What is Linear Algebra?**

Linear Algebra is the branch of mathematics that deals with **vectors, matrices, and linear equations** — basically, anything where quantities add together and scale in a straight-line ("linear") way, rather than curving.

Think of it this way: a matrix is just a compact way of writing down a system of equations or a transformation (like rotating, scaling, or shrinking space). Linear Algebra gives us tools to:
- Solve many equations at once (systems of linear equations).
- Understand how transformations stretch, rotate, or flip space.
- Find "special directions" in a transformation that don't change direction (eigenvectors).

**Why does it exist / what problem does it solve?**

In real life, most systems (traffic flow, electrical circuits, economics, graphics, machine learning) involve many variables that depend on each other. Solving these one by one is painful. Linear Algebra gives a unified, compact notation (matrices) and a toolbox of theorems to solve and analyze such systems efficiently.

**Where is it used in Computer Science?**

- **Computer Graphics**: rotating/scaling images uses matrices.
- **Machine Learning / AI**: neural networks are literally chains of matrix multiplications.
- **Computer Vision**: image transformations, compression (SVD uses eigenvalues).
- **Google's PageRank**: eigenvectors rank web pages.
- **Cryptography, Coding Theory, Compiler optimization (data flow uses linear systems)**.
- **Solving recurrences, graph theory (adjacency matrices)**.

**Why does GATE ask questions from it?**

Because it tests:
- Logical, step-by-step manipulation ability (row reduction, determinant tricks).
- Conceptual clarity (many questions are "trap" conceptual MCQs, not just calculation).
- It's foundational to other GATE subjects (Data Structures, Compiler Design, ML electives).

GATE typically asks **2–4 questions** from Linear Algebra in CS/IT, often worth 3-5% of total marks — small but very "scoring" if concepts are clear, because the calculations are usually short.

---

## PART 2: Teaching Every Subtopic

---

### 1. Vector Spaces

**Concept in simple language:**
A **vector space** is just a "playground" of objects (called vectors) where you are allowed to do two operations safely, without ever leaving the playground:
1. **Add** two vectors → you get another vector in the same playground.
2. **Multiply (scale)** a vector by a number (scalar) → you still stay in the playground.

That's it. If a set of objects supports these two operations consistently (following some rules), it's called a vector space.

**How it works step by step:**
1. Take a set $V$ (could be arrows in 2D, columns of numbers, even polynomials or matrices).
2. Define what "addition" means for these objects.
3. Define what "scalar multiplication" means.
4. Check 10 axioms (rules) — if all hold, $V$ is a vector space over a field (usually real numbers $\mathbb{R}$).

**The 10 Axioms (rules) a vector space must satisfy:**
For all vectors $u, v, w \in V$ and scalars $a, b$:
1. Closure under addition: $u + v \in V$
2. Closure under scalar multiplication: $a \cdot v \in V$
3. Commutativity: $u + v = v + u$
4. Associativity of addition: $(u+v)+w = u+(v+w)$
5. Additive identity: there exists $0 \in V$ such that $v + 0 = v$
6. Additive inverse: for every $v$, there exists $-v$ such that $v + (-v) = 0$
7. Associativity of scalar multiplication: $a(bv) = (ab)v$
8. Distributive over vector addition: $a(u+v) = au + av$
9. Distributive over scalar addition: $(a+b)v = av + bv$
10. Multiplicative identity: $1 \cdot v = v$

**Simple example:**
$\mathbb{R}^2$ (all pairs $(x, y)$) is a vector space. Take $u = (1,2)$, $v = (3,4)$.
- $u + v = (4, 6)$ ✅ still in $\mathbb{R}^2$
- $5u = (5, 10)$ ✅ still in $\mathbb{R}^2$

**Important properties/assumptions:**
- The **zero vector** is unique and always belongs to any vector space.
- Every vector space needs a well-defined "field" of scalars (in GATE, this is always real numbers $\mathbb{R}$).
- Common vector spaces in GATE: $\mathbb{R}^n$, set of all $m \times n$ matrices, set of polynomials of degree ≤ n.

**Common mistakes:**
- Thinking any random set with numbers is a vector space — you MUST check closure and the zero vector exists.
- Forgetting that a set **without** the zero vector can never be a vector space (fails axiom 5).

**Key Takeaways:**
- A vector space = a set where addition and scalar multiplication stay "inside" the set and follow 10 basic rules.
- Zero vector must always exist and be unique.
- $\mathbb{R}^n$ is the most common example in GATE.
- Checking "closure" and "zero vector present" catches 90% of trick questions.

---

### 2. Subspaces (Theorem)

**Concept in simple language:**
A **subspace** is a smaller vector space living *inside* a bigger vector space, using the same addition and scalar multiplication rules.

Instead of checking all 10 axioms again (which is tedious), we use a shortcut: the **Subspace Test Theorem**.

**Subspace Test Theorem:**
A subset $W$ of a vector space $V$ is a subspace if and only if:
1. $W$ is non-empty (usually shown by verifying $0 \in W$).
2. $W$ is closed under addition: if $u, w \in W$, then $u + w \in W$.
3. $W$ is closed under scalar multiplication: if $w \in W$ and $a$ is a scalar, then $aw \in W$.

(These two closure conditions can be combined into one: for all scalars $a,b$ and $u,w \in W$: $au + bw \in W$.)

**How it works step by step (example):**
Check if $W = \{(x, y) \in \mathbb{R}^2 : x + y = 0\}$ is a subspace of $\mathbb{R}^2$.
1. Is $(0,0) \in W$? $0+0=0$ ✅ yes.
2. Take $u=(1,-1)$, $v=(2,-2)$, both in $W$. $u+v = (3,-3)$. Check: $3+(-3)=0$ ✅ closed under addition.
3. Take $a=5$: $5u = (5,-5)$. Check: $5+(-5)=0$ ✅ closed under scalar multiplication.
So $W$ **is** a subspace.

**Counter-example:** $W = \{(x,y): x+y=1\}$ — does NOT contain $(0,0)$ since $0+0 \ne 1$. So it fails immediately — **not** a subspace (this is a very common GATE trap: any equation with a constant ≠ 0 on the right side is never a subspace).

**Important properties/rules:**
- Every vector space has at least two "trivial" subspaces: $\{0\}$ and $V$ itself.
- The **intersection** of two subspaces is always a subspace.
- The **union** of two subspaces is generally **NOT** a subspace (classic trap).
- A subspace must pass through the origin (contain the zero vector).

**Common mistakes:**
- Assuming union of subspaces is a subspace — it's not, unless one is contained in the other.
- Forgetting to check the zero vector — the fastest way to eliminate a "not a subspace" option in MCQs.

**Key Takeaways:**
- Fastest check: does it contain the zero vector? If no → not a subspace, done.
- Then verify closure under addition and scalar multiplication.
- Intersection of subspaces = subspace; Union generally is NOT.
- Equations with a non-zero constant term never define a subspace.

---

### 3. Spanning Set

**Concept in simple language:**
The **span** of a set of vectors is *everything you can build* using only addition and scalar multiplication of those vectors. If you can reach every vector in a space $V$ using some set $S$, we say $S$ **spans** $V$ (S is a "spanning set").

**How it works step by step:**
Given vectors $v_1, v_2, \dots, v_n$, their span is:
$$\text{span}(v_1,\dots,v_n) = \{a_1v_1 + a_2v_2 + \dots + a_nv_n : a_1,\dots,a_n \in \mathbb{R}\}$$
This is called a **linear combination**.

**Example:**
Does $\{(1,0), (0,1)\}$ span $\mathbb{R}^2$? Any $(x,y)$ can be written as $x(1,0) + y(0,1)$. Yes — this spans all of $\mathbb{R}^2$.

Does $\{(1,1), (2,2)\}$ span $\mathbb{R}^2$? These are both on the line $y=x$; any combination $a(1,1)+b(2,2) = (a+2b)(1,1)$ still lies on line $y=x$. So it can **never** reach a point like $(1,0)$. This set does **NOT** span $\mathbb{R}^2$ — it only spans a line (1D subspace).

**Important properties:**
- A spanning set can have *extra*, unnecessary vectors — spanning does not require the smallest possible set.
- The span of any set of vectors is always a subspace.
- To span $\mathbb{R}^n$, you need **at least** $n$ vectors (fewer is never enough).

**Common mistakes:**
- Confusing "spans the space" with "is a basis of the space" — spanning just means *covering* everything; it doesn't require the vectors to be independent (no redundancy).
- Assuming any $n$ vectors in $\mathbb{R}^n$ automatically span it — only true if they are linearly independent too (see next topic).

**Key Takeaways:**
- Span = the set of all linear combinations of given vectors.
- Span of a set is always a subspace.
- Need ≥ $n$ vectors to span $\mathbb{R}^n$, but that alone isn't sufficient — they must be independent too.
- Spanning set can have redundant vectors; a basis cannot.

---

### 4. Linear Independence of Vectors (Theorem)

**Concept in simple language:**
Vectors are **linearly independent** if none of them is "redundant" — meaning no vector in the set can be written as a combination of the others. If one CAN be written using the others, the set is **linearly dependent**.

**How it works step by step:**
Vectors $v_1, \dots, v_n$ are linearly independent if the **only** solution to:
$$c_1v_1 + c_2v_2 + \dots + c_nv_n = 0$$
is the trivial solution $c_1 = c_2 = \dots = c_n = 0$.

If there's ANY other solution (some $c_i \ne 0$), the vectors are linearly **dependent**.

**Practical test (Theorem):** Arrange the vectors as rows (or columns) of a matrix $A$. Then:
- If $\det(A) \ne 0$ (for a square matrix) → vectors are **linearly independent**.
- If $\det(A) = 0$ → vectors are **linearly dependent**.
- For non-square matrices, use rank: if $\text{rank}(A) = $ number of vectors → independent; else dependent.

**Example:**
Check if $(1,2)$ and $(2,4)$ are independent.
$$\det\begin{pmatrix}1 & 2\\2 & 4\end{pmatrix} = (1)(4)-(2)(2) = 0$$
Determinant is 0 → **linearly dependent** (notice $(2,4) = 2 \times (1,2)$, confirming it).

**Important properties:**
- Any set containing the **zero vector** is automatically linearly dependent.
- More vectors than dimensions ⇒ automatically dependent (e.g., 3 vectors in $\mathbb{R}^2$ are always dependent).
- A set of mutually orthogonal non-zero vectors is always linearly independent.

**Common mistakes:**
- Thinking "no vector is a multiple of another" is enough to prove independence for 3+ vectors — it's necessary but not sufficient (dependency can involve a combination of several vectors, not just a pair).
- Forgetting to check the trivial "zero vector included" shortcut before doing full calculation.

**Key Takeaways:**
- Independent = only trivial solution ($c_i=0$) satisfies the linear combination equation.
- Determinant ≠ 0 (square case) ⟺ independent.
- Zero vector in the set ⟹ automatically dependent.
- More vectors than the dimension of the space ⟹ automatically dependent.

---

### 5. Determinants

**Concept in simple language:**
A **determinant** is a single number computed from a square matrix that tells you important things about it — like whether the matrix is invertible, and how much a transformation scales area/volume.

**How it works step by step:**

For a $2\times2$ matrix $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$:
$$\det(A) = ad - bc$$

For a $3\times3$ matrix, expand along any row/column using cofactors (see Cofactor section), or use the shortcut "diagonal rule":
$$\det = a(ei-fh) - b(di-fg) + c(dh-eg)$$
for $A = \begin{pmatrix} a&b&c \\ d&e&f \\ g&h&i \end{pmatrix}$

**Example:**
$A = \begin{pmatrix} 2 & 3 \\ 1 & 4 \end{pmatrix}$, $\det(A) = 2(4) - 3(1) = 8 - 3 = 5$.

**Key Takeaways:**
(covered together with properties below to avoid repetition)

---

### 6. Minors

**Concept in simple language:**
A **minor** of an element in a matrix is the determinant of the smaller matrix left after deleting that element's row and column.

**How it works step by step:**
For $A = \begin{pmatrix} a&b&c \\ d&e&f \\ g&h&i \end{pmatrix}$, the minor of element $a$ (row 1, col 1), denoted $M_{11}$, is found by deleting row 1 and column 1:
$$M_{11} = \det\begin{pmatrix} e & f \\ h & i \end{pmatrix} = ei - fh$$

**Example:** For $A = \begin{pmatrix} 1&2&3\\4&5&6\\7&8&9\end{pmatrix}$, minor of element in row 1, col 2 (value 2):
Delete row 1, col 2 → $\begin{pmatrix}4&6\\7&9\end{pmatrix}$ → $M_{12} = 4(9)-6(7) = 36-42 = -6$.

**Key Takeaways:**
- Minor = determinant of the submatrix after deleting the row and column of that element.
- Minors are the building blocks for cofactors and for calculating larger determinants.
- Only defined for square matrices (or square submatrices within a bigger matrix).

---

### 7. Determinant of a Square Matrix — Properties

**Important Properties of Determinants (very frequently tested in GATE):**

| Property | Statement |
|---|---|
| Row/Column swap | Swapping any two rows (or columns) flips the sign of the determinant. |
| Identical rows/columns | If two rows (or columns) are identical or proportional, $\det = 0$. |
| Row/column of zeros | If any row or column is entirely zero, $\det = 0$. |
| Scalar multiple of a row | If a row is multiplied by $k$, the determinant is multiplied by $k$ (NOT the whole matrix). |
| Scalar multiple of whole matrix | $\det(kA) = k^n \det(A)$ for an $n\times n$ matrix. |
| Transpose | $\det(A^T) = \det(A)$ |
| Product rule | $\det(AB) = \det(A)\cdot\det(B)$ |
| Inverse | $\det(A^{-1}) = \dfrac{1}{\det(A)}$ |
| Triangular matrix | $\det$ = product of diagonal elements (for upper/lower triangular or diagonal matrices). |
| Row operation (add multiple of one row to another) | Determinant is **unchanged**. |
| Determinant of Identity | $\det(I) = 1$ |
| Singular matrix | $\det(A) = 0 \iff A$ is singular (non-invertible). |

**Common mistakes:**
- Multiplying a whole matrix by $k$ but only multiplying determinant by $k$ (forgetting the power $n$): correct rule is $\det(kA) = k^n\det(A)$.
- Forgetting sign flip when swapping rows.
- Assuming $\det(A+B) = \det(A) + \det(B)$ — **this is FALSE** in general (classic GATE trap).

**Key Takeaways:**
- $\det(kA) = k^n \det(A)$, not $k \det(A)$ — a very common trap.
- $\det(AB) = \det(A)\det(B)$, but $\det(A+B) \ne \det(A)+\det(B)$ in general.
- Determinant = 0 means the matrix is singular (no inverse exists, rows/columns are dependent).
- Row swap flips sign; identical rows/columns make determinant zero.

---

### 8. Cofactor

**Concept in simple language:**
A **cofactor** is a minor with a sign attached, based on its position in the matrix (like a checkerboard pattern of + and −).

**Formula:**
$$C_{ij} = (-1)^{i+j} M_{ij}$$
where $M_{ij}$ is the minor of the element in row $i$, column $j$.

**Sign pattern (checkerboard):**
$$\begin{pmatrix} + & - & + \\ - & + & - \\ + & - & + \end{pmatrix}$$

**How to use cofactors — Cofactor Expansion (for computing determinant):**
$$\det(A) = \sum_{j} a_{ij} C_{ij} \quad \text{(expanding along row } i\text{)}$$

**Example:** For $A = \begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$, expanding along row 1:
$M_{11} = 5(9)-6(8) = -3$, so $C_{11} = +(-3) = -3$
$M_{12} = 4(9)-6(7) = -6$, so $C_{12} = -(-6) = 6$
$M_{13} = 4(8)-5(7) = -3$, so $C_{13} = +(-3) = -3$
$\det(A) = 1(-3) + 2(6) + 3(-3) = -3+12-9 = 0$

**Important use:** The matrix of cofactors, transposed, gives the **adjoint (adjugate)** of a matrix — used to find the inverse (see Inverse section).

**Common mistakes:**
- Forgetting the sign $(-1)^{i+j}$ — students often just use the minor directly.
- Miscounting rows/columns when deleting them for larger matrices.

**Key Takeaways:**
- Cofactor = minor × sign, where sign = $(-1)^{i+j}$.
- Used to expand determinants (cofactor expansion) and to build the adjoint matrix.
- Sign pattern alternates like a checkerboard starting with + at position (1,1).

---

### 9. Algebra of Matrices

**Concept in simple language:**
This refers to how matrices behave under basic operations: addition, subtraction, scalar multiplication, and matrix multiplication.

**Rules:**
- **Addition/Subtraction:** Only possible if matrices have the **same dimensions**; add/subtract corresponding elements.
- **Scalar multiplication:** Multiply every element by the scalar.
- **Matrix multiplication:** $A_{m\times n} \times B_{n\times p} = C_{m\times p}$ — number of **columns of A must equal rows of B**. Each element $c_{ij} = \sum_k a_{ik}b_{kj}$ (row of A dot column of B).

**Example:**
$A = \begin{pmatrix}1&2\\3&4\end{pmatrix}$, $B=\begin{pmatrix}5&6\\7&8\end{pmatrix}$
$AB = \begin{pmatrix}1(5)+2(7) & 1(6)+2(8) \\ 3(5)+4(7) & 3(6)+4(8)\end{pmatrix} = \begin{pmatrix}19&22\\43&50\end{pmatrix}$

**Important properties:**
- Matrix multiplication is **NOT commutative**: generally $AB \ne BA$ (even if both are defined).
- Matrix multiplication **IS associative**: $(AB)C = A(BC)$.
- Distributive: $A(B+C) = AB+AC$.
- $AB = 0$ does **NOT** imply $A=0$ or $B=0$ (unlike ordinary numbers) — another classic GATE trap.

**Common mistakes:**
- Assuming $AB=BA$ always — false in general.
- Trying to multiply matrices with mismatched dimensions.
- Assuming $AB=0 \Rightarrow A=0$ or $B=0$.

**Key Takeaways:**
- Matrix multiplication requires: (columns of first) = (rows of second).
- Multiplication is associative and distributive, but **not commutative**.
- $AB=0$ doesn't mean either matrix is zero — a favorite GATE trick.

---

### 10. Types of Matrix and Square Matrix

**Common Matrix Types:**

| Type | Definition |
|---|---|
| Square matrix | Rows = Columns ($n \times n$) |
| Rectangular matrix | Rows ≠ Columns |
| Row matrix | Only 1 row |
| Column matrix | Only 1 column |
| Zero (null) matrix | All elements are 0 |
| Diagonal matrix | Square matrix, all non-diagonal elements = 0 |
| Scalar matrix | Diagonal matrix where all diagonal elements are equal |
| Identity matrix ($I$) | Scalar matrix with diagonal elements = 1 |
| Upper triangular | All elements **below** the main diagonal are 0 |
| Lower triangular | All elements **above** the main diagonal are 0 |
| Symmetric matrix | $A = A^T$ (mirror image across diagonal) |
| Skew-symmetric matrix | $A = -A^T$ (diagonal elements must be 0) |
| Orthogonal matrix | $A^T A = I$, i.e., $A^{-1} = A^T$ |
| Idempotent matrix | $A^2 = A$ |
| Nilpotent matrix | $A^k = 0$ for some positive integer $k$ |
| Involutory matrix | $A^2 = I$ |
| Singular matrix | $\det(A) = 0$ |
| Non-singular matrix | $\det(A) \ne 0$ |

**Important properties:**
- Every square matrix can be written as sum of a symmetric and a skew-symmetric matrix: $A = \frac{1}{2}(A+A^T) + \frac{1}{2}(A-A^T)$.
- All diagonal elements of a skew-symmetric matrix are **always zero** (since $a_{ii} = -a_{ii}$ forces $a_{ii}=0$).

**Common mistakes:**
- Confusing "diagonal matrix" (only diagonal can be non-zero) with "triangular matrix" (one whole side can be non-zero).
- Forgetting skew-symmetric matrices must have zero diagonal.

**Key Takeaways:**
- Symmetric: $A=A^T$; Skew-symmetric: $A=-A^T$ (diagonal always 0).
- Orthogonal: $A^{-1}=A^T$.
- Any square matrix = symmetric part + skew-symmetric part.
- Singular ⟺ determinant zero ⟺ not invertible.

---

### 11. Properties of Matrix Addition

**Key properties (for matrices of the same size):**
1. **Commutative:** $A + B = B + A$
2. **Associative:** $(A+B)+C = A+(B+C)$
3. **Additive Identity:** $A + 0 = A$ (zero matrix)
4. **Additive Inverse:** $A + (-A) = 0$
5. **Closure:** Sum of two matrices of the same size is also a matrix of that size.

**Common mistakes:**
- Trying to add matrices of different sizes (undefined operation — always check dimensions first in MCQs).

**Key Takeaways:**
- Matrix addition behaves just like normal number addition: commutative and associative.
- Requires matrices to be of the **same dimensions**.
- Unlike multiplication, addition has no "order" issue.

---

### 12. Equality and Transpose of a Matrix

**Equality of matrices:**
Two matrices are equal **only if**:
1. They have the same dimensions, AND
2. All corresponding elements are equal.

**Transpose:**
The transpose of $A$, written $A^T$, is obtained by turning rows into columns (and columns into rows).

**Example:** $A = \begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}$ (2×3) → $A^T = \begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}$ (3×2)

**Properties of Transpose:**
| Rule | Statement |
|---|---|
| Double transpose | $(A^T)^T = A$ |
| Sum | $(A+B)^T = A^T + B^T$ |
| Scalar | $(kA)^T = kA^T$ |
| Product | $(AB)^T = B^T A^T$ (order reverses!) |
| Determinant | $\det(A^T) = \det(A)$ |

**Common mistakes:**
- Forgetting the **order reversal** in $(AB)^T = B^TA^T$ (NOT $A^TB^T$) — this is one of the most common GATE trick points.

**Key Takeaways:**
- Equality requires same size AND same corresponding elements.
- Transpose flips rows ↔ columns.
- $(AB)^T = B^TA^T$ — order reverses, a favorite trap.
- Symmetric matrices satisfy $A=A^T$ by definition using transpose.

---

### 13. Inverse of a Square Matrix (7 Theorems)

**Concept in simple language:**
The **inverse** of a matrix $A$, written $A^{-1}$, is the matrix that "undoes" $A$: $AA^{-1} = A^{-1}A = I$. Only **square, non-singular** ($\det \ne 0$) matrices have inverses.

**Formula:**
$$A^{-1} = \frac{1}{\det(A)} \cdot \text{adj}(A)$$
where $\text{adj}(A)$ (the adjoint/adjugate) is the transpose of the cofactor matrix.

**Key Theorems on Matrix Inverse (commonly tested set of 7):**

1. **Uniqueness:** If a matrix has an inverse, that inverse is unique.
2. **Existence condition:** $A^{-1}$ exists if and only if $\det(A) \ne 0$ (A is non-singular).
3. **Inverse of inverse:** $(A^{-1})^{-1} = A$
4. **Inverse of product:** $(AB)^{-1} = B^{-1}A^{-1}$ (order reverses, like transpose)
5. **Inverse of transpose:** $(A^T)^{-1} = (A^{-1})^T$
6. **Determinant of inverse:** $\det(A^{-1}) = \dfrac{1}{\det(A)}$
7. **Inverse of scalar multiple:** $(kA)^{-1} = \dfrac{1}{k}A^{-1}$ (for $k \ne 0$)

**Example:** $A = \begin{pmatrix}2&1\\1&1\end{pmatrix}$, $\det(A) = 2(1)-1(1) = 1$.
For a 2×2 matrix $\begin{pmatrix}a&b\\c&d\end{pmatrix}$, inverse shortcut:
$$A^{-1} = \frac{1}{\det(A)}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$$
So $A^{-1} = \frac{1}{1}\begin{pmatrix}1&-1\\-1&2\end{pmatrix} = \begin{pmatrix}1&-1\\-1&2\end{pmatrix}$

**Common mistakes:**
- Trying to find the inverse when $\det(A)=0$ — it simply doesn't exist.
- Forgetting order reversal: $(AB)^{-1} = B^{-1}A^{-1}$, not $A^{-1}B^{-1}$.
- Confusing adjoint (adj) with inverse — adjoint is only *part* of the inverse formula; you must still divide by determinant.

**Key Takeaways:**
- $A^{-1}$ exists **only if** $\det(A) \ne 0$.
- $A^{-1} = \text{adj}(A)/\det(A)$.
- Order reverses for inverse of a product, just like transpose.
- $2\times2$ shortcut: swap diagonal elements, negate off-diagonal, divide by determinant.

---

### 14. Matrix Inversion Method (for solving linear systems)

**Concept in simple language:**
Instead of solving equations one by one, write the system as $AX = B$, then solve for $X$ using: $X = A^{-1}B$ (provided $A^{-1}$ exists).

**How it works step by step:**
1. Write the system of equations in the form $AX = B$, where $A$ is the coefficient matrix, $X$ is the column of unknowns, $B$ is the column of constants.
2. Compute $A^{-1}$ (must have $\det(A) \ne 0$).
3. Multiply both sides by $A^{-1}$: $X = A^{-1}B$.

**Example:** Solve $2x + y = 5$, $x + y = 3$.
$A = \begin{pmatrix}2&1\\1&1\end{pmatrix}$, $B = \begin{pmatrix}5\\3\end{pmatrix}$. We found $A^{-1} = \begin{pmatrix}1&-1\\-1&2\end{pmatrix}$ above.
$X = A^{-1}B = \begin{pmatrix}1(5)+(-1)(3)\\-1(5)+2(3)\end{pmatrix} = \begin{pmatrix}2\\1\end{pmatrix}$
So $x=2, y=1$.

**Common mistakes:**
- Using this method when $\det(A) = 0$ — the system either has no solution or infinitely many, and matrix inversion won't help (must use rank-based methods instead).

**Key Takeaways:**
- Works only when $A$ is square and non-singular.
- $X = A^{-1}B$ gives the unique solution directly.
- Computationally expensive for large systems — Gaussian elimination is usually faster in practice, but GATE tests the *concept*, not efficiency.

---

### 15. Cramer's Rule

**Concept in simple language:**
Another way to solve $AX=B$ using determinants only, without computing the full inverse — replace one column of $A$ at a time with $B$ and take ratios of determinants.

**Formula:**
For a system with coefficient matrix $A$ (n×n, $\det(A)\ne 0$):
$$x_i = \frac{\det(A_i)}{\det(A)}$$
where $A_i$ is matrix $A$ with the $i$-th column replaced by $B$ (the constants column).

**Example:** Solve $2x+y=5$, $x+y=3$ using Cramer's Rule.
$\det(A) = \det\begin{pmatrix}2&1\\1&1\end{pmatrix} = 1$
$\det(A_x) = \det\begin{pmatrix}5&1\\3&1\end{pmatrix} = 5-3 = 2 \Rightarrow x = 2/1 = 2$
$\det(A_y) = \det\begin{pmatrix}2&5\\1&3\end{pmatrix} = 6-5 = 1 \Rightarrow y = 1/1 = 1$
(Matches the matrix inversion answer above — good consistency check!)

**Important conditions/exceptions:**
| Case | Meaning |
|---|---|
| $\det(A) \ne 0$ | Unique solution exists (formula works) |
| $\det(A) = 0$ and all $\det(A_i) = 0$ | Infinitely many solutions (Cramer's rule can't find them — use rank method) |
| $\det(A) = 0$ and at least one $\det(A_i) \ne 0$ | No solution exists |

**Common mistakes:**
- Applying Cramer's rule when $\det(A)=0$ — the formula breaks down (division by zero); GATE loves testing this edge case conceptually.
- Mixing up which column to replace.

**Key Takeaways:**
- $x_i = \det(A_i)/\det(A)$ — replace column $i$ with $B$.
- Only works cleanly when $\det(A) \ne 0$.
- When $\det(A)=0$: check $\det(A_i)$ to distinguish "no solution" vs "infinite solutions."
- Very useful for quick 2×2 or 3×3 systems in exams.

---

### 16. Eigenvalues and Eigenvectors (Relations, Properties)

**Concept in simple language:**
An **eigenvector** of a matrix $A$ is a special non-zero vector that, when transformed by $A$, doesn't change direction — it only gets stretched or shrunk. The amount of stretching is the **eigenvalue**.

**How it works step by step:**
The defining equation:
$$Av = \lambda v$$
where $v$ is the eigenvector (non-zero), and $\lambda$ (lambda) is the eigenvalue (a scalar).

To find eigenvalues, solve the **characteristic equation**:
$$\det(A - \lambda I) = 0$$

Once you have $\lambda$, plug it back into $(A-\lambda I)v = 0$ and solve for $v$ (the eigenvector).

**Example:** $A = \begin{pmatrix}2&0\\0&3\end{pmatrix}$
$\det(A-\lambda I) = \det\begin{pmatrix}2-\lambda&0\\0&3-\lambda\end{pmatrix} = (2-\lambda)(3-\lambda) = 0$
So $\lambda = 2$ or $\lambda = 3$.
For $\lambda=2$: $(A-2I)v=0 \Rightarrow \begin{pmatrix}0&0\\0&1\end{pmatrix}v=0 \Rightarrow v = (1,0)$ (any scalar multiple).

**Important Properties (heavily tested in GATE):**

| Property | Statement |
|---|---|
| Sum of eigenvalues | = Trace of $A$ (sum of diagonal elements) |
| Product of eigenvalues | = $\det(A)$ |
| Eigenvalues of triangular/diagonal matrix | = the diagonal elements themselves |
| Eigenvalues of $A^{-1}$ | = $1/\lambda$ (reciprocal of eigenvalues of A) |
| Eigenvalues of $A^k$ | = $\lambda^k$ |
| Eigenvalues of $A^T$ | Same as eigenvalues of $A$ |
| Eigenvalues of $kA$ | = $k\lambda$ |
| Symmetric matrix | Eigenvalues are always **real** |
| Skew-symmetric matrix | Eigenvalues are either 0 or purely **imaginary** |
| Orthogonal matrix | Eigenvalues have absolute value 1 |
| Singular matrix | At least one eigenvalue = 0 |
| Number of eigenvalues | An $n\times n$ matrix has exactly $n$ eigenvalues (counting multiplicity, possibly complex/repeated) |

**Common mistakes:**
- Forgetting eigenvalues can repeat or be complex.
- Confusing "eigenvalues of $A^{-1}$ are $1/\lambda$" with some other power rule.
- Forgetting: eigenvectors are only defined up to a scalar multiple (not unique in magnitude).
- Assuming eigenvectors for different eigenvalues are always equal — they are generally **different directions**.

**Key Takeaways:**
- $Av = \lambda v$; solve $\det(A-\lambda I)=0$ to get eigenvalues.
- Sum of eigenvalues = trace; product of eigenvalues = determinant. (Very frequently used shortcut in GATE — often you don't need to fully solve the characteristic equation!)
- Diagonal/triangular matrix ⟹ eigenvalues = diagonal entries directly.
- Symmetric ⟹ real eigenvalues; singular ⟹ at least one eigenvalue is 0.

---

### 17. LU Decomposition Method

**Concept in simple language:**
**LU decomposition** breaks a matrix $A$ into the product of a **Lower triangular matrix** $L$ and an **Upper triangular matrix** $U$: $A = LU$. This makes solving $AX=B$ faster because triangular systems are easy to solve (no need for full inversion).

**How it works step by step:**
1. Use Gaussian elimination (row reduction) on $A$ to convert it into upper triangular form $U$, keeping track of the multipliers used to eliminate entries below the diagonal.
2. These multipliers (with sign flipped) form the lower triangular matrix $L$ (with 1's on its diagonal).
3. Now $A = LU$.
4. To solve $AX=B$: first solve $LY=B$ for $Y$ (easy — forward substitution), then solve $UX=Y$ for $X$ (easy — backward substitution).

**Example:** $A = \begin{pmatrix}4&3\\6&3\end{pmatrix}$
- Eliminate below the pivot (4): multiplier $= 6/4 = 1.5$. Subtract $1.5\times$row1 from row2: $\begin{pmatrix}4&3\\0&-1.5\end{pmatrix} = U$
- $L = \begin{pmatrix}1&0\\1.5&1\end{pmatrix}$ (1's on diagonal, multiplier below)
- Check: $LU = \begin{pmatrix}1&0\\1.5&1\end{pmatrix}\begin{pmatrix}4&3\\0&-1.5\end{pmatrix} = \begin{pmatrix}4&3\\6&3\end{pmatrix} = A$ ✅

**Important properties:**
- $\det(A) = \det(L)\times\det(U)$. Since $L$ has all diagonal 1's, $\det(L)=1$, so $\det(A) = \det(U) = $ product of pivots (diagonal of U).
- LU decomposition is **not always possible without row swaps** — if a zero pivot is encountered, you may need **partial pivoting** (swapping rows), leading to a $PA=LU$ form.
- Useful for solving multiple systems $AX=B_1, AX=B_2,\dots$ efficiently, since $L,U$ are computed only once.

**Common mistakes:**
- Forgetting $L$ has 1's on the diagonal by convention.
- Forgetting that decomposition may need row swaps (pivoting) for some matrices.
- Assuming any matrix always has a unique/simple LU decomposition (it doesn't if a leading pivot is 0).

**Key Takeaways:**
- $A = LU$: L is lower triangular (diagonal 1's), U is upper triangular (from Gaussian elimination).
- $\det(A)$ = product of the diagonal entries of $U$.
- Solve via 2 easy triangular steps: $LY=B$, then $UX=Y$.
- Row swaps may be needed → $PA=LU$ form.

---

## PART 3: Connecting the Concepts (Mental Map)

Here's how everything links together — think of it as **one connected story**, not isolated facts:

```
VECTOR SPACES (the playground)
   └── SUBSPACES (smaller playgrounds inside)
          └── SPANNING SET (what you can build using given vectors)
                 └── LINEAR INDEPENDENCE (no redundant vectors)
                        └── BASIS = Spanning Set + Linear Independence
                               (this connects to matrix rank & solving systems)

MATRICES (the "machine" that operates on vectors)
   ├── Types of Matrices (symmetric, orthogonal, triangular, etc.)
   ├── Algebra of Matrices (+, -, ×, rules)
   ├── Transpose & Equality
   │
   ├── DETERMINANT (a single number describing the matrix)
   │      ├── Minors → Cofactors → Adjoint
   │      ├── Properties (swap, scaling, triangular shortcut)
   │      └── det = 0  ⟺  matrix is SINGULAR ⟺ rows/cols are LINEARLY DEPENDENT
   │                                            ⟺ NOT SPANNING full space
   │                                            ⟺ NO unique solution to AX=B
   │
   ├── INVERSE (undo operation) — exists only if det ≠ 0
   │      ├── Used in: Matrix Inversion Method (solve AX=B directly)
   │      └── Cramer's Rule (solve AX=B using only determinants, same underlying idea)
   │
   ├── EIGENVALUES & EIGENVECTORS (special directions of a matrix)
   │      ├── Found using determinant: det(A−λI)=0
   │      ├── Connects to: trace (sum), determinant (product)
   │      └── det(A)=0 ⟺ 0 is an eigenvalue (same "singular" story again!)
   │
   └── LU DECOMPOSITION (practical way to solve AX=B without full inverse)
          └── det(A) = product of U's diagonal (again ties back to determinant!)
```

**The single biggest unifying idea:**
**$\det(A) = 0$** is the "red flag" that connects almost everything: it means the matrix is singular, its rows/columns are linearly dependent, it has no inverse, it doesn't span the full space, and it has at least one zero eigenvalue. Once you internalize this one fact, dozens of GATE questions become instantly solvable by inspection.

---

## PART 4: GATE Perspective

**Most frequently asked concepts:**
- Eigenvalues & Eigenvectors (very high frequency — almost every year)
- Determinant properties (rank/trace/eigenvalue shortcuts)
- Rank-related conceptual questions (tied to linear independence & subspaces)
- Matrix inverse / Cramer's rule for small systems

**Easy concepts (quick marks):**
- Types of matrices (symmetric, orthogonal, etc.)
- Basic determinant calculation (2×2, 3×3)
- Matrix addition/multiplication basics

**Confusing concepts (spend extra time here):**
- Subspaces (union vs intersection trap)
- Linear independence for 3+ vectors
- LU decomposition with pivoting
- Distinguishing "no solution" vs "infinite solutions" cases in Cramer's Rule

**Concepts that usually appear as NUMERICAL questions:**
- Computing eigenvalues/eigenvectors of a given matrix
- Finding determinant/inverse of a 3×3 matrix
- Solving a system using Cramer's rule or matrix inversion
- LU decomposition numeric problems

**Concepts that usually appear as CONCEPTUAL MCQs:**
- Properties of determinants (true/false type)
- Subspace identification
- Linear independence / spanning set reasoning
- Properties of symmetric/orthogonal/skew-symmetric matrices

**Concepts commonly used to create tricky questions:**
- $\det(kA) = k^n\det(A)$ (students forget the power)
- $(AB)^T = B^TA^T$ and $(AB)^{-1}=B^{-1}A^{-1}$ (order reversal)
- $AB=0$ doesn't imply $A=0$ or $B=0$
- Union of subspaces is not a subspace
- Sum/product of eigenvalues (trace/determinant) shortcuts to avoid full computation

**Most important formulas to remember:**
1. $\det(A) = ad-bc$ (2×2) and cofactor expansion (n×n)
2. $\det(kA)=k^n\det(A)$
3. $A^{-1} = \text{adj}(A)/\det(A)$
4. $x_i = \det(A_i)/\det(A)$ (Cramer's Rule)
5. $\det(A-\lambda I)=0$ (eigenvalues)
6. Sum of eigenvalues = trace; Product of eigenvalues = $\det(A)$
7. $(AB)^{-1}=B^{-1}A^{-1}$, $(AB)^T = B^TA^T$

---

## PART 5: Memory Tricks

- **"SPAN before BASIS"** — remember: Span = covers everything (redundancy OK); Basis = Span + Independent (no redundancy). *Basis is the "clean" spanning set.*

- **Sign pattern for cofactors** — remember it like a chessboard starting with **+** at the top-left corner:
  ```
  + - +
  - + -
  + - +
  ```

- **"Order Reverses for Outies"** — Both **T**ranspose and **Inverse** of a product reverse the order: $(AB)^T=B^TA^T$, $(AB)^{-1}=B^{-1}A^{-1}$. Think: "when you undo/flip a chain, you undo it backward" — like taking off socks and shoes: shoes off first, then socks (reverse order of putting them on).

- **det(kA) = k^n·det(A)** — remember "n" for "number of rows," because scaling affects *every row*, and there are $n$ rows, so the scale factor gets multiplied $n$ times.

- **Eigen shortcut** — "**S**um is **T**race, **P**roduct is **D**eterminant" → S-T, P-D → easy to recall as "STPD."

- **Singular matrix = "S" for Sad** — Singular ⟹ Sad matrix: no inverse, dependent rows, zero eigenvalue, doesn't span full space. One "S" word connects to a cascade of "no/zero" properties.

- **Skew-symmetric diagonal = 0** — remember "skew" sounds like "screw," and a skew-symmetric matrix's diagonal gets "screwed down to zero."

- **LU Decomposition** — "**L**ower **U**pper, **L** has ones, **U** holds the pivots" — L always has 1's on the diagonal; U carries the actual pivot values (and hence the determinant).

---

## PART 6: ONE-PAGE REVISION SHEET

**Vector Space:** Set closed under vector addition & scalar multiplication, satisfying 10 axioms; must contain zero vector.

**Subspace Test:** Contains 0; closed under addition; closed under scalar multiplication. Union of subspaces ✗ (not a subspace); Intersection ✓.

**Span:** Set of all linear combinations of given vectors. Need ≥ n vectors to span $\mathbb{R}^n$.

**Linear Independence:** Only trivial solution to $c_1v_1+\dots+c_nv_n=0$. Test: $\det \ne 0$ (square) or rank = number of vectors. Zero vector in set ⟹ dependent. More vectors than dimension ⟹ dependent.

**Basis = Spanning Set + Linearly Independent.**

**Determinant (2×2):** $ad-bc$. **Cofactor:** $C_{ij}=(-1)^{i+j}M_{ij}$ (minor with sign, checkerboard starting +).

**Determinant Properties:**
| Rule | Formula |
|---|---|
| Row swap | sign flips |
| Row of zeros / identical rows | det = 0 |
| Scale one row by k | det × k |
| Scale whole matrix (n×n) | $\det(kA)=k^n\det(A)$ |
| Transpose | $\det(A^T)=\det(A)$ |
| Product | $\det(AB)=\det(A)\det(B)$ |
| Inverse | $\det(A^{-1})=1/\det(A)$ |
| Triangular/diagonal | product of diagonal |
| $\det(A+B)$ | **≠** $\det A+\det B$ (trap!) |

**Matrix Types:** Symmetric $A=A^T$; Skew-symmetric $A=-A^T$ (diagonal=0); Orthogonal $A^{-1}=A^T$; Idempotent $A^2=A$; Nilpotent $A^k=0$; Involutory $A^2=I$; Singular $\det=0$.

**Matrix Algebra Traps:** $AB\ne BA$ generally; $AB=0$ does NOT imply $A=0$ or $B=0$; multiplication needs (cols of A)=(rows of B).

**Transpose:** $(A^T)^T=A$; $(A+B)^T=A^T+B^T$; $(AB)^T=B^TA^T$ (order reverses!).

**Inverse (7 rules):** exists iff $\det\ne0$; unique; $(A^{-1})^{-1}=A$; $(AB)^{-1}=B^{-1}A^{-1}$ (order reverses); $(A^T)^{-1}=(A^{-1})^T$; $\det(A^{-1})=1/\det A$; $(kA)^{-1}=A^{-1}/k$.
Formula: $A^{-1}=\text{adj}(A)/\det(A)$. 2×2 shortcut: swap diagonal, negate off-diagonal, ÷ det.

**Matrix Inversion Method:** $AX=B \Rightarrow X=A^{-1}B$ (needs $\det A \ne 0$).

**Cramer's Rule:** $x_i = \det(A_i)/\det(A)$ (replace column i with B). If $\det A=0$: check $\det(A_i)$ — all zero ⟹ infinite solutions; any nonzero ⟹ no solution.

**Eigenvalues/Eigenvectors:** $Av=\lambda v$; solve $\det(A-\lambda I)=0$.
- Sum of eigenvalues = trace(A). Product of eigenvalues = det(A).
- Diagonal/triangular matrix: eigenvalues = diagonal entries.
- $A^{-1}$: eigenvalues $1/\lambda$. $A^k$: eigenvalues $\lambda^k$. $A^T$: same as A. $kA$: eigenvalues $k\lambda$.
- Symmetric ⟹ real eigenvalues. Skew-symmetric ⟹ 0 or purely imaginary. Orthogonal ⟹ |eigenvalue|=1. Singular ⟹ 0 is an eigenvalue.

**LU Decomposition:** $A=LU$ (L: lower triangular, diagonal=1; U: upper triangular, from Gaussian elimination). Solve via $LY=B$ then $UX=Y$. $\det(A)$ = product of U's diagonal. May need row swaps → $PA=LU$.

**THE ONE BIG CONNECTOR:** $\det(A)=0$ ⟺ singular ⟺ no inverse ⟺ rows/cols linearly dependent ⟺ doesn't span full space ⟺ 0 is an eigenvalue ⟺ no unique solution to $AX=B$.

**Top traps to remember:** $\det(kA)=k^n\det A$ (not $k\det A$) • $(AB)^T=B^TA^T$ and $(AB)^{-1}=B^{-1}A^{-1}$ (order reverses) • $\det(A+B)\ne\det A+\det B$ • $AB=0 \not\Rightarrow A=0$ or $B=0$ • Union of subspaces is not a subspace • Skew-symmetric diagonal is always 0.