# CALCULUS — Complete GATE Notes

---

## PART 1: The Big Picture

**What is Calculus?**

Calculus is the branch of mathematics that studies **change** and **accumulation**.

- When something is *changing* (like the speed of a car, or how fast memory usage grows in a program), we use **Differentiation** to measure the rate of change.
- When we want to *add up* infinitely many tiny pieces (like the total area under a curve, or total work done), we use **Integration**.

Think of it like this: if algebra tells you "where a car is," calculus tells you "how fast the car is going" (differentiation) and "how far the car has travelled" (integration).

**Why does Calculus exist? What problem does it solve?**

Before calculus, mathematicians could only handle things that stayed constant or changed in simple straight-line ways. But most real things — growth of populations, motion of planets, curves of a bridge, the shape of an optimal algorithm's cost curve — change in a non-uniform way. Calculus was invented (by Newton and Leibniz) to handle exactly this: **quantities that change continuously**.

**Where is it used in Computer Science?**

Even though CS looks discrete (0s and 1s), calculus quietly powers many core areas:

| Area | How Calculus is used |
|---|---|
| Machine Learning / AI | Gradient descent uses derivatives to minimize error functions |
| Computer Graphics | Curves, surfaces, animations use derivatives and integrals |
| Algorithm Analysis | Growth rates, limits used to compare complexities |
| Signal Processing | Fourier series/transforms (built from calculus) analyze signals |
| Physics simulations / Robotics | Motion, forces use derivatives and integrals |
| Optimization problems | Maxima/minima techniques from calculus |

**Why does GATE ask questions from Calculus?**

GATE (CS/IT) treats Engineering Mathematics as a foundational skill — it checks whether you can think logically about continuous change, not just discrete structures. Typically **6–13% of the GATE CS paper** comes from Engineering Mathematics, and Calculus is one of its biggest chunks. Questions test both **conceptual understanding** (is a function continuous? differentiable?) and **numerical computation** (evaluate a limit, integral, or maxima).

---

## PART 2: Teaching Every Subtopic


### 2.1 Functions of a Single Variable — Limits (with L'Hospital's Rule)

**Concept in simple language:**

A **function** is just a machine: you put in a number (input, called *x*), and it gives out another number (output, called *f(x)*).

A **limit** answers the question: *"As x gets closer and closer to some value 'a', what value does f(x) get closer and closer to?"*

Important: the limit does **not** care what happens exactly AT x = a. It only cares what happens **near** a. This is why limits can exist even if the function is undefined at that exact point.

**Notation:** 
$$\lim_{x \to a} f(x) = L$$
means: as x approaches a (from both sides), f(x) approaches L.

**How it works, step by step:**

1. Try direct substitution: plug x = a into f(x).
2. If you get a proper number → that's the limit (for well-behaved/continuous functions).
3. If you get an **indeterminate form** like 0/0, ∞/∞, ∞−∞, 0×∞, 1^∞, 0^0, ∞^0 → you cannot conclude the limit is undefined. You must simplify further (factoring, rationalizing, or L'Hospital's Rule).
4. If you get a number/0 (like 5/0) → the limit does not exist (it goes to +∞ or −∞, or is undefined depending on direction).

**Example (numerical):**

Find $\lim_{x \to 2} \dfrac{x^2 - 4}{x - 2}$

- Direct substitution gives 0/0 (indeterminate).
- Factor: $\dfrac{(x-2)(x+2)}{x-2} = x + 2$ (for x ≠ 2)
- Now substitute: $2 + 2 = 4$
- Answer: **4**

**L'Hospital's Rule:**

Used only when the limit is in the form **0/0** or **∞/∞**.

$$\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}$$

- f'(x), g'(x) = derivatives of numerator and denominator (taken **separately**, this is NOT the quotient rule).
- If after differentiating once you still get 0/0 or ∞/∞, apply L'Hospital again.
- Keep applying until the indeterminate form disappears.

**Example:**

$\lim_{x \to 0} \dfrac{\sin x}{x}$ → gives 0/0 at x=0.

Apply L'Hospital: differentiate top and bottom separately → $\dfrac{\cos x}{1}$

Now substitute x = 0 → $\cos(0) = 1$

Answer: **1** (this is a very famous standard limit — memorize it directly too)

**Important properties, rules, and assumptions:**

- L'Hospital's Rule works **only** for 0/0 or ∞/∞ forms. Using it elsewhere gives a wrong answer.
- Other indeterminate forms (∞−∞, 0×∞, 1^∞, 0^0, ∞^0) must first be **converted** into 0/0 or ∞/∞ form (using algebra, taking logs, etc.) before applying L'Hospital.
- f and g must be differentiable near a (except possibly at a itself).
- Standard limits worth memorizing:

| Limit | Value |
|---|---|
| $\lim_{x\to0} \frac{\sin x}{x}$ | 1 |
| $\lim_{x\to0} \frac{\tan x}{x}$ | 1 |
| $\lim_{x\to0} \frac{1-\cos x}{x^2}$ | 1/2 |
| $\lim_{x\to0} \frac{e^x - 1}{x}$ | 1 |
| $\lim_{x\to0} \frac{\ln(1+x)}{x}$ | 1 |
| $\lim_{x\to\infty} (1+\frac{1}{x})^x$ | e |
| $\lim_{x\to0} (1+x)^{1/x}$ | e |

**Common mistakes / misconceptions:**

- Applying L'Hospital's Rule blindly without checking it's actually 0/0 or ∞/∞ (huge source of wrong answers).
- Differentiating the whole fraction as one expression (using quotient rule) instead of differentiating numerator and denominator **separately**.
- Forgetting to re-check the form after each application — sometimes you need to apply it 2 or 3 times.
- Confusing "limit doesn't exist" with "limit is 0" — these are different things.
- Forgetting that left-hand limit and right-hand limit must **both** be equal (and equal to f(a) for continuity, discussed next) for the limit to exist at a point.

**Key Takeaways:**

- A limit describes behaviour *near* a point, not necessarily *at* it.
- Indeterminate forms (0/0, ∞/∞, etc.) require simplification — direct substitution fails.
- L'Hospital's Rule differentiates numerator and denominator separately — only for 0/0 or ∞/∞.
- Memorize the standard limits table — GATE loves testing these directly or disguised inside bigger expressions.
- Always check left-hand limit = right-hand limit when a function has a "break point" (like |x|, piecewise functions).


### 2.2 Continuity and Discontinuity

**Prerequisite:** You must understand **limits** (previous section) before this.

**Concept in simple language:**

A function is **continuous** at a point if you can draw its graph through that point **without lifting your pen**. No jumps, no holes, no breaks.

**Formal definition:** f(x) is continuous at x = a if all three conditions hold:

1. f(a) is defined (the function actually has a value at a).
2. $\lim_{x \to a} f(x)$ exists (left-hand limit = right-hand limit).
3. $\lim_{x \to a} f(x) = f(a)$ (the limit equals the actual function value).

If **any one** of these fails, the function is **discontinuous** at that point.

**How to check step-by-step:**

1. Compute Left Hand Limit (LHL): $\lim_{x \to a^-} f(x)$
2. Compute Right Hand Limit (RHL): $\lim_{x \to a^+} f(x)$
3. Compute f(a) directly from the function definition.
4. Compare: if LHL = RHL = f(a) → continuous. Otherwise → discontinuous.

**Example:**

$$f(x) = \begin{cases} x^2 & x < 1 \\ 3 & x = 1 \\ 2x+1 & x > 1 \end{cases}$$

- LHL at x=1: $\lim_{x\to1^-} x^2 = 1$
- RHL at x=1: $\lim_{x\to1^+} (2x+1) = 3$
- f(1) = 3 (given)

LHL (1) ≠ RHL (3) → limit doesn't exist → **discontinuous at x = 1** (even though f(1) matches RHL, the limit itself must exist first).

**Types of Discontinuity — Comparison Table:**

| Type | What happens | Example |
|---|---|---|
| **Removable Discontinuity** | LHL = RHL but ≠ f(a), or f(a) undefined | $f(x)=\frac{x^2-4}{x-2}$ at x=2 (hole in graph) |
| **Jump Discontinuity** | LHL ≠ RHL (both exist but different) | Step/piecewise functions like floor function |
| **Infinite Discontinuity** | LHL or RHL → ±∞ | $f(x) = \frac{1}{x}$ at x=0 |
| **Oscillating Discontinuity** | Function oscillates infinitely, limit doesn't settle | $f(x)=\sin(1/x)$ at x=0 |

**Important properties:**

- Every **differentiable** function is continuous, but not every continuous function is differentiable (see next section — e.g., |x| at x=0).
- Polynomials, exponential, sine, cosine functions are continuous everywhere on their domain.
- Sum, difference, product, and quotient (denominator ≠ 0) of continuous functions are continuous.
- A function continuous on a **closed interval [a,b]** has special guaranteed properties (used in Mean Value Theorems later): it attains a maximum and minimum value (Extreme Value Theorem), and it takes every value between f(a) and f(b) (Intermediate Value Theorem).

**Common mistakes / misconceptions:**

- Assuming a function is continuous just because it "looks smooth" without checking the three-part definition at suspicious points (piecewise breakpoints, denominators becoming zero, etc.).
- Forgetting to check continuity separately from differentiability — students often skip straight to derivatives without confirming continuity first.
- Ignoring domain restrictions (e.g., $\sqrt{x}$ is not defined, hence not continuous, for x < 0 — this isn't a "discontinuity," it's simply outside the domain).
- Removable discontinuity confusion: thinking a hole means the limit doesn't exist — actually the limit DOES exist there, just doesn't match f(a).

**Key Takeaways:**

- Continuity needs three things to match: LHL, RHL, and f(a).
- Discontinuities come in 4 flavors: removable, jump, infinite, oscillating — know to identify each from a graph or formula.
- Differentiability implies continuity, but the reverse is not true.
- Always check piecewise function breakpoints carefully — that's where GATE tests this topic.


### 2.3 Differentiability

**Prerequisite:** Continuity (previous section).

**Concept in simple language:**

Differentiability means: **does the function have a well-defined, unique slope (tangent line) at that point?**

Even if a graph has no "break" (i.e., it's continuous), it can still have a **sharp corner** or **cusp** — and at a sharp corner, the slope is ambiguous (different from the left vs from the right). At such points, the function is continuous but **not differentiable**.

**Formal definition:**

f(x) is differentiable at x = a if:

$$f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$$

exists (i.e., is a finite, single number).

This is equivalent to saying: Left Hand Derivative (LHD) = Right Hand Derivative (RHD).

$$\text{LHD} = \lim_{h \to 0^-} \frac{f(a+h)-f(a)}{h}, \quad \text{RHD} = \lim_{h \to 0^+} \frac{f(a+h)-f(a)}{h}$$

**How to check step-by-step:**

1. First confirm the function is continuous at that point (necessary but not sufficient).
2. Compute LHD and RHD using the limit definition above.
3. If LHD = RHD → differentiable, and that common value is f'(a).
4. If LHD ≠ RHD → not differentiable (a "corner" exists).

**Example:**

Check differentiability of f(x) = |x| at x = 0.

- Continuity: f(0) = 0, LHL = RHL = 0 → continuous. ✓
- LHD = $\lim_{h\to0^-} \frac{|0+h|-0}{h} = \lim_{h\to0^-}\frac{-h}{h} = -1$
- RHD = $\lim_{h\to0^+} \frac{|0+h|-0}{h} = \lim_{h\to0^+}\frac{h}{h} = 1$

LHD (−1) ≠ RHD (1) → **f(x) = |x| is continuous but NOT differentiable at x = 0.** (Classic GATE example — the graph has a sharp "V" corner there.)

**Important properties, rules, exceptions:**

- **Differentiability ⟹ Continuity** (always true).
- **Continuity ⟹ Differentiability** (FALSE in general — this is the most tested fact).
- A function can be continuous everywhere but differentiable nowhere (advanced pathological case — rarely needed for GATE, but good to know exists, e.g. Weierstrass function).
- Sharp corners, cusps, and vertical tangents are the usual culprits for non-differentiability at an otherwise continuous point.
- Sum, difference, product, quotient (denominator ≠ 0), and composition of differentiable functions are differentiable.

**Common mistakes / misconceptions:**

- Assuming "continuous" automatically means "differentiable" — this is the single most common GATE trap.
- Forgetting to check continuity BEFORE checking differentiability (differentiability check is meaningless if the function isn't even continuous there).
- Sign errors while computing LHD (many students forget that for x<0, |x| = −x).
- Confusing "derivative doesn't exist" with "derivative equals zero" — these are very different.

**Key Takeaways:**

- Differentiability = LHD equals RHD (unique tangent slope exists).
- Every differentiable function is continuous, but NOT every continuous function is differentiable.
- Sharp corners (like |x|) are classic non-differentiable-but-continuous points — a favorite GATE trap.
- Always test continuity first, then differentiability, in that order.


### 2.4 Mean Value Theorems (Rolle's, Lagrange's, Cauchy's, Taylor's)

**Prerequisite:** Continuity and Differentiability.

**Concept in simple language:**

These theorems all answer variations of the same question: *"If a function behaves nicely (continuous + differentiable) over an interval, can we guarantee that SOME point inside that interval has a special property related to its slope?"*

Think of driving a car: if your average speed over a trip was 60 km/h, then at SOME moment during the trip your speedometer must have read exactly 60 km/h. Mean Value Theorems are the mathematical proof of this intuitive idea.

---

**(a) Rolle's Theorem**

**Conditions (all 3 required):**
1. f(x) is continuous on closed interval [a, b]
2. f(x) is differentiable on open interval (a, b)
3. f(a) = f(b) (equal endpoint values)

**Conclusion:** There exists at least one point c ∈ (a, b) such that **f'(c) = 0**.

**Intuition:** If a function starts and ends at the same height, somewhere in between it must have a peak or valley (a flat point, slope 0).

**Example:** f(x) = x² − 4x + 3 on [1, 3]. f(1) = 0, f(3) = 0 → equal. f'(x) = 2x − 4 = 0 → x = 2. Check: c = 2 lies in (1,3). ✓ Verified.

---

**(b) Lagrange's Mean Value Theorem (LMVT)**

**Conditions (only 2 required):**
1. f(x) is continuous on [a, b]
2. f(x) is differentiable on (a, b)

(Note: f(a) = f(b) is **NOT** required here — this is the generalization of Rolle's theorem.)

**Conclusion:** There exists at least one point c ∈ (a, b) such that:

$$f'(c) = \frac{f(b) - f(a)}{b - a}$$

**Intuition:** The instantaneous slope at some point c equals the average slope over the whole interval (this is the "car speedometer" example).

**Example:** f(x) = x² on [1, 3]. Average slope = $\frac{f(3)-f(1)}{3-1} = \frac{9-1}{2} = 4$. f'(x) = 2x. Set 2c = 4 → c = 2, which lies in (1,3). ✓

Note: Rolle's Theorem is just LMVT with f(a) = f(b), which makes the right side 0.

---

**(c) Cauchy's Mean Value Theorem (CMVT)**

**Conditions:**
1. f(x) and g(x) both continuous on [a,b]
2. f(x) and g(x) both differentiable on (a,b)
3. g'(x) ≠ 0 for all x in (a,b)

**Conclusion:** There exists c ∈ (a,b) such that:

$$\frac{f'(c)}{g'(c)} = \frac{f(b)-f(a)}{g(b)-g(a)}$$

**Intuition:** This is LMVT extended to compare **two** functions' rates of change over the same interval, instead of just one function against a straight line. If g(x) = x, CMVT reduces exactly to LMVT.

---

**(d) Taylor's Theorem**

**Concept:** Taylor's theorem says any sufficiently smooth (differentiable enough times) function can be approximated near a point 'a' using a polynomial built from its derivatives at that point, **plus a remainder term** for the error.

$$f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)}{2!}(x-a)^2 + \cdots + \frac{f^{(n)}(a)}{n!}(x-a)^n + R_n$$

- $R_n$ = remainder (error term) — tells you how good the approximation is.
- This is the theoretical foundation for **Taylor Series** (covered fully in section 2.9).
- Taylor's theorem with n=0 term only reduces essentially to LMVT's structure.

**Comparison Table of all Mean Value Theorems:**

| Theorem | Conditions | Conclusion | Special case of |
|---|---|---|---|
| Rolle's | Continuous [a,b], Differentiable (a,b), f(a)=f(b) | ∃c: f'(c) = 0 | — |
| Lagrange's (LMVT) | Continuous [a,b], Differentiable (a,b) | ∃c: f'(c) = [f(b)−f(a)]/(b−a) | Generalizes Rolle's |
| Cauchy's (CMVT) | Continuous & differentiable for f, g; g'≠0 | ∃c: f'(c)/g'(c) = [f(b)−f(a)]/[g(b)−g(a)] | Generalizes LMVT (set g(x)=x) |
| Taylor's | f differentiable (n+1) times | Polynomial approx. + remainder | Generalizes LMVT (n=0 case) |

**Important properties/assumptions:**

- The point 'c' is guaranteed to **exist**, but the theorem does NOT tell you how to find it exactly beyond solving the resulting equation — and there might be more than one valid c.
- All these theorems require the conditions to be checked strictly — if even one fails, the conclusion may not hold (though it still *might* hold by coincidence).
- Open vs closed interval matters: differentiability is required only on the **open** interval (a,b), continuity on the **closed** interval [a,b].

**Common mistakes / misconceptions:**

- Forgetting to check f(a) = f(b) before applying Rolle's Theorem specifically (using Rolle's theorem when it's actually a LMVT situation).
- Not verifying differentiability throughout the open interval (e.g., a function with a corner inside (a,b) breaks the theorem).
- Assuming c is unique — there can be multiple valid values of c; GATE sometimes asks "how many values of c satisfy..." which requires solving the derivative equation fully.
- Mixing up which interval endpoint values go in the numerator/denominator of the LMVT formula.

**Key Takeaways:**

- Rolle's needs f(a)=f(b); LMVT does not.
- LMVT connects average rate of change to instantaneous rate of change at some point c.
- CMVT compares two functions using a ratio of derivatives.
- Taylor's Theorem generalizes all of these into a full polynomial approximation with an error term.
- Always verify ALL stated conditions before applying any of these theorems — GATE often tests exactly this.


### 2.5 Functions of Two Variables

**Concept in simple language:**

So far, every function had ONE input (x) and one output. A **function of two variables**, written f(x, y), takes **two** inputs and gives one output: z = f(x, y).

Imagine a mountain range: x and y are your position (like longitude and latitude on a map), and z = f(x,y) is the **height** of the mountain at that position. Now instead of a 2D curve, you get a 3D **surface**.

**Why it matters:** Many real quantities depend on more than one factor — e.g., the time a program takes might depend on both input size AND number of threads. Functions of two variables let us model such situations.

**Domain and Range:**

- **Domain**: the set of all valid (x, y) pairs you're allowed to plug in.
- **Range**: the set of all possible output z values.

**Example:** f(x, y) = √(1 − x² − y²)

- Domain: all (x,y) such that 1 − x² − y² ≥ 0, i.e., x² + y² ≤ 1 (inside/on the unit circle).
- This represents the upper half of a sphere of radius 1.

**Level Curves:** For a fixed value of z = k, the set of (x,y) satisfying f(x,y) = k is called a **level curve** (like contour lines on a topographic map — each line shows constant elevation).

**Important properties:**

- Visualizing f(x,y) directly requires 3D thinking; level curves/contour plots are the standard 2D tool to understand behavior.
- Limits and continuity extend to two variables too: $\lim_{(x,y)\to(a,b)} f(x,y)$ must give the same value **no matter which path/direction** (x,y) approaches (a,b) from. This is stricter than the single-variable case (only 2 directions there — left/right).

**Common mistakes:**

- Assuming a limit exists just because it exists along one path (e.g., along y = x). In two variables, you must check that the limit is the same along **every possible path** — a classic GATE trick is showing the limit differs along y = x vs y = 0, proving the limit does NOT exist.
- Confusing domain restrictions in 2D (a whole region, like a disk) with 1D (isolated points or intervals).

**Key Takeaways:**

- f(x,y) has 2 inputs, 1 output — visualized as a 3D surface.
- Domain in 2 variables is typically a *region* in the xy-plane, not just a line segment.
- Limits in 2 variables must hold along every path of approach — a common source of GATE "limit does not exist" questions.
- This section is the foundation for partial derivatives, maxima/minima, and multiple integrals (all coming next).


### 2.6 Computing the Derivative (Rules and Standard Derivations)

**Concept in simple language:**

The **derivative** f'(x) tells you the instantaneous rate of change (slope of the tangent line) of f at point x. Instead of computing the limit definition every single time, we use a toolbox of **shortcut rules**.

**Definition (for reference):**
$$f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$$

**Basic Derivative Rules:**

| Rule | Formula | When to use |
|---|---|---|
| Constant Rule | $\frac{d}{dx}(c) = 0$ | Derivative of any constant |
| Power Rule | $\frac{d}{dx}(x^n) = n x^{n-1}$ | Polynomial terms |
| Sum/Difference Rule | $\frac{d}{dx}(f \pm g) = f' \pm g'$ | Combining functions by add/subtract |
| **Product Rule** | $\frac{d}{dx}(fg) = f'g + fg'$ | Two functions multiplied together |
| **Quotient Rule** | $\frac{d}{dx}\left(\frac{f}{g}\right) = \frac{f'g - fg'}{g^2}$ | One function divided by another |
| **Chain Rule** | $\frac{d}{dx}f(g(x)) = f'(g(x)) \cdot g'(x)$ | Function inside another function (composite) |

**Standard Derivatives to memorize:**

| f(x) | f'(x) |
|---|---|
| $\sin x$ | $\cos x$ |
| $\cos x$ | $-\sin x$ |
| $\tan x$ | $\sec^2 x$ |
| $\cot x$ | $-\csc^2 x$ |
| $\sec x$ | $\sec x \tan x$ |
| $\csc x$ | $-\csc x \cot x$ |
| $e^x$ | $e^x$ |
| $a^x$ | $a^x \ln a$ |
| $\ln x$ | $1/x$ |
| $\log_a x$ | $\frac{1}{x \ln a}$ |
| $\sin^{-1}x$ | $\frac{1}{\sqrt{1-x^2}}$ |
| $\tan^{-1}x$ | $\frac{1}{1+x^2}$ |

**Worked Example (Product + Chain rule together):**

Differentiate $f(x) = x^2 \sin(3x)$

- Treat as product: $u = x^2$, $v = \sin(3x)$
- $u' = 2x$
- $v' = \cos(3x) \times 3$ (chain rule: derivative of sin(3x) is cos(3x) times derivative of inner function 3x, which is 3)
- Apply product rule: $f'(x) = u'v + uv' = 2x\sin(3x) + x^2 \cdot 3\cos(3x) = 2x\sin(3x) + 3x^2\cos(3x)$

**Important properties/assumptions:**

- Chain rule is needed whenever you see a "function of a function" — e.g., $\sin(x^2)$, $e^{3x}$, $\ln(5x+1)$.
- Product and quotient rules are needed only when two *different* functions are combined by multiplication/division — NOT when it's a constant times a function (that's just the constant multiple rule: pull the constant out).
- Higher-order derivatives: f''(x) is the derivative of f'(x), and so on. These describe how the rate of change itself is changing (used heavily in Maxima/Minima and Taylor Series).

**Common mistakes / misconceptions:**

- Using the power rule on something that isn't a pure power of x (e.g., trying to differentiate $\sin x$ using the power rule — wrong; it needs the standard trig derivative).
- Forgetting the chain rule's "inner derivative" multiplier — this is the single most common error (e.g., writing derivative of $\sin(3x)$ as just $\cos(3x)$ instead of $3\cos(3x)$).
- Misapplying the quotient rule formula order (numerator/denominator swapped, or sign error) — remember: "low d-high minus high d-low, over low-squared" (a classic mnemonic, see Part 5).
- Forgetting to simplify — GATE numerical answers often require simplified final expressions.

**Key Takeaways:**

- Product, Quotient, and Chain rules are the three big tools — know exactly when to use each.
- Chain rule = multiply by the derivative of the "inside" function — never forget this multiplier.
- Memorize the standard derivative table for trig, exponential, log, and inverse trig functions cold — these appear constantly, embedded inside bigger problems.
- Practice combining rules together (e.g., product rule where one part itself needs chain rule) since GATE rarely tests a rule in total isolation.


### 2.7 Partial Derivatives

**Prerequisite:** Functions of two variables, Computing derivatives.

**Concept in simple language:**

For f(x, y), we can ask: "How does f change if I move only in the x-direction, keeping y fixed?" That's the **partial derivative with respect to x**. Similarly for y.

Imagine standing on the mountain surface again: the partial derivative w.r.t. x tells you the slope if you walk strictly East-West; the partial derivative w.r.t. y tells you the slope if you walk strictly North-South.

**Notation:** $\dfrac{\partial f}{\partial x}$ (read "partial f, partial x") or $f_x$.

**How to compute — step by step:**

1. To find $f_x$ (partial derivative w.r.t. x): treat y as a **constant**, and differentiate normally w.r.t. x.
2. To find $f_y$: treat x as a **constant**, and differentiate normally w.r.t. y.

**Example:**

$f(x,y) = x^2y + 3xy^3$

- $f_x$: treat y as constant → $\frac{\partial f}{\partial x} = 2xy + 3y^3$
- $f_y$: treat x as constant → $\frac{\partial f}{\partial y} = x^2 + 9xy^2$

**Higher-order Partial Derivatives:**

You can take partial derivatives of partial derivatives:

- $f_{xx} = \frac{\partial}{\partial x}(f_x)$ — differentiate w.r.t. x twice
- $f_{yy} = \frac{\partial}{\partial y}(f_y)$ — differentiate w.r.t. y twice
- $f_{xy} = \frac{\partial}{\partial y}(f_x)$ — differentiate w.r.t. x first, then y (a "mixed" partial)
- $f_{yx} = \frac{\partial}{\partial x}(f_y)$ — differentiate w.r.t. y first, then x

**Important property — Clairaut's / Schwarz's Theorem:**

If $f_{xy}$ and $f_{yx}$ are both continuous, then:
$$f_{xy} = f_{yx}$$

(the order of mixed partial differentiation doesn't matter). This is heavily used to double-check your work or shortcut a calculation in GATE.

**Important formulas — Total Derivative (preview, detailed in Chain Rule section 2.17):**

If z = f(x,y), the small change in z due to small changes in x and y is:
$$dz = f_x \, dx + f_y \, dy$$

**Common mistakes / misconceptions:**

- Forgetting to treat the other variable as a true constant (accidentally applying product rule between x and y when one should just be a constant multiplier).
- Sign or power errors when the "constant" variable has an exponent (e.g., in $3xy^3$, when differentiating w.r.t. x, $3y^3$ is just a constant coefficient — many students still try to differentiate the y³ part by mistake).
- Confusing $f_{xy}$ order — some textbooks define $f_{xy}$ as "differentiate w.r.t. x first" and others the opposite; always follow the convention "differentiate w.r.t. the rightmost subscript last" for GATE-style notation ($f_{xy}$ = ∂/∂y of ∂f/∂x).
- Forgetting Clairaut's theorem's continuity condition — assuming $f_{xy}=f_{yx}$ always holds even when derivatives are not continuous (rare edge case, but a valid GATE trap).

**Key Takeaways:**

- Partial derivative = differentiate w.r.t. one variable, freeze the other(s) as constants.
- $f_{xy} = f_{yx}$ when both are continuous (Clairaut's theorem) — very handy shortcut.
- Partial derivatives are the building blocks for gradient, maxima/minima of 2-variable functions, and multivariable chain rule.
- Always double check which variable is "frozen" before differentiating.


### 2.8 Maxima & Minima of Functions of Two Variables

**Prerequisite:** Partial derivatives.

**Concept in simple language:**

Just like single-variable functions have peaks (maxima) and valleys (minima), a 3D surface z = f(x,y) has hilltops, pits, and also a new shape not seen in 1D: the **saddle point** — like the middle of a horse's saddle, which goes up in one direction and down in another.

**Step-by-step procedure (Second Derivative Test for two variables):**

**Step 1 — Find critical points:** Solve the system:
$$f_x = 0 \quad \text{and} \quad f_y = 0 \quad \text{simultaneously}$$
Each solution (x₀, y₀) is a **critical point** (candidate for max/min/saddle).

**Step 2 — Compute second-order partials at each critical point:**
$$f_{xx}, \quad f_{yy}, \quad f_{xy}$$

**Step 3 — Compute the discriminant (Hessian determinant):**
$$D = f_{xx} \cdot f_{yy} - (f_{xy})^2$$

**Step 4 — Classify using the table below.**

**Classification Table:**

| Condition | Conclusion |
|---|---|
| D > 0 and $f_{xx} > 0$ | **Local Minimum** |
| D > 0 and $f_{xx} < 0$ | **Local Maximum** |
| D < 0 | **Saddle Point** (neither max nor min) |
| D = 0 | **Test is inconclusive** — need other methods |

**Worked Example:**

$f(x,y) = x^2 + y^2 - 2x - 4y + 5$

Step 1: $f_x = 2x - 2 = 0 \Rightarrow x = 1$; $f_y = 2y - 4 = 0 \Rightarrow y = 2$. Critical point: (1, 2).

Step 2: $f_{xx} = 2$, $f_{yy} = 2$, $f_{xy} = 0$

Step 3: $D = (2)(2) - 0^2 = 4 > 0$

Step 4: D > 0 and $f_{xx} = 2 > 0$ → **Local Minimum** at (1, 2). Minimum value: substitute back → f(1,2) = 1+4−2−8+5 = 0.

**Important properties, rules, exceptions:**

- This is the two-variable analogue of the single-variable second derivative test (f''(x) > 0 → minimum, f''(x) < 0 → maximum), but with an extra "cross term" check via D since there are now two directions to worry about simultaneously.
- If D = 0, the test gives no information — you'd need to examine the function's behavior directly near that point (rarely required in GATE beyond recognizing "test fails").
- **Constrained optimization** (maximizing/minimizing subject to a constraint, e.g. g(x,y)=0) uses **Lagrange Multipliers** — a related but separate technique, occasionally touched on in GATE, worth knowing exists: solve $\nabla f = \lambda \nabla g$ along with the constraint.

**Common mistakes / misconceptions:**

- Forgetting to solve $f_x=0$ and $f_y=0$ **simultaneously** — both equations must hold together at the same (x,y), not separately.
- Sign errors while computing D — remember it's $f_{xx}f_{yy} - (f_{xy})^2$, NOT $f_{xx}f_{yy} - f_{xy}f_{yx}$ written differently (though these are equal by Clairaut's theorem, the squared term is the important part to get right).
- Misclassifying: forgetting that even when D > 0, you still MUST check the sign of $f_{xx}$ (not $f_{yy}$, though they'll have the same sign whenever D>0) to know max vs min.
- Treating a saddle point as "no extremum exists at all" — it's a valid critical point, just neither a max nor min.

**Key Takeaways:**

- Critical points come from solving $f_x = 0$ and $f_y = 0$ together.
- Classify using $D = f_{xx}f_{yy} - f_{xy}^2$: D>0 & $f_{xx}$>0 → min; D>0 & $f_{xx}$<0 → max; D<0 → saddle; D=0 → inconclusive.
- Saddle points are a genuinely new concept vs single-variable calculus — don't confuse with "no critical behavior."
- This builds directly on partial derivatives — make sure those are solid first.


### 2.9 Taylor Series (Theorem and Derivation)

**Prerequisite:** Derivatives, Mean Value Theorems (specifically Taylor's Theorem in 2.4d).

**Concept in simple language:**

Taylor Series answers: *"Can I write a complicated function as an (infinite) polynomial, using only its value and derivatives at ONE known point?"* If yes, this polynomial lets us **approximate** hard functions (like $e^x$, $\sin x$) using simple arithmetic — which is exactly how calculators and computers evaluate these functions internally.

**The Theorem (formal statement):**

If f(x) is infinitely differentiable at x = a, then:

$$f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)}{2!}(x-a)^2 + \frac{f'''(a)}{3!}(x-a)^3 + \cdots + \frac{f^{(n)}(a)}{n!}(x-a)^n + \cdots$$

**Variable meanings:**

- $a$ = the point around which we're expanding (must be known/chosen).
- $f^{(n)}(a)$ = the n-th derivative of f evaluated at x = a.
- $n!$ = factorial of n (grows fast, makes higher terms smaller/negligible).
- $(x-a)^n$ = how far x is from the center point a, raised to power n.

**How derivation works, step by step (intuition):**

1. We want a polynomial $P(x) = c_0 + c_1(x-a) + c_2(x-a)^2 + \cdots$ that matches f(x) as closely as possible near a.
2. Force P(a) = f(a) → gives $c_0 = f(a)$.
3. Force P'(a) = f'(a) → gives $c_1 = f'(a)$.
4. Force P''(a) = f''(a) → gives $c_2 = f''(a)/2!$ (because differentiating $(x-a)^2$ twice and evaluating at x=a brings down a factor of 2!).
5. Continue this pattern — each coefficient is $c_n = \dfrac{f^{(n)}(a)}{n!}$.

**Remainder Term (Error):** Since we usually can't add infinite terms, the Taylor Theorem also gives a formula for the leftover error after stopping at n terms — the **Lagrange form of remainder**:

$$R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}, \quad \text{for some } c \text{ between } a \text{ and } x$$

This tells us how good our polynomial approximation is — smaller remainder = better approximation.

**Important properties/assumptions:**

- The function must be infinitely (or at least (n+1) times) differentiable near a for the series to be built to n terms.
- The series may not always **converge** to f(x) even if all derivatives exist (rare/pathological case) — but for GATE-level standard functions (sin, cos, e^x, ln(1+x), etc.), it always does within their radius of convergence.
- The "radius of convergence" tells you the range of x-values for which the infinite series actually equals f(x).

**Common mistakes / misconceptions:**

- Forgetting the factorial in the denominator of each term.
- Forgetting that Taylor Series is centered at a general point 'a' — when a = 0 specifically, it gets the special name **Maclaurin Series** (next section) — students sometimes use these terms interchangeably incorrectly.
- Miscalculating higher derivatives — a common source of arithmetic slips in numerical GATE problems.
- Ignoring the remainder term when a question specifically asks about **error/approximation accuracy** — this is a distinct GATE question type from just "write the series."

**Key Takeaways:**

- Taylor Series expresses f(x) as an infinite polynomial built from derivatives at a single chosen point a.
- Coefficient of the n-th term: $\dfrac{f^{(n)}(a)}{n!}$.
- The remainder term $R_n$ quantifies the approximation error when truncating the series.
- This is the theoretical engine behind the standard series in the next section.

### 2.10 Taylor and Maclaurin Series (Standard Expansions)

**Concept in simple language:**

A **Maclaurin Series** is simply a **Taylor Series centered at a = 0**. It's the most commonly used special case because centering at 0 makes the formula simpler:

$$f(x) = f(0) + f'(0)x + \frac{f''(0)}{2!}x^2 + \frac{f'''(0)}{3!}x^3 + \cdots$$

**Standard Maclaurin Series to memorize (GATE gold list):**

| Function | Series Expansion | Valid for |
|---|---|---|
| $e^x$ | $1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots$ | all x |
| $\sin x$ | $x - \frac{x^3}{3!} + \frac{x^5}{5!} - \cdots$ | all x |
| $\cos x$ | $1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$ | all x |
| $\ln(1+x)$ | $x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots$ | −1 < x ≤ 1 |
| $(1+x)^n$ (Binomial) | $1 + nx + \frac{n(n-1)}{2!}x^2 + \cdots$ | \|x\| < 1 |
| $\frac{1}{1-x}$ | $1 + x + x^2 + x^3 + \cdots$ | \|x\| < 1 |
| $\tan^{-1}x$ | $x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots$ | \|x\| ≤ 1 |

**How this connects to Taylor Series and Limits:** GATE often uses these expansions to **evaluate tricky limits** without L'Hospital's rule — substitute the series and simplify.

**Worked Example:**

Evaluate $\lim_{x\to0} \dfrac{e^x - 1 - x}{x^2}$

- Use Maclaurin series: $e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots$
- So $e^x - 1 - x = \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots$
- Divide by $x^2$: $\frac{1}{2!} + \frac{x}{3!} + \cdots$
- As x → 0, all terms with x vanish → answer = **1/2**

**Important properties / rules:**

- Taylor Series (general point a) vs Maclaurin Series (a=0 specifically) — Maclaurin is just a special case, not a different theorem.
- These series converge only within a certain **radius of convergence** — outside that range, the series doesn't represent the function accurately (or at all).
- Using series expansion to solve limits is often FASTER and safer than repeated L'Hospital's applications, especially when L'Hospital would need to be applied 3+ times.

**Common mistakes / misconceptions:**

- Sign errors in the sin x series (alternating signs, only ODD powers) vs cos x series (alternating signs, only EVEN powers) — mixing these up is extremely common.
- Forgetting the series is infinite — truncating too early in a series-based limit calculation, causing wrong cancellation.
- Applying the standard series to a transformed argument incorrectly, e.g. plugging in $\sin(x^2)$ by directly substituting x² into a truncated sin x series without adjusting term-by-term power correctly (this is usually fine if done carefully, but errors creep in with fractions).
- Confusing which series requires \|x\|<1 restriction (like binomial and 1/(1-x)) vs which work for all x (like e^x, sin x, cos x).

**Key Takeaways:**

- Maclaurin Series = Taylor Series centered at 0 — memorize the 5–6 standard expansions cold.
- Series expansions are a powerful alternative technique to solve indeterminate-form limits, often faster than repeated L'Hospital.
- Know which series work for all x and which are restricted to \|x\| < 1.
- Sin/cos series have opposite parity (odd/even powers) — a very common point of confusion.


### 2.11 Some Standard Integrations

**Concept in simple language:**

Integration is the **reverse process of differentiation**. If differentiation asks "what's the rate of change," integration asks "given a rate of change, what was the original quantity?" It's also used to compute the **area under a curve**, total accumulated quantity, etc.

**Notation:** $\int f(x)\,dx = F(x) + C$, where F'(x) = f(x), and C is the "constant of integration" (since differentiating any constant gives 0, we can never know the exact constant from the derivative alone).

**Standard Integration Formulas (memorize this table):**

| $\int f(x)\,dx$ | Result |
|---|---|
| $\int x^n\,dx$ | $\frac{x^{n+1}}{n+1} + C$ (n ≠ −1) |
| $\int \frac{1}{x}\,dx$ | $\ln|x| + C$ |
| $\int e^x\,dx$ | $e^x + C$ |
| $\int a^x\,dx$ | $\frac{a^x}{\ln a} + C$ |
| $\int \sin x\,dx$ | $-\cos x + C$ |
| $\int \cos x\,dx$ | $\sin x + C$ |
| $\int \sec^2 x\,dx$ | $\tan x + C$ |
| $\int \csc^2 x\,dx$ | $-\cot x + C$ |
| $\int \sec x \tan x\,dx$ | $\sec x + C$ |
| $\int \frac{1}{\sqrt{1-x^2}}\,dx$ | $\sin^{-1}x + C$ |
| $\int \frac{1}{1+x^2}\,dx$ | $\tan^{-1}x + C$ |

**Key Integration Techniques:**

1. **Substitution (u-substitution):** Used when you see a function and (a multiple of) its derivative both present. Set $u = g(x)$, so $du = g'(x)dx$, and rewrite the integral purely in terms of u.

   *Example:* $\int 2x \cos(x^2)\,dx$. Let $u = x^2$, $du = 2x\,dx$. Integral becomes $\int \cos u\,du = \sin u + C = \sin(x^2)+C$.

2. **Integration by Parts:** Used when integrating a **product** of two different types of functions (e.g., x·sin x, x·eˣ, ln x). Formula (derived from the product rule for derivatives, run backwards):

$$\int u\,dv = uv - \int v\,du$$

   **Choosing u:** Use the mnemonic **ILATE** (Inverse trig, Logarithmic, Algebraic, Trigonometric, Exponential) — pick 'u' in that priority order (the function type listed first should be chosen as u).

   *Example:* $\int x e^x\,dx$. Let $u = x$ (algebraic, higher ILATE priority than exponential), $dv = e^x dx$. Then $du = dx$, $v = e^x$. Result: $xe^x - \int e^x dx = xe^x - e^x + C$.

3. **Partial Fractions:** Used for integrating rational functions (polynomial ÷ polynomial) by breaking a complex fraction into a sum of simpler fractions that match the standard table.

**Important properties/rules:**

- Always add "+C" for indefinite integrals — GATE sometimes penalizes/tests this conceptually (though for definite integrals, discussed next, C cancels out).
- Integration is linear: $\int [f(x) \pm g(x)]dx = \int f(x)dx \pm \int g(x)dx$, and constants can be pulled out.
- Not every function has an elementary antiderivative (e.g., $e^{-x^2}$) — GATE won't ask you to integrate these directly, but be aware such cases exist.

**Common mistakes / misconceptions:**

- Forgetting the "+C" (minor but sometimes tested conceptually).
- In integration by parts, choosing u and dv in the wrong order (leading to a more complicated integral instead of a simpler one) — always follow ILATE.
- In substitution, forgetting to convert `dx` fully into `du` terms (leaving a leftover x that should have been eliminated).
- Sign errors with $\int \sin x\,dx = -\cos x + C$ (many forget the negative sign).

**Key Takeaways:**

- Integration is the reverse of differentiation; always remember "+C" for indefinite integrals.
- Memorize the standard integral table — it directly mirrors the standard derivative table.
- Use Substitution when you spot a function + its derivative together; use Integration by Parts (ILATE) for products of different function types.
- Partial fractions handle rational function integrals by breaking them into simpler standard pieces.


### 2.12 Definite Integral

**Prerequisite:** Standard integration techniques.

**Concept in simple language:**

While an indefinite integral gives a general formula (+C), a **definite integral** gives a **specific number** — typically representing the exact area under a curve between two boundary points.

**Notation:**
$$\int_a^b f(x)\,dx$$
where a = lower limit, b = upper limit.

**Fundamental Theorem of Calculus (the bridge between differentiation and integration):**

If F(x) is any antiderivative of f(x) (i.e., F'(x) = f(x)), then:

$$\int_a^b f(x)\,dx = F(b) - F(a)$$

**How to compute — step by step:**

1. Find the antiderivative F(x) (ignore +C, it cancels out).
2. Evaluate F(b) − F(a).

**Worked Example:**

$\int_0^2 x^2\,dx$

- Antiderivative: $F(x) = x^3/3$
- $F(2) - F(0) = \frac{8}{3} - 0 = \frac{8}{3}$

**Important Properties of Definite Integrals (heavily tested):**

| Property | Formula |
|---|---|
| Reversing limits | $\int_a^b f(x)dx = -\int_b^a f(x)dx$ |
| Zero-width interval | $\int_a^a f(x)dx = 0$ |
| Splitting interval | $\int_a^b f(x)dx = \int_a^c f(x)dx + \int_c^b f(x)dx$ |
| Even function | If f(−x) = f(x): $\int_{-a}^a f(x)dx = 2\int_0^a f(x)dx$ |
| Odd function | If f(−x) = −f(x): $\int_{-a}^a f(x)dx = 0$ |
| King's Property | $\int_a^b f(x)dx = \int_a^b f(a+b-x)dx$ |
| Periodic function | $\int_0^{nT} f(x)dx = n\int_0^T f(x)dx$ (T = period) |

**King's Property — worked example:**

Evaluate $\int_0^{\pi/2} \frac{\sin x}{\sin x + \cos x}dx$

Using King's property, let $I$ = this integral. Replace x with $(0+\pi/2 - x) = \pi/2 - x$:
$$I = \int_0^{\pi/2} \frac{\cos x}{\cos x + \sin x}dx$$

Adding both expressions for I:
$$2I = \int_0^{\pi/2} \frac{\sin x + \cos x}{\sin x+\cos x}dx = \int_0^{\pi/2} 1\,dx = \pi/2$$

So $I = \pi/4$. (A classic GATE-style trick problem — nearly impossible to solve by direct integration, but trivial with King's Property.)

**Important properties/rules:**

- Definite integrals give a pure NUMBER (no +C needed — it cancels).
- If f(x) < 0 over part of the interval, the "area" computed is signed (negative) — definite integral gives **net signed area**, not always literal geometric area (important distinction, see Applications section 2.15).
- Even/Odd symmetry and King's Property are shortcut tools — GATE loves testing whether you can spot when to use these instead of grinding through direct integration.

**Common mistakes / misconceptions:**

- Forgetting definite integrals give net signed area, not always positive/geometric area — this affects "area under curve" applications.
- Applying even/odd shortcuts to functions that aren't actually even/odd (must verify f(−x) relationship algebraically first).
- Sign errors when reversing integration limits.
- Not recognizing a King's Property setup — this is one of the most "trick" GATE question types in this topic; recognize the pattern $\int_a^b \frac{f(x)}{f(x)+f(a+b-x)}dx = \frac{b-a}{2}$.

**Key Takeaways:**

- Definite integral = F(b) − F(a), a specific number, via the Fundamental Theorem of Calculus.
- Master the properties table — especially King's Property and even/odd symmetry — these are GATE favorites for "trick" simplification.
- Definite integrals represent *signed* area, not always literal positive area.
- Always double-check whether splitting, reversing, or symmetry can drastically simplify a hard-looking integral before grinding through direct computation.


### 2.13 Multiple Integrals

**Prerequisite:** Definite integrals, functions of two variables.

**Concept in simple language:**

Just as a single integral $\int f(x)dx$ finds area under a curve, a **double integral** $\iint f(x,y)\,dA$ finds the **volume** under a surface z=f(x,y), over some 2D region in the xy-plane. A **triple integral** extends this further to find things like total mass in a 3D solid with varying density.

**Double Integral — Notation & Setup:**

$$\iint_R f(x,y)\,dA = \int_a^b \int_{g_1(x)}^{g_2(x)} f(x,y)\,dy\,dx$$

- R = the region in the xy-plane over which we integrate.
- We integrate the **inner** variable first (treating the outer variable as constant, just like partial derivatives), then the outer variable.

**How to compute — step by step:**

1. Identify the region R and figure out the bounds for each variable (which may depend on the other variable, e.g., y ranges from $g_1(x)$ to $g_2(x)$).
2. Integrate with respect to the inner variable first (holding the outer variable constant, same idea as partial derivatives but reversed).
3. Substitute the bounds for the inner variable — this leaves an expression purely in terms of the outer variable.
4. Integrate w.r.t. the outer variable using its own bounds.

**Worked Example:**

Evaluate $\int_0^1 \int_0^2 xy\,dy\,dx$

Step 1 (inner integral, w.r.t y, x held constant):
$$\int_0^2 xy\,dy = x \cdot \frac{y^2}{2}\Big|_0^2 = x \cdot \frac{4}{2} = 2x$$

Step 2 (outer integral, w.r.t x):
$$\int_0^1 2x\,dx = x^2\Big|_0^1 = 1$$

**Answer = 1**

**Triple Integrals:**

$$\iiint_V f(x,y,z)\,dV = \int\int\int f(x,y,z)\,dz\,dy\,dx$$

Same idea, extended to 3 nested integrations — innermost variable integrated first, then the middle, then outer.

**Important properties/rules:**

- If limits are all constants (a rectangular region), the order of integration (dx dy vs dy dx) doesn't matter and gives the same answer — this is a useful simplification/sanity check.
- If limits depend on the other variable (a non-rectangular region), order matters a LOT, and swapping requires re-deriving the bounds (this leads directly into "Change of Order of Integration," next section).
- Double integrals are used to compute area (when f=1), volume (when f = height function), mass (when f = density function), and more.

**Common mistakes / misconceptions:**

- Getting confused about which variable's bounds go on the inner vs outer integral — remember: the innermost integral's limits are evaluated FIRST, so they can depend on the outer variable, but the outermost limits must be pure constants.
- Trying to swap dx dy → dy dx without correctly re-deriving new bounds (only safe to swap directly when the region is a simple rectangle with constant limits).
- Forgetting units/context: when computing area via double integral, remember f(x,y) = 1 inside the integral.

**Key Takeaways:**

- Double integral = volume under a surface; extends the "area under curve" idea of single integrals.
- Always integrate the inner variable first, treating the outer variable as constant (like a partial derivative, reversed).
- Constant limits → order doesn't matter; variable-dependent limits → order matters, bounds must be re-derived.
- Triple integrals follow the exact same nested logic, one dimension further.


### 2.14 Change of Order of Integration

**Prerequisite:** Multiple Integrals.

**Concept in simple language:**

Sometimes a double integral is very hard (or impossible) to solve in the given order (say, dy dx), but becomes easy if we integrate in the opposite order (dx dy) instead. "Change of order" means: **redraw the region of integration, then rewrite the same double integral with the integration order flipped and new correct bounds.**

**Why it's needed:** The original bounds (e.g., $y$ from $g_1(x)$ to $g_2(x)$) were written for integrating y first. If we now want to integrate x first instead, we need entirely new bounds — $x$ in terms of $y$ — which requires understanding the actual **geometric region**, not just algebraically swapping symbols.

**How to do it — step by step:**

1. From the given limits, sketch/identify the 2D region R described by the integral (find the curves that bound it and the range).
2. Re-describe the SAME region, but now express x's bounds in terms of y (instead of y's bounds in terms of x).
3. Rewrite the integral with dx as the inner differential and dy as the outer differential, using the new bounds.
4. Solve the new (hopefully simpler) integral.

**Worked Example:**

Change the order of $\int_0^1 \int_x^1 f(x,y)\,dy\,dx$

- Original region: x goes from 0 to 1; for each x, y goes from x to 1. This describes the triangular region above the line y = x, within the unit square (0≤x≤1, 0≤y≤1).
- To swap order: for a fixed y (ranging 0 to 1), x ranges from 0 to y (since the region is bounded by y=x on one side).
- New integral: $\int_0^1 \int_0^y f(x,y)\,dx\,dy$

**Important properties/rules:**

- This technique does NOT change the value of the integral — it's the same volume/area, just computed via a different path. The final numeric answer must match either way (useful for verification).
- Almost always, the reason to change order is that the original order leads to a **non-elementary integral** (no simple antiderivative exists) in one variable, while the other order does have one.
- A rough sketch of the region is the single most reliable method — trying to do this purely algebraically without visualizing often leads to wrong bounds.

**Common mistakes / misconceptions:**

- Skipping the sketch and trying to "swap symbols directly" — this almost always gives wrong bounds unless the region happens to be a simple rectangle.
- Forgetting that a single simple-looking original bound might correspond to a region requiring the new integral to be **split into two or more parts** (if the boundary curve isn't monotonic in a simple way).
- Errors in identifying which curve is the upper/lower (or left/right) boundary of the region after flipping perspective.

**Key Takeaways:**

- Changing order of integration means re-describing the same geometric region with axes' roles swapped — not just symbol-swapping.
- Always sketch the region first; this is the most reliable method to get new bounds correct.
- Used mainly when the original integration order is difficult or impossible to solve directly.
- The final numeric value must remain identical regardless of order — useful for double-checking your answer.


### 2.15 Applications of Definite Integral

**Prerequisite:** Definite Integral.

**Concept in simple language:**

Definite integrals aren't just abstract numbers — they compute real, useful geometric quantities: area between curves, arc length, and more.

**(a) Area Under a Single Curve:**

$$\text{Area} = \int_a^b f(x)\,dx \quad \text{(if } f(x) \geq 0 \text{ throughout)}$$

If f(x) is negative in some part of [a,b], take the **absolute value** of that portion, or equivalently compute $\int |f(x)|\,dx$, otherwise areas below the x-axis will incorrectly cancel positive area above it.

**(b) Area Between Two Curves:**

$$\text{Area} = \int_a^b [f(x) - g(x)]\,dx$$

where f(x) is the **upper** curve and g(x) is the **lower** curve over [a,b], and a, b are the x-values where the two curves intersect (found by solving f(x) = g(x)).

**Worked Example:**

Find the area between $y = x^2$ and $y = x$ from their intersection points.

- Find intersections: $x^2 = x \Rightarrow x^2 - x = 0 \Rightarrow x(x-1)=0 \Rightarrow x = 0, 1$
- Between x=0 and x=1, which is on top? Test x=0.5: y=x gives 0.5, y=x² gives 0.25. So y=x is on top.
- Area $= \int_0^1 (x - x^2)\,dx = \left[\frac{x^2}{2} - \frac{x^3}{3}\right]_0^1 = \frac{1}{2} - \frac{1}{3} = \frac{1}{6}$

**(c) Arc Length of a Curve:**

$$L = \int_a^b \sqrt{1 + [f'(x)]^2}\,dx$$

This formula comes from approximating the curve as a series of tiny straight-line segments (Pythagoras: $\sqrt{dx^2+dy^2}$) and integrating them up.

**Important properties/rules:**

- Always determine which curve is "on top" over the relevant interval BEFORE setting up the area-between-curves integral — pick a test point inside the interval if unsure.
- For area under a curve that dips below the x-axis, split the integral at the x-intercepts and take absolute values of the negative parts separately, OR integrate |f(x)| directly.
- Arc length formula requires f to be differentiable on [a,b] (the derivative must exist to plug into the formula).

**Common mistakes / misconceptions:**

- Forgetting to check which function is "upper" vs "lower" — blindly subtracting in a fixed order gives a negative (wrong-signed) area.
- For area under a curve crossing the x-axis, computing $\int_a^b f(x)dx$ directly without splitting — this incorrectly lets negative and positive regions cancel out, undercounting total area.
- Forgetting the "+1" inside the square root in the arc length formula (a very common recall error).

**Key Takeaways:**

- Area under one curve: integrate f(x) directly (watch sign changes).
- Area between two curves: integrate (upper − lower), using intersection points as limits.
- Arc length: $\int \sqrt{1+(f')^2}\,dx$ — don't forget the "1+" term.
- Always sanity-check "which curve is on top" using a test point before setting up the integral.

### 2.16 Volume: Slicing and Disks

**Prerequisite:** Applications of Definite Integral.

**Concept in simple language:**

We can find the **volume** of a 3D solid by imagining it sliced into infinitely many thin flat pieces (like a loaf of bread sliced thin), finding the area of each thin slice, and adding (integrating) them all up along the solid's length.

**(a) General Slicing Method:**

If A(x) is the cross-sectional area of the solid at position x:

$$V = \int_a^b A(x)\,dx$$

**(b) Disk Method (solid of revolution around x-axis):**

When a region under curve y = f(x) is spun/revolved around the x-axis, each thin slice becomes a **circular disk** with radius f(x):

$$V = \pi \int_a^b [f(x)]^2\,dx$$

(Area of a circle = πr², here r = f(x), integrated along the axis of revolution.)

**(c) Washer Method (revolution with a hole in the middle):**

When the region between two curves y=f(x) (outer) and y=g(x) (inner) is revolved, each slice is a **washer** (disk with a hole):

$$V = \pi \int_a^b \left([f(x)]^2 - [g(x)]^2\right)dx$$

**Worked Example (Disk Method):**

Find the volume when $y = \sqrt{x}$, from x=0 to x=4, is revolved around the x-axis.

$$V = \pi \int_0^4 (\sqrt{x})^2\,dx = \pi\int_0^4 x\,dx = \pi\left[\frac{x^2}{2}\right]_0^4 = \pi \cdot 8 = 8\pi$$

**Important properties/rules:**

- Disk method: use when the region touches the axis of revolution directly (no gap/hole).
- Washer method: use when there's a gap between the region and the axis (creating a hollow center) — essentially "outer disk minus inner disk."
- Always square the radius function BEFORE integrating (a very common step to mess up), and don't forget the π multiplier out front.

**Common mistakes / misconceptions:**

- Forgetting to square the function (radius) before integrating, or squaring after integrating (which is wrong — must square the radius expression first, then integrate).
- Using the plain Disk method when a Washer is actually needed (i.e., missing an inner boundary/hole), leading to an overcounted volume.
- Forgetting the π constant multiplier entirely.
- Mixing up which function is "outer radius" vs "inner radius" in the washer formula, causing a sign/magnitude error.

**Key Takeaways:**

- Volume by slicing: integrate the cross-sectional area function A(x) along the solid's length.
- Disk method: $\pi\int [f(x)]^2 dx$, for solids with no hole.
- Washer method: $\pi\int ([f_{outer}]^2 - [f_{inner}]^2)dx$, for solids with a hole.
- Always square the radius expression first, then integrate — and never forget the π.