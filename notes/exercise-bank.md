<div class="solution-visibility" data-show-solutions="true"></div>

<!--

## Section 1: Sets

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 1.1**

For each of the following sets, determine whether it must be empty. Justify your answer.

<ol type="1">
    <li>$A \cap B$, where $A$ and $B$ are disjoint.</li>
    <li>$(A \cup B) \cap B^c$.</li>
    <li>$B \cap (A \cap B^c)$.</li>
    <li>$(A \cap B^c) \cup (A^c \cap B)$.</li>
</ol>




<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>By definition, if $A$ and $B$ are disjoint, then $A \cap B = \emptyset$.</li>
  <li>The set $A \cup B$ includes all elements in either $A$ or $B$ or both. Intersecting with the complement of $B$ only takes the elements in $B$ away. If there are elements in $A$ that are not also in $B$, these remain after intersecting with $B^c$ because these elements lie in both $A$ and $B^c$. Therefore, $(A \cup B) \cap B^c$ is not necessarily empty.

  One can also directly use the distributive property to obtain $(A\cup B) \cap B^c = (A \cap B^c) \cup (B \cap B^c) = A \cap B^c$, since $B \cap B^c = \emptyset$.</li>
  <li>Everything in $A \cap B^c$ is an element of both $A$ and $B^c$. Intersecting further with $B$ takes away all elements, since nothing can simultaneously be in $B$ and $B^c$.</li>
  <li>This set includes all elements that are *only* in $A$ or *only* in $B$. It is empty exactly when $A=B$, so it is not necessarily empty.</li>
</ol>

</div>
</details>


**Exercise 1.2**

Simplify each expression, then determine which expressions are equal to $A \setminus B$.

<ol type="1">
  <li>$A \cap B^c$.</li>
  <li>$(A \cup B) \cap B^c$.</li>
  <li>$A \cap (A \cap B)^c$.</li>
  <li>$A^c \cap B$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>This is the definition of $A \setminus B$.</li>
  <li>We have $(A \cup B) \cap B^c = (A \cap B^c) \cup (B \cap B^c) = A \cap B^c$.</li>
  <li>By De Morgan's law, $A \cap (A \cap B)^c = A \cap (A^c \cup B^c) = A \cap B^c$.</li>
  <li>This is $B \setminus A$, not $A \setminus B$.</li>
</ol>

</div>
</details>


**Exercise 1.3**

Write, in set notation, the event consisting of outcomes that are in $A$ or $C$, but not in $B$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The event is $(A\cup C)\cap B^c$. The union $A\cup C$ contains everything in $A$ or $C$. Intersecting this union with $B^c$ removes the outcomes in $B$.

</div>
</details>


**Exercise 1.4**

Suppose $A \subseteq B$. For each statement below, determine whether it must be true. Justify your answer.

<ol type="1">
  <li>$A \cap B = A$.</li>
  <li>$A \cup B = B$.</li>
  <li>$B^c \subseteq A^c$.</li>
  <li>$A^c \subseteq B^c$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>True. Every element of $A$ is already in $B$, so intersecting $A$ with $B$ leaves $A$: $A\cap B=A$.</li>
  <li>True. Every element of $A$ is already in $B$, so adding $A$ to $B$ leaves $B$: $A\cup B=B$.</li>
  <li>True. Anything outside $B$ must be outside $A$, so $B^c\subseteq A^c$.</li>
  <li>Not necessarily true. The reverse inclusion need not hold: an element can be outside $A$ while still belonging to $B$.</li>
</ol>

</div>
</details>


**Exercise 1.5**

Simplify each expression and describe it in words. Which expressions represent the event that neither $A$ nor $B$ occurs?

<ol type="1">
  <li>$(A \cup B)^c$.</li>
  <li>$A^c \cap B^c$.</li>
  <li>$(A \cap B)^c$.</li>
  <li>$A^c \cup B^c$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>By De Morgan's law, $(A\cup B)^c=A^c\cap B^c$. This is the event that neither $A$ nor $B$ occurs.</li>
  <li>$A^c\cap B^c$ means that the outcome is outside both $A$ and $B$. This also represents the event that neither occurs.</li>
  <li>By De Morgan's law, $(A\cap B)^c=A^c\cup B^c$. This means that the outcome is outside at least one of the events; it does not require that neither event occurs.</li>
  <li>$A^c\cup B^c$ also means that the outcome is outside at least one of the events. Thus, expressions $(3)$ and $(4)$ are equal, while expressions $(1)$ and $(2)$ represent the event that neither occurs.</li>
</ol>

</div>
</details>

**Exercise 1.6**

A coin is flipped five times. Let $A_j$ be the event that flip $j$ is heads. Describe each event in words.

<ol type="1">
  <li>$\displaystyle \bigcup_{j=1}^{5}A_j$.</li>
  <li>$\displaystyle \bigcap_{j=1}^{5}A_j$.</li>
  <li>$\displaystyle \bigcup_{j=1}^{4}(A_j\cap A_{j+1})$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>At least one of the five flips is heads.</li>
  <li>All five flips are heads.</li>
  <li>There is at least one pair of consecutive heads.</li>
</ol>

</div>
</details>


**Exercise 1.7**

Suppose $A\subseteq B$, and define $C=B\cap A^c$. Find $A\cap C$ and $A\cup C$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The set $C$ is the part of $B$ that lies outside $A$. Therefore,

$$
A\cap C=\emptyset
\qquad\text{and}\qquad
A\cup C=B.
$$

</div>
</details>


**Exercise 1.8**

A sample space has $12$ outcomes. Suppose $|A|=7$ and $|B|=6$. Find the smallest and largest possible values of $|A\cup B|$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The smallest possible value is $7$. This occurs when $B\subseteq A$.

The largest possible value is $12$. Since $|A|+|B|=13$, at least one outcome must be in both sets, and the two sets can together cover all $12$ outcomes.

</div>
</details>

**Exercise 1.9**

Suppose

$$
A\cap B=A\cup B.
$$

What must be true about $A$ and $B$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We must have $A=B$. If $x\in A$, then $x\in A\cup B=A\cap B$, so $x\in B$. Thus, $A\subseteq B$. The same argument with the roles reversed gives $B\subseteq A$.

</div>
</details>


**Exercise 1.10**

Simplify

$$
(A\cup B)\cap(A\cup B^c).
$$

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using the distributive property,

$$
(A\cup B)\cap(A\cup B^c)
=A\cup(B\cap B^c)
=A\cup\emptyset
=A.
$$

</div>
</details>


**Exercise 1.11**

Suppose $A\cap B=\emptyset$ and $A\cup B=S$, where $S$ is the sample space. Express $B$ using $A$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The two sets do not overlap and together contain every outcome in $S$. Therefore,

$$
B=A^c.
$$

</div>
</details>


**Exercise 1.12**

Suppose $A\subseteq B\subseteq C$. Write $C$ as a union of three pairwise disjoint sets involving $A$ and set differences.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We can write

$$
C=A\cup(B\setminus A)\cup(C\setminus B).
$$

The three sets are pairwise disjoint: the second set lies outside $A$, the third lies outside $B$, and both $A$ and $B\setminus A$ lie inside $B$.

</div>
</details>

</div>
</details>











## Section 2: Probability

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 2.1**

Suppose $\mathbb P(A) = 0.35$. Find $\mathbb P(A^c)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

An event and its complement have probabilities that sum to one, so

$$
\mathbb P(A^c) = 1 - \mathbb P(A) = 1 - 0.35 = 0.65.
$$

</div>
</details>


**Exercise 2.2**

Suppose $A$ and $B$ are disjoint, $\mathbb P(A) = 0.20$, and $\mathbb P(B) = 0.45$. Find $\mathbb P(A \cup B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Since the events are disjoint, $\mathbb P(A \cap B) = 0$. Therefore,

$$
\mathbb P(A \cup B) = \mathbb P(A) + \mathbb P(B) = 0.20 + 0.45 = 0.65.
$$

</div>
</details>


**Exercise 2.3**

A fair six-sided die is rolled. List the outcomes for which the result is even or greater than $4$, and then find the probability of this event.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The favorable outcomes are $\{2, 4, 5, 6\}$, so the probability is $4/6 = 2/3$. Notice that $6$ is counted only once even though it satisfies both conditions.

</div>
</details>


**Exercise 2.4**

Suppose $\mathbb P(A) = 0.55$ and $\mathbb P(B) = 0.30$. Find the full range of possible values of $\mathbb P(A \cap B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

An intersection cannot have greater probability than either of the events being intersected. In particular,

$$
\mathbb P(A \cap B) \leq \mathbb P(B) = 0.30.
$$

The smallest possible value is $0$ because $0.55+0.30\leq1$. Therefore,

$$
0\leq\mathbb P(A\cap B)\leq0.30.
$$

</div>
</details>


**Exercise 2.5**

A coin lands on heads with probability $0.8$ and is flipped twice independently. List the sequences containing exactly one head, and find their total probability.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Exactly one head can occur as $HT$ or $TH$. Each sequence has probability $(0.8)(0.2)$, so the total probability is

$$
2(0.8)(0.2)=0.32.
$$

</div>
</details>

**Exercise 2.6**

Suppose $\mathbb P(A)=0.45$, $\mathbb P(B)=0.40$, and $\mathbb P(A\cup B)=0.70$. Find $\mathbb P(A\cap B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

By the addition rule,

$$
\mathbb P(A\cap B)
=\mathbb P(A)+\mathbb P(B)-\mathbb P(A\cup B)
=0.45+0.40-0.70
=0.15.
$$

</div>
</details>


**Exercise 2.7**

An alphabet has $m$ letters, and every string of a given length is equally likely.

<ol type="1">
  <li>Find the probability that a random two-letter string reads the same forward and backward.</li>
  <li>Find the probability that a random three-letter string reads the same forward and backward.</li>
  <li>Compare the two probabilities.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The second letter must match the first, so the probability is $1/m$.</li>
  <li>The third letter must match the first, while the middle letter can be anything. The probability is again $1/m$.</li>
  <li>The probabilities are equal.</li>
</ol>

</div>
</details>


**Exercise 2.8**

Two fair six-sided dice are rolled. Without listing all $36$ outcomes, compare $\mathbb P(\text{sum}=4)$ and $\mathbb P(\text{sum}=10)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The probabilities are equal. Replacing each die result $d$ by $7-d$ gives a one-to-one match between outcomes with sum $4$ and outcomes with sum $10$.

For example, $(1,3)$ matches $(6,4)$, $(2,2)$ matches $(5,5)$, and $(3,1)$ matches $(4,6)$.

</div>
</details>

**Exercise 2.9**

Suppose $\mathbb P(A)=0.65$ and $\mathbb P(B)=0.55$. Find the full range of possible values of $\mathbb P(A\cup B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The union contains each event, so its probability is at least the larger individual probability:

$$
\mathbb P(A\cup B)\geq0.65.
$$

Also,

$$
\mathbb P(A\cup B)\leq
\min\{1,\mathbb P(A)+\mathbb P(B)\}=1.
$$

Both endpoints can occur. Therefore,

$$
0.65\leq\mathbb P(A\cup B)\leq1.
$$

</div>
</details>


**Exercise 2.10**

Four events each have probability at most $0.08$.

<ol type="1">
  <li>Find the smallest guaranteed upper bound for the probability that at least one of the events occurs.</li>
  <li>Find the largest guaranteed lower bound for the probability that none of the events occurs.</li>
  <li>Does this reasoning require the events to be independent?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The probability of a union is at most the sum of the individual probabilities. Therefore,

  $$
  \mathbb P(\text{at least one occurs})
  \leq4(0.08)=0.32.
  $$</li>
  <li>Taking the complement gives

  $$
  \mathbb P(\text{none occurs})\geq1-0.32=0.68.
  $$</li>
  <li>Independence is not required. These bounds are attained when the four events are pairwise disjoint and each has probability $0.08$, so they cannot be improved.</li>
</ol>

</div>
</details>


**Exercise 2.11**

Events $A$, $B$, and $C$ are pairwise disjoint, and

$$
\mathbb P(A\cup B)=0.52,\qquad
\mathbb P(B\cup C)=0.67,\qquad
\mathbb P(A\cup C)=0.45.
$$

Find $\mathbb P(A)$, $\mathbb P(B)$, $\mathbb P(C)$, and $\mathbb P(A\cup B\cup C)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Because the events are pairwise disjoint, let

$$
a=\mathbb P(A),\qquad b=\mathbb P(B),\qquad c=\mathbb P(C).
$$

Then

$$
a+b=0.52,\qquad b+c=0.67,\qquad a+c=0.45.
$$

Adding the equations gives $2(a+b+c)=1.64$, so

$$
\mathbb P(A\cup B\cup C)=a+b+c=0.82.
$$

It follows that

$$
\mathbb P(A)=0.15,\qquad
\mathbb P(B)=0.37,\qquad
\mathbb P(C)=0.30.
$$

</div>
</details>


**Exercise 2.12**

Suppose $A\subseteq B$, $\mathbb P(A)=0.28$, and $\mathbb P(B)=0.61$. Find $\mathbb P(B\setminus A)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The sets $A$ and $B\setminus A$ are disjoint and have union $B$. By additivity,

$$
\mathbb P(B)
=\mathbb P(A)+\mathbb P(B\setminus A).
$$

Therefore,

$$
\mathbb P(B\setminus A)=0.61-0.28=0.33.
$$

</div>
</details>

</div>
</details>



## Section 3: Conditional Probability

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 3.1**

Suppose $\mathbb P(A \cap B) = 0.18$ and $\mathbb P(B) = 0.60$. Find $\mathbb P(A \,|\, B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

By the definition of conditional probability,

$$
\mathbb P(A \,|\, B) = \frac{\mathbb P(A \cap B)}{\mathbb P(B)} = \frac{0.18}{0.60} = 0.30.
$$

</div>
</details>


**Exercise 3.2**

Suppose $\mathbb P(A) > \mathbb P(B) > 0$ and $\mathbb P(A \cap B) > 0$. Determine which is larger: $\mathbb P(A \,|\, B)$ or $\mathbb P(B \,|\, A)$. Justify your answer.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The two conditional probabilities have the same positive numerator:

$$
\mathbb P(A \,|\, B) = \frac{\mathbb P(A \cap B)}{\mathbb P(B)},
\qquad
\mathbb P(B \,|\, A) = \frac{\mathbb P(A \cap B)}{\mathbb P(A)}.
$$

Since $\mathbb P(B)$ is the smaller denominator, $\mathbb P(A \,|\, B)$ is larger.

</div>
</details>


**Exercise 3.3**

Suppose $\mathbb P(A) = 0.4$, $\mathbb P(B) = 0.5$, and $\mathbb P(A \cap B) = 0.2$.

<ol type="1">
  <li>Are $A$ and $B$ independent?</li>
  <li>Are $A$ and $B$ disjoint?</li>
</ol>

Justify both answers.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The events are independent because

  $$
  \mathbb P(A)\mathbb P(B) = (0.4)(0.5) = 0.2 = \mathbb P(A \cap B).
  $$</li>
  <li>The events are not disjoint because their intersection has positive probability.</li>
</ol>

</div>
</details>


**Exercise 3.4**

Can two disjoint events that each have positive probability be independent? Explain.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Disjointness gives $\mathbb P(A \cap B) = 0$, while the positive probabilities give $\mathbb P(A)\mathbb P(B) > 0$. Therefore,

$$
\mathbb P(A \cap B) \neq \mathbb P(A)\mathbb P(B),
$$

so the events are not independent.

</div>
</details>


**Exercise 3.5**

One of two bags is selected with equal probability. Bag A contains one red ball and one blue ball. Bag B contains two red balls. One ball is drawn at random from the selected bag. Find the probability that the ball is red.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using the two possible bags,

$$
\mathbb P(\text{red})
= \mathbb P(\text{red} \,|\, \text{Bag A})\mathbb P(\text{Bag A})
+ \mathbb P(\text{red} \,|\, \text{Bag B})\mathbb P(\text{Bag B})
= \frac{1}{2}\cdot\frac{1}{2} + 1\cdot\frac{1}{2}
= \frac{3}{4}.
$$

</div>
</details>

**Exercise 3.6**

In a class of $40$ students, $24$ take calculus, $18$ take programming, and $10$ take both.

<ol type="1">
  <li>Find the probability that a randomly selected programming student takes calculus.</li>
  <li>Find the probability that a randomly selected calculus student takes programming.</li>
  <li>Are these two conditional probabilities equal?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Let $C$ be the event that the student takes calculus and $P$ the event that the student takes programming.

  $\displaystyle \mathbb P(C\mid P)=\frac{10}{18}=\frac59$.</li>
  <li>$\displaystyle \mathbb P(P\mid C)=\frac{10}{24}=\frac5{12}$.</li>
  <li>No. The same overlap is divided by two different group sizes.</li>
</ol>

</div>
</details>


**Exercise 3.7**

Use the two bags from Exercise 3.5. Given that the selected ball is red, find the probability that Bag B was selected.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We found in Exercise 3.5 that $\mathbb P(\text{red})=3/4$. Also,

$$
\mathbb P(\text{Bag B}\cap\text{red})
=\mathbb P(\text{Bag B})\mathbb P(\text{red}\mid\text{Bag B})
=\frac12.
$$

Therefore,

$$
\mathbb P(\text{Bag B}\mid\text{red})
=\frac{1/2}{3/4}
=\frac23.
$$

</div>
</details>


**Exercise 3.8**

Suppose $A$ and $B$ are independent. Must $A$ and $B^c$ also be independent? Prove your answer using probabilities.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes. Since $A=(A\cap B)\cup(A\cap B^c)$ and the two pieces are disjoint,

$$
\begin{split}
\mathbb P(A\cap B^c)
&=\mathbb P(A)-\mathbb P(A\cap B)\\
&=\mathbb P(A)-\mathbb P(A)\mathbb P(B)\\
&=\mathbb P(A)\bigl(1-\mathbb P(B)\bigr)\\
&=\mathbb P(A)\mathbb P(B^c).
\end{split}
$$

Thus, $A$ and $B^c$ are independent.

</div>
</details>

**Exercise 3.9**

Suppose $\mathbb P(C)>0$,

$$
\mathbb P(A\mid C)=0.35
\qquad\text{and}\qquad
\mathbb P(B\mid C)=0.50.
$$

Find the full range of possible values of $\mathbb P(A\cup B\mid C)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Within the condition $C$, the union must have probability at least the larger individual probability and at most the sum of the two probabilities. Therefore,

$$
0.50\leq\mathbb P(A\cup B\mid C)\leq0.35+0.50=0.85.
$$

Both endpoints can occur.

</div>
</details>


**Exercise 3.10**

Suppose $\mathbb P(A\mid B)=1$ and $\mathbb P(B)=0.40$. Find the smallest and largest possible values of $\mathbb P(A)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The condition $\mathbb P(A\mid B)=1$ gives

$$
\mathbb P(A\cap B)=\mathbb P(B)=0.40.
$$

Since $A\cap B\subseteq A$, we must have $\mathbb P(A)\geq0.40$. The largest possible probability of any event is $1$. Both endpoints can occur, so

$$
0.40\leq\mathbb P(A)\leq1.
$$

</div>
</details>


**Exercise 3.11**

Suppose $\mathbb P(B)>0$, $\mathbb P(B^c)>0$,

$$
\mathbb P(A\mid B)=0.75,
\qquad
\mathbb P(A\mid B^c)=0.25.
$$

Without knowing $\mathbb P(B)$, give the sharpest possible bounds on $\mathbb P(A)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

By conditioning on whether $B$ occurs,

$$
\begin{split}
\mathbb P(A)
&=0.75\mathbb P(B)+0.25\mathbb P(B^c)\\
&=0.25+0.50\mathbb P(B).
\end{split}
$$

Because $0<\mathbb P(B)<1$,

$$
0.25<\mathbb P(A)<0.75.
$$

The value can be arbitrarily close to either endpoint, so these bounds cannot be improved.

</div>
</details>


**Exercise 3.12**

Suppose $A$ and $B$ are independent, $\mathbb P(A)=0.30$, and $\mathbb P(B)=0.40$. Find $\mathbb P(A\cup B)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Independence gives

$$
\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)=(0.30)(0.40)=0.12.
$$

Therefore,

$$
\mathbb P(A\cup B)=0.30+0.40-0.12=0.58.
$$

</div>
</details>

</div>
</details>



## Section 4: Random Variables

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 4.1**

Classify each random variable below as discrete or continuous.

<ol type="1">
  <li>The number of emails received in one hour.</li>
  <li>The time required to walk to class.</li>
  <li>The temperature at noon.</li>
  <li>The number of broken light bulbs in a building.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Discrete. The number of emails is a count and takes values in a countable set.</li>
  <li>Continuous. Walking time is modeled as a measurement that can vary throughout an interval.</li>
  <li>Continuous. Temperature is modeled as a measurement that can vary throughout an interval.</li>
  <li>Discrete. The number of broken light bulbs is a count and takes values in a countable set.</li>
</ol>

</div>
</details>


**Exercise 4.2**

Two coins are flipped, and $X$ is the number of heads.

<ol type="1">
  <li>List all possible values of $X$.</li>
  <li>Write the sample space of the two flips.</li>
  <li>Explain why these two sets are different.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The possible values of $X$ are $\{0,1,2\}$.</li>
  <li>The sample space is $\{HH,HT,TH,TT\}$.</li>
  <li>The sample space records the flip outcomes, while the first set records the numerical values assigned to those outcomes by $X$.</li>
</ol>

</div>
</details>


**Exercise 4.3**

A fair six-sided die is rolled. Let $X=1$ if the result is even and $X=0$ otherwise. Find $\mathbb P(X=1)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The event $X=1$ occurs when the die result is $2$, $4$, or $6$, so its probability is $3/6=1/2$.

</div>
</details>


**Exercise 4.4**

Suppose $X$ is a continuous random variable with a pdf. For each statement below, determine whether it must be true.

<ol type="1">
  <li>$\mathbb P(X=2)=0$.</li>
  <li>The pdf of $X$ is at most $1$ everywhere.</li>
  <li>$X$ can take only positive values.</li>
  <li>The CDF of $X$ is constant.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>True. A continuous random variable has probability zero of taking any one fixed value.</li>
  <li>Not necessarily true. A pdf may be greater than $1$ at some values.</li>
  <li>Not necessarily true. A continuous random variable may take negative values.</li>
  <li>False. A CDF must approach $0$ as $x\to-\infty$ and $1$ as $x\to\infty$, so it cannot be constant on all of $\mathbb R$.</li>
</ol>

</div>
</details>


**Exercise 4.5**

Suppose $X$ can take the values $-1$, $0$, and $3$, and let $Y=2X+1$. List all possible values of $Y$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Applying the transformation $2x+1$ to each possible value of $X$ gives

$$
2(-1)+1=-1, \qquad 2(0)+1=1, \qquad 2(3)+1=7.
$$

Thus, the possible values of $Y$ are $\{-1,1,7\}$.

</div>
</details>

**Exercise 4.6**

Two fair four-sided dice are rolled, with faces numbered $1$ through $4$. Let $X$ be the larger result.

<ol type="1">
  <li>List the possible values of $X$.</li>
  <li>Which value is most likely?</li>
  <li>Which value is least likely?</li>
</ol>

Explain parts (2) and (3) without listing all $16$ ordered outcomes.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The possible values are $\{1,2,3,4\}$.</li>
  <li>The most likely value is $4$. For $X=k$, both dice must be at most $k$, but they cannot both be at most $k-1$. Therefore, the number of ordered outcomes is

  $$
  k^2-(k-1)^2=2k-1.
  $$

  These counts increase as $k$ increases.</li>
  <li>The least likely value is $1$, because it has the smallest count of ordered outcomes in the same calculation.</li>
</ol>

</div>
</details>


**Exercise 4.7**

Six light bulbs are tested. Let $X$ be the number that fail.

<ol type="1">
  <li>Suppose the bulbs fail independently, and each fails with probability $0.1$. Does $X$ have a binomial distribution? If so, give its parameters.</li>
  <li>Suppose instead that a power surge makes all six bulbs fail with probability $0.1$ and makes none of them fail otherwise. Does $X$ have a binomial distribution? Explain.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Yes. There are six independent trials, each with two possible outcomes, and the failure probability is the same for each bulb. Thus, $X\sim\operatorname{Bin}(6,0.1)$.</li>
  <li>No. The bulb outcomes are tied together rather than independent, and $X$ can take only the values $0$ and $6$.</li>
</ol>

</div>
</details>


**Exercise 4.8**

Consider three models for a count $X$.

- Model I: $X$ is the number of successes in three independent trials, each with success probability $1/3$.
- Model II: $X=1$ with probability $1$.
- Model III: $X=3$ with probability $1/3$ and $X=0$ otherwise.

<ol type="1">
  <li>Give the possible values of $X$ under each model.</li>
  <li>Find $\mathbb E[X]$ under each model.</li>
  <li>Do the three models give the same distribution?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The possible values are $\{0,1,2,3\}$ under Model I, $\{1\}$ under Model II, and $\{0,3\}$ under Model III.</li>
  <li>Each model has expected value $1$. For Model I, $\mathbb E[X]=3(1/3)=1$. For Model II, the value is always $1$. For Model III, $\mathbb E[X]=(3)(1/3)+(0)(2/3)=1$.</li>
  <li>No. Their possible values and their probabilities are different. Equal expected values do not imply equal distributions.</li>
</ol>

</div>
</details>

**Exercise 4.9**

For an event $A$, define $I_A=1$ when $A$ occurs and $I_A=0$ otherwise. Define $I_B$ in the same way.

<ol type="1">
  <li>If $I_A+I_B\leq1$ for every outcome, what must be true about $A$ and $B$?</li>
  <li>If $I_A+I_B=1$ for every outcome, what must be true about $A$ and $B$?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The two indicators can never both equal $1$, so $A\cap B=\emptyset$.</li>
  <li>Exactly one indicator equals $1$ for every outcome. Thus, exactly one of $A$ and $B$ occurs, so $B=A^c$.</li>
</ol>

</div>
</details>


**Exercise 4.10**

Two independent fair six-sided dice are rolled, and $X$ is the larger result.

<ol type="1">
  <li>Find $\mathbb P(X\leq4)$ without finding the full pmf of $X$.</li>
  <li>Find $\mathbb P(X>4)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The event $X\leq4$ occurs exactly when both dice are at most $4$. By independence,

  $$
  \mathbb P(X\leq4)=\left(\frac46\right)^2=\frac49.
  $$</li>
  <li>Therefore,

  $$
  \mathbb P(X>4)=1-\frac49=\frac59.
  $$</li>
</ol>

</div>
</details>


**Exercise 4.11**

Let $X$ be the number of events among $A$, $B$, and $C$ that occur.

<ol type="1">
  <li>Write $X$ as a sum of indicator random variables.</li>
  <li>Suppose $A$, $B$, and $C$ are pairwise disjoint and $A\cup B\cup C=S$. What value does $X$ take?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>$$
  X=I_A+I_B+I_C.
  $$</li>
  <li>The three events form a partition of the sample space, so exactly one occurs for every outcome. Therefore, $X=1$ for every outcome.</li>
</ol>

</div>
</details>


**Exercise 4.12**

Suppose $X$ can take the values $-2$, $0$, and $2$, and let $Y=X^2$.

<ol type="1">
  <li>List the possible values of $Y$.</li>
  <li>If $Y$ is known, can $X$ always be determined? State exactly when it can and cannot.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The possible values of $Y$ are $\{0,4\}$.</li>
  <li>If $Y=0$, then $X=0$. If $Y=4$, then $X$ may be $-2$ or $2$, so $X$ cannot be determined.</li>
</ol>

</div>
</details>

</div>
</details>



## Section 5: PMFs and PDFs

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 5.1**

Suppose the only values a random variable $X$ can take are $0$, $1$, and $2$, and its pmf satisfies

$$
p(0)=0.2, \qquad p(1)=k, \qquad p(2)=0.5.
$$

Find $k$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The values of a pmf must sum to one, so

$$
0.2+k+0.5=1,
$$

which gives $k=0.3$.

</div>
</details>


**Exercise 5.2**

For each list below, determine whether it could be the complete list of probabilities for a pmf. If it cannot, state which requirement fails.

<ol type="1">
  <li>$0.2, 0.3, 0.5$.</li>
  <li>$0, 0.4, 0.6$.</li>
  <li>$-0.1, 0.5, 0.6$.</li>
  <li>$0.1, 0.1, 0.8$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Valid. All entries are nonnegative and sum to one.</li>
  <li>Valid. All entries are nonnegative and sum to one.</li>
  <li>Invalid. Although the entries sum to one, the list contains a negative probability.</li>
  <li>Valid. All entries are nonnegative and sum to one.</li>
</ol>

</div>
</details>


**Exercise 5.3**

Suppose

$$
f(x)=
\begin{cases}
c, & 0 \leq x \leq 4,\\
0, & \text{otherwise}.
\end{cases}
$$

Find $c$ so that $f$ is a pdf.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The total area under a pdf must be one. Here the area is the width $4$ times the height $c$, so $4c=1$ and $c=1/4$.

</div>
</details>


**Exercise 5.4**

Suppose $X$ has pdf

$$
f(x)=
\begin{cases}
2x, & 0 \leq x \leq 1,\\
0, & \text{otherwise}.
\end{cases}
$$

Find $\mathbb P(X \leq 1/2)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We integrate the pdf over the requested interval:

$$
\mathbb P(X \leq 1/2)=\int_0^{1/2}2x\,\mathrm dx
=\left.x^2\right|_0^{1/2}=\frac{1}{4}.
$$

</div>
</details>


**Exercise 5.5**

For each statement below, determine whether it must hold for a pdf $f$ of a continuous random variable $X$.

<ol type="1">
  <li>$f(x) \geq 0$ for every $x$.</li>
  <li>$\int_{-\infty}^{\infty} f(x)\,\mathrm dx=1$.</li>
  <li>$f(x) \leq 1$ for every $x$.</li>
  <li>$\mathbb P(X=a)=0$ for every fixed $a$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>True. A pdf must be nonnegative.</li>
  <li>True. The total area under a pdf must be one.</li>
  <li>Not necessarily true. The value of a pdf may be greater than one as long as its total area is one.</li>
  <li>True. For a continuous random variable, the probability at any one fixed value is zero.</li>
</ol>

</div>
</details>

**Exercise 5.6**

A continuous walking time $T$ has the following interval probabilities.

<table style="border-collapse: collapse; margin: 1rem auto;">
  <tr>
    <th style="border: 1px solid black; padding: 6px;">Interval</th>
    <th style="border: 1px solid black; padding: 6px;">$0\leq T<2$</th>
    <th style="border: 1px solid black; padding: 6px;">$2\leq T<5$</th>
    <th style="border: 1px solid black; padding: 6px;">$5\leq T\leq10$</th>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">Probability</td>
    <td style="border: 1px solid black; padding: 6px;">$0.30$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.45$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.25$</td>
  </tr>
</table>

<ol type="1">
  <li>Find $\mathbb P(T<5)$.</li>
  <li>Can the table alone determine $\mathbb P(3<T<4)$?</li>
  <li>Now suppose that, conditional on $T$ lying in any listed interval, $T$ is uniform on that interval. Find $\mathbb P(3<T<4)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>$\mathbb P(T<5)=0.30+0.45=0.75$.</li>
  <li>No. The table gives the total probability in $[2,5)$ but does not say how that probability is distributed within the interval.</li>
  <li>The interval $[2,5)$ has width $3$, so its density height is $0.45/3=0.15$. The interval $(3,4)$ has width $1$, so its probability is $0.15$.</li>
</ol>

</div>
</details>


**Exercise 5.7**

Suppose $T$ is uniform on $[0,10]$.

<ol type="1">
  <li>Find $\mathbb P(T=4)$.</li>
  <li>If $T$ is rounded to the nearest whole number, find the probability that the recorded value is $4$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Because $T$ is continuous, $\mathbb P(T=4)=0$.</li>
  <li>The recorded value is $4$ when $3.5\leq T<4.5$. This interval has length $1$ inside an interval of length $10$, so the probability is $1/10$.</li>
</ol>

</div>
</details>


**Exercise 5.8**

Suppose

$$
f(x)=
\begin{cases}
c, & 0\leq x\leq1,\\
2c, & 1<x\leq2,\\
0, & \text{otherwise}.
\end{cases}
$$

<ol type="1">
  <li>Find $c$ so that $f$ is a pdf.</li>
  <li>Find $\mathbb P(X>1)$.</li>
  <li>Find $\mathbb P(0.5<X\leq1.5)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The total area is $c(1)+2c(1)=3c$, so $c=1/3$.</li>
  <li>$\mathbb P(X>1)=(2c)(1)=2/3$.</li>
  <li>The interval from $0.5$ to $1$ has probability $(0.5)c=1/6$, and the interval from $1$ to $1.5$ has probability $(0.5)(2c)=1/3$. Thus, $\mathbb P(0.5<X\leq1.5)=1/2$.</li>
</ol>

</div>
</details>

**Exercise 5.9**

Suppose $X$ takes only the values $0$, $1$, and $2$, and its pmf satisfies

$$
p(1)=2p(0)
\qquad\text{and}\qquad
p(2)=2p(1).
$$

Find the pmf.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Let $p(0)=c$. Then $p(1)=2c$ and $p(2)=4c$. Since the probabilities sum to one,

$$
c+2c+4c=7c=1.
$$

Therefore,

$$
p(0)=\frac17,\qquad
p(1)=\frac27,\qquad
p(2)=\frac47.
$$

</div>
</details>


**Exercise 5.10**

A nonnegative function $f$ is zero outside an interval of length $2$ and satisfies $f(x)\leq0.4$ everywhere. Can $f$ be a pdf?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Its total area is at most

$$
(2)(0.4)=0.8,
$$

but a pdf must have total area $1$.

</div>
</details>


**Exercise 5.11**

Suppose a continuous random variable $X$ has a pdf satisfying

$$
f(-x)=f(x)
$$

for every real number $x$. Find $\mathbb P(X<0)$ and $\mathbb P(X>0)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The symmetry gives equal probability on the negative and positive half-lines. Since $X$ is continuous, $\mathbb P(X=0)=0$. The two probabilities therefore sum to one, so

$$
\mathbb P(X<0)=\mathbb P(X>0)=\frac12.
$$

</div>
</details>


**Exercise 5.12**

Suppose a pdf satisfies $f(x)\leq2$ for $1\leq x\leq1.1$. What is the largest value that the given information permits for $\mathbb P(1\leq X\leq1.1)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The interval has length $0.1$, so its area under the pdf is at most

$$
(0.1)(2)=0.2.
$$

Thus, the largest permitted probability is $0.2$.

</div>
</details>

</div>
</details>



## Section 6: CDFs

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 6.1**

For each property below, state whether every CDF must satisfy it.

<ol type="1">
  <li>Its values lie between $0$ and $1$.</li>
  <li>It is nondecreasing.</li>
  <li>It approaches $1$ as $x \to \infty$.</li>
  <li>It is differentiable everywhere.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Required. Every value of a CDF is a probability, so it lies between zero and one.</li>
  <li>Required. Increasing $x$ can only add outcomes to the event $X\leq x$, so a CDF is nondecreasing.</li>
  <li>Required. A CDF approaches $1$ as $x\to\infty$.</li>
  <li>Not required. A CDF may have jumps, so it need not be differentiable everywhere.</li>
</ol>

</div>
</details>


**Exercise 6.2**

Suppose $X$ has the following pmf.

<table style="border-collapse: collapse; margin: 1rem auto;">
  <tr>
    <th style="border: 1px solid black; padding: 6px;">$x$</th>
    <th style="border: 1px solid black; padding: 6px;">$0$</th>
    <th style="border: 1px solid black; padding: 6px;">$1$</th>
    <th style="border: 1px solid black; padding: 6px;">$2$</th>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$p(x)$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.2$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.3$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.5$</td>
  </tr>
</table>

Find $F(1)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

By definition,

$$
F(1)=\mathbb P(X \leq 1)=\mathbb P(X=0)+\mathbb P(X=1)=0.2+0.3=0.5.
$$

</div>
</details>


**Exercise 6.3**

Let $X$ be integer-valued, and let $F$ be its CDF. Express $\mathbb P(X<4)$ in terms of $F$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Since $X$ is integer-valued, $X<4$ is the same event as $X\leq 3$. Therefore,

$$
\mathbb P(X<4)=\mathbb P(X\leq 3)=F(3).
$$

</div>
</details>


**Exercise 6.4**

Suppose $F(2)=0.35$ and $F(5)=0.80$. Find $\mathbb P(2<X\leq 5)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We subtract the probability accumulated through $2$ from the probability accumulated through $5$:

$$
\mathbb P(2<X\leq 5)=F(5)-F(2)=0.80-0.35=0.45.
$$

</div>
</details>


**Exercise 6.5**

Suppose the CDF of $X$ is

$$
F(x)=
\begin{cases}
0, & x<0,\\
0.2, & 0\leq x<1,\\
0.6, & 1\leq x<2,\\
1, & x\geq 2.
\end{cases}
$$

Find $p(0)$, $p(1)$, and $p(2)$. Explain why the pmf values are given by changes in the CDF rather than by the displayed CDF values themselves.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The probability at each value is the amount by which the CDF increases there. Thus, $p(0)=0.2$, $p(1)=0.6-0.2=0.4$, and $p(2)=1-0.6=0.4$. A CDF value is the total probability at or below a point, while a pmf value is only the new probability added at that point.

</div>
</details>

**Exercise 6.6**

Suppose $X$ takes only the values $0$, $1$, $2$, and $3$, and its CDF has the following values.

<table style="border-collapse: collapse; margin: 1rem auto;">
  <tr>
    <th style="border: 1px solid black; padding: 6px;">$x$</th>
    <th style="border: 1px solid black; padding: 6px;">$0$</th>
    <th style="border: 1px solid black; padding: 6px;">$1$</th>
    <th style="border: 1px solid black; padding: 6px;">$2$</th>
    <th style="border: 1px solid black; padding: 6px;">$3$</th>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$F(x)$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.30$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.65$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.90$</td>
    <td style="border: 1px solid black; padding: 6px;">$1$</td>
  </tr>
</table>

<ol type="1">
  <li>Find the pmf of $X$.</li>
  <li>Which value of $X$ is most likely?</li>
  <li>Find $F(1.5)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The pmf values are the increases in the CDF:
  $$
  p(0)=0.30,\quad
  p(1)=0.35,\quad
  p(2)=0.25,\quad
  p(3)=0.10.
  $$</li>
  <li>The most likely value is $1$, which has probability $0.35$.</li>
  <li>Since $X$ has no possible value between $1$ and $2$, $F(1.5)=F(1)=0.65$.</li>
</ol>

</div>
</details>


**Exercise 6.7**

Let $F$ be the CDF of $X$, and let $a<b$.

<ol type="1">
  <li>Express $\mathbb P(a<X\leq b)$ in terms of $F$.</li>
  <li>Express $\mathbb P(X>a)$ in terms of $F$.</li>
  <li>If $X$ is integer-valued, express $\mathbb P(2\leq X\leq5)$ in terms of $F$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>$\mathbb P(a<X\leq b)=F(b)-F(a)$.</li>
  <li>$\mathbb P(X>a)=1-F(a)$.</li>
  <li>For an integer-valued random variable,
  $$
  \mathbb P(2\leq X\leq5)=F(5)-F(1).
  $$</li>
</ol>

</div>
</details>


**Exercise 6.8**

Suppose $X$ is integer-valued and $F(2)=0.70$.

<ol type="1">
  <li>Does this imply that $\mathbb P(X=2)=0.70$?</li>
  <li>What probability does $F(2)$ represent?</li>
  <li>Write $\mathbb P(X=2)$ using values of $F$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>No.</li>
  <li>$F(2)=\mathbb P(X\leq2)=0.70$.</li>
  <li>$\mathbb P(X=2)=F(2)-F(1)$.</li>
</ol>

</div>
</details>

**Exercise 6.9**

Suppose $X\leq Y$ for every outcome. For a fixed real number $t$:

<ol type="1">
  <li>Which of the events $\{X\leq t\}$ and $\{Y\leq t\}$ is contained in the other?</li>
  <li>How are $F_X(t)$ and $F_Y(t)$ ordered?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>If $Y\leq t$, then $X\leq Y\leq t$. Therefore,

  $$
  \{Y\leq t\}\subseteq\{X\leq t\}.
  $$</li>
  <li>Taking probabilities gives

  $$
  F_Y(t)\leq F_X(t).
  $$</li>
</ol>

</div>
</details>


**Exercise 6.10**

Suppose $F(2)=0.70$ and $\mathbb P(X<2)=0.45$. Find $\mathbb P(X=2)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The event $\{X\leq2\}$ is the disjoint union of $\{X<2\}$ and $\{X=2\}$. Thus,

$$
\mathbb P(X=2)
=F(2)-\mathbb P(X<2)
=0.70-0.45
=0.25.
$$

</div>
</details>


**Exercise 6.11**

Suppose $a<b$ and $F(a)=F(b)$. Find $\mathbb P(a<X\leq b)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using the CDF difference,

$$
\mathbb P(a<X\leq b)
=F(b)-F(a)
=0.
$$

</div>
</details>


**Exercise 6.12**

Let $Y=2X+3$, and let $F_X$ be the CDF of $X$. Express the CDF $F_Y(y)$ in terms of $F_X$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Since the coefficient of $X$ is positive,

$$
\begin{split}
F_Y(y)
&=\mathbb P(Y\leq y)\\
&=\mathbb P(2X+3\leq y)\\
&=\mathbb P\left(X\leq\frac{y-3}{2}\right)\\
&=F_X\left(\frac{y-3}{2}\right).
\end{split}
$$

</div>
</details>

</div>
</details>



## Section 7: Expectation and Variance

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 7.1**

Suppose $X=0$ with probability $0.25$ and $X=2$ with probability $0.75$. Find $\mathbb E[X]$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using the definition of expectation,

$$
\mathbb E[X]=(0)(0.25)+(2)(0.75)=1.5.
$$

</div>
</details>


**Exercise 7.2**

Suppose $\mathbb E[X]=10$, $\operatorname{Var}(X)=4$, and $Y=3X-2$. Find $\mathbb E[Y]$ and $\operatorname{Var}(Y)$. Explain how multiplying by $3$ and subtracting $2$ affect these quantities.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We have

$$
\mathbb E[Y]=3\mathbb E[X]-2=28
$$

and

$$
\operatorname{Var}(Y)=3^2\operatorname{Var}(X)=9(4)=36.
$$

Multiplying by $3$ multiplies the mean by $3$ and the variance by $9$. Subtracting $2$ decreases the mean by $2$ but does not change the variance.

</div>
</details>


**Exercise 7.3**

Let $Y=X+5$. Determine how this transformation changes the mean, variance, and standard deviation.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Adding a constant shifts every value without changing the spread. Thus,

$$
\mathbb E[Y]=\mathbb E[X]+5, \qquad
\operatorname{Var}(Y)=\operatorname{Var}(X), \qquad
\operatorname{SD}(Y)=\operatorname{SD}(X).
$$

</div>
</details>


**Exercise 7.4**

Random variables $X$ and $Y$ both have mean $5$.

- $X$ is $0$ or $10$, each with probability $1/2$.
- $Y$ is $4$ or $6$, each with probability $1/2$.

Which random variable has the larger standard deviation? Explain without performing a full variance calculation.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

$X$ has the larger standard deviation. The values of $X$ are five units away from the common mean, while the values of $Y$ are only one unit away.

</div>
</details>


**Exercise 7.5**

Suppose $\mathbb E[X]=2$ and $\operatorname{Var}(X)=5$. Find $\mathbb E[X^2]$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using

$$
\operatorname{Var}(X)=\mathbb E[X^2]-\left(\mathbb E[X]\right)^2,
$$

we get

$$
\mathbb E[X^2]=\operatorname{Var}(X)+\left(\mathbb E[X]\right)^2=5+2^2=9.
$$

</div>
</details>

**Exercise 7.6**

Consider three random variables.

- $X=3$ with probability $1$.
- $Y=0$ or $6$, each with probability $1/2$.
- $Z\sim\operatorname{Bin}(6,1/2)$.

<ol type="1">
  <li>Show that all three have expected value $3$.</li>
  <li>Find their variances.</li>
  <li>Order the variables from smallest to largest variance.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>$$
  \mathbb E[X]=3,\qquad
  \mathbb E[Y]=(0)(1/2)+(6)(1/2)=3,\qquad
  \mathbb E[Z]=6(1/2)=3.
  $$</li>
  <li>$$
  \operatorname{Var}(X)=0,\qquad
  \operatorname{Var}(Y)=9,\qquad
  \operatorname{Var}(Z)=6(1/2)(1/2)=\frac32.
  $$</li>
  <li>$$
  \operatorname{Var}(X)<\operatorname{Var}(Z)<\operatorname{Var}(Y).
  $$</li>
</ol>

</div>
</details>


**Exercise 7.7**

A room has space for $9$ people. Suppose the expected number of people who arrive is $9$. Does this guarantee that the room will never be too small?

Give a random variable with expected value $9$ that is greater than $9$ with positive probability.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. For example, let $N=8$ with probability $1/2$ and $N=10$ with probability $1/2$. Then

$$
\mathbb E[N]=(8)(1/2)+(10)(1/2)=9,
$$

but

$$
\mathbb P(N>9)=\mathbb P(N=10)=\frac12.
$$

An expected value does not guarantee that the random variable always equals that value.

</div>
</details>


**Exercise 7.8**

A game pays $3X$ dollars and costs $5$ dollars to play. Suppose $\mathbb E[X]=2$.

<ol type="1">
  <li>Find the expected net winnings.</li>
  <li>What entry price would make the expected net winnings equal to $0$?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Let $W=3X-5$ be the net winnings for the stated entry price.

  $\mathbb E[W]=3\mathbb E[X]-5=3(2)-5=1$, so the expected net winnings are $1$ dollar.</li>
  <li>If the entry price is $c$, the expected net winnings are $3\mathbb E[X]-c=6-c$. They equal $0$ when $c=6$, so the entry price is $6$ dollars.</li>
</ol>

</div>
</details>

**Exercise 7.9**

Suppose $\mathbb E[X]=3$ and $\mathbb E[Y]=-1$. Find

$$
\mathbb E[4X-2Y+5].
$$

Does the calculation require $X$ and $Y$ to be independent?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Linearity of expectation gives

$$
\mathbb E[4X-2Y+5]
=4\mathbb E[X]-2\mathbb E[Y]+5
=4(3)-2(-1)+5
=19.
$$

Independence is not required for linearity of expectation.

</div>
</details>


**Exercise 7.10**

There are eight events, each with probability $1/4$. Let $N$ be the number of these events that occur. Find $\mathbb E[N]$. The events do not have to be independent.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Let $I_j$ be $1$ when event $j$ occurs and $0$ otherwise. Then

$$
N=I_1+\cdots+I_8.
$$

Each indicator has expectation $1/4$, so linearity gives

$$
\mathbb E[N]
=\sum_{j=1}^{8}\mathbb E[I_j]
=8\left(\frac14\right)
=2.
$$

No independence assumption is needed.

</div>
</details>


**Exercise 7.11**

Suppose $X_1,\ldots,X_4$ are independent, each with mean $6$ and variance $9$. Let

$$
M=\frac{X_1+\cdots+X_4}{4}.
$$

Find $\mathbb E[M]$ and $\operatorname{Var}(M)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

By linearity of expectation,

$$
\mathbb E[M]
=\frac{1}{4}\sum_{j=1}^{4}\mathbb E[X_j]
=\frac{1}{4}(4)(6)
=6.
$$

Independence makes the variances of the four terms additive. Therefore,

$$
\operatorname{Var}(M)
=\frac{1}{16}\sum_{j=1}^{4}\operatorname{Var}(X_j)
=\frac{1}{16}(4)(9)
=\frac94.
$$

</div>
</details>


**Exercise 7.12**

Suppose $\mathbb E[X]=4$ and $\mathbb E[X^2]<\infty$. Find the smallest possible value of $\mathbb E[X^2]$. When is this value attained?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Since variance is nonnegative,

$$
\mathbb E[X^2]
=\operatorname{Var}(X)+\left(\mathbb E[X]\right)^2
\geq4^2
=16.
$$

Equality holds exactly when $\operatorname{Var}(X)=0$, which means that $X=4$ with probability $1$.

</div>
</details>


**Exercise 7.13**

Assume the relevant expectations are finite. For each condition, compare $\mathbb E[X^2]$ with $\mathbb E[X]$.

<ol type="1">
  <li>$0\leq X\leq1$ for every outcome.</li>
  <li>$X$ takes only nonnegative integer values.</li>
  <li>No restriction is placed on the values of $X$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>For $0\leq X\leq1$, we have $X^2\leq X$ for every outcome. Therefore,
  $$
  \mathbb E[X^2]\leq\mathbb E[X].
  $$</li>
  <li>For every nonnegative integer $x$, $x^2\geq x$. Therefore,
  $$
  \mathbb E[X^2]\geq\mathbb E[X].
  $$</li>
  <li>Neither ordering is guaranteed. If $X=1/2$ with probability $1$, then $\mathbb E[X^2]=1/4<1/2=\mathbb E[X]$. If $X=2$ with probability $1$, then $\mathbb E[X^2]=4>2=\mathbb E[X]$.</li>
</ol>

</div>
</details>


**Exercise 7.14**

For each pair of stated moments, determine whether such a random variable can exist.

<ol type="1">
  <li>$\mathbb E[X]=3$ and $\mathbb E[X^2]=8$.</li>
  <li>$\mathbb E[X]=3$ and $\mathbb E[X^2]=9$.</li>
</ol>

If the second pair is possible, determine what it implies about $X$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>This pair is impossible because it would give
  $$
  \operatorname{Var}(X)
  =\mathbb E[X^2]-\left(\mathbb E[X]\right)^2
  =8-9
  =-1,
  $$
  but variance cannot be negative.</li>
  <li>This pair is possible, but it gives
  $$
  \operatorname{Var}(X)=9-9=0.
  $$
  Therefore, $X=3$ with probability $1$.</li>
</ol>

</div>
</details>

</div>
</details>

-->



## Section 8: Joint Distributions

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 8.1 \***

The joint pmf of $X$ and $Y$ is given below. Find $k$.

<table style="border-collapse: collapse; margin: 1rem auto;">
  <tr>
    <th style="border: 1px solid black; padding: 6px;"></th>
    <th style="border: 1px solid black; padding: 6px;">$Y=0$</th>
    <th style="border: 1px solid black; padding: 6px;">$Y=1$</th>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$X=0$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.1$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.2$</td>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$X=1$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.3$</td>
    <td style="border: 1px solid black; padding: 6px;">$k$</td>
  </tr>
</table>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

All entries in a joint pmf must sum to one, so

$$
0.1+0.2+0.3+k=1,
$$

which gives $k=0.4$.

</div>
</details>


**Exercise 8.2 \***

The joint pmf of $X$ and $Y$ is given below.

<table style="border-collapse: collapse; margin: 1rem auto;">
  <tr>
    <th style="border: 1px solid black; padding: 6px;"></th>
    <th style="border: 1px solid black; padding: 6px;">$Y=0$</th>
    <th style="border: 1px solid black; padding: 6px;">$Y=1$</th>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$X=0$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.2$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.3$</td>
  </tr>
  <tr>
    <td style="border: 1px solid black; padding: 6px;">$X=1$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.1$</td>
    <td style="border: 1px solid black; padding: 6px;">$0.4$</td>
  </tr>
</table>

Find $\mathbb P(X=1)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We add the probabilities for all outcomes with $X=1$:

$$
\mathbb P(X=1)=\mathbb P(X=1,Y=0)+\mathbb P(X=1,Y=1)=0.1+0.4=0.5.
$$

</div>
</details>


**Exercise 8.3 \***

Suppose $\mathbb P(X=1,Y=1)=0.4$ and $\mathbb P(Y=1)=0.7$. Find $\mathbb P(X=1 \,|\, Y=1)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The probability that $Y=1$ is given as $0.7$, so

$$
\mathbb P(X=1 \,|\, Y=1)
=\frac{\mathbb P(X=1,Y=1)}{\mathbb P(Y=1)}
=\frac{0.4}{0.7}
=\frac{4}{7}.
$$

</div>
</details>


**Exercise 8.4 \***

Suppose $X$ and $Y$ have joint pdf

$$
f(x,y)=
\begin{cases}
c, & 0\leq x\leq 1 \text{ and } 0\leq y\leq 1,\\
0, & \text{otherwise}.
\end{cases}
$$

<ol type="1">
  <li>Find $c$.</li>
  <li>Find $\mathbb P(X\leq 1/2, Y\leq 1/2)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The full square has area one, so the density must have height $c=1$ for the total probability to equal one.</li>
  <li>Within the support, the event $X\leq 1/2$ and $Y\leq 1/2$ is a square with area

  $$
  \left(\frac{1}{2}\right)\left(\frac{1}{2}\right)=\frac{1}{4}.
  $$

  Since the density is $1$ on this square, the probability is also $1/4$.</li>
</ol>

</div>
</details>

**Exercise 8.5 \***

Let $X$ be equally likely to be $0$ or $1$. Consider three models for $Y$.

- Model I: $Y=X$.
- Model II: $Y=1-X$.
- Model III: Each of the four pairs $(0,0)$, $(0,1)$, $(1,0)$, and $(1,1)$ is equally likely to be $(X,Y)$.

<ol type="1">
  <li>Find the marginal distribution of $Y$ in each model.</li>
  <li>Find $\mathbb P(X=1,Y=1)$ in each model.</li>
  <li>In which model are $X$ and $Y$ independent?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>In every model, $\mathbb P(Y=0)=\mathbb P(Y=1)=1/2$.</li>
  <li>The probabilities are $1/2$ in Model I, $0$ in Model II, and $1/4$ in Model III.</li>
  <li>Only Model III gives independence. Models I and II have the same marginal distributions as Model III, but the relationship between $X$ and $Y$ is different.</li>
</ol>

</div>
</details>


**Exercise 8.6 \***

Suppose $X$ and $Y$ are independent and each is uniform on $[0,1]$.

<ol type="1">
  <li>Find $\mathbb P(X=Y)$.</li>
  <li>Find $\mathbb P(X<Y)$.</li>
  <li>Find $\mathbb P(X>Y)$.</li>
</ol>

You shouldn't need to use a double integral.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>The diagonal $X=Y$ has probability zero because $X$ and $Y$ are jointly continuous, so $\mathbb P(X=Y)=0$.</li>
  <li>Because $X$ and $Y$ are independent and have the same uniform distribution, their joint distribution is unchanged when $X$ and $Y$ are exchanged. Therefore, the events $X<Y$ and $X>Y$ have equal probability. Their joint distribution is continuous, so $\mathbb P(X=Y)=0$. The two strict inequalities therefore share the total probability equally:

  $$
  \mathbb P(X<Y)=\frac12.
  $$</li>
  <li>By the same symmetry, $\mathbb P(X>Y)=1/2$.</li>

</ol>

</div>
</details>

**Exercise 8.7 \***

Let $X$ take the values $-1$, $0$, and $1$, each with probability $1/3$, and let $Y=X^2$.

<ol type="1">
  <li>Find $\operatorname{Cov}(X,Y)$.</li>
  <li>Determine whether
  $$
  \operatorname{Var}(X+Y)
  =\operatorname{Var}(X)+\operatorname{Var}(Y).
  $$</li>
  <li>Are $X$ and $Y$ independent?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Symmetry gives $\mathbb E[X]=\mathbb E[X^3]=0$. Since $XY=X^3$,

  $$
  \operatorname{Cov}(X,Y)
  =\mathbb E[XY]-\mathbb E[X]\mathbb E[Y]=0.
  $$</li>
  <li>The variance of a sum is the sum of the variances plus twice the covariance. Because the covariance is zero here, $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$.</li>
  <li>However, $X$ and $Y$ are not independent. Knowing that $Y=0$ tells us that $X=0$, whereas without that information $X$ can also be $-1$ or $1$.</li>
</ol>

</div>
</details>


**Exercise 8.8 \***

Two rectangles have the same area and lie inside the region where a joint pdf is positive. Must they have the same probability? Explain which additional condition would make the conclusion valid.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Probability depends on both area and density. A rectangle in a part of the distribution with larger density can have more probability even when its area is unchanged.

Constant density suffices.

</div>
</details>


**Exercise 8.9 \***

The pairs $(0,1)$, $(1,2)$, and $(2,0)$ are equally likely to be $(X,Y)$. Both $X$ and $Y$ are uniform on $\{0,1,2\}$. Is $\mathbb P(X<Y)=\mathbb P(Y<X)$? Explain how the difference between marginal and joint pmfs can help answer this question.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The first two pairs have $X<Y$, while only the third has $Y<X$. Thus, the probabilities are $2/3$ and $1/3$.

The marginal pmfs tell us only how $X$ and $Y$ behave separately. Just because each is marginally uniform on $\{0, 1, 2\}$ does *not* mean that, jointly, their probabilities are uniform over all such possible pairs.

</div>
</details>


**Exercise 8.10 \***

Suppose $X$ and $Y$ are nonnegative and $\mathbb P(X+Y\leq1)=1$. Can both $\mathbb P(X>0.6)$ and $\mathbb P(Y>0.6)$ be positive? Can $\mathbb P(X>0.6,Y>0.6)$ be positive?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes, the individual probabilities can both be positive. For example, suppose that the joint distribution assigns equal probability to $(0.8,0.1)$ and $(0.1,0.8)$.

The joint probability must be zero. If both coordinates exceeded $0.6$, their sum would be $1.2$, contradicting the requirement that $X + Y \leq 1$ with probability 1.

</div>
</details>


**Exercise 8.11 \***

A proposed joint pdf $f_{X,Y}(x, y)$ equals $0.8$ on a rectangle $A$ of area $2$, and the density outside this rectangle has not yet been given. What sorts of functions could be the density outside the rectangle?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No function could be defined over $\mathbb R^2$ outside this rectangle to make the resulting piecewise function a valid joint pdf. This is because the probability in the rectangle alone is

$$
\mathbb P((X, Y) \in A) = (0.8)(2)=1.6.
$$

The density cannot be defined to be negative outside the rectangle.


</div>
</details>


**Exercise 8.12 \***

Is the statement $1-F_{X,Y}(a,b)=\mathbb P(X>a,Y>b)$ true or false?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The statement is false. The complement of $\{X\leq a,Y\leq b\}$ is the event that at least one of $X, Y$ exceeds its threshold ($a$ and $b$, respectively).

We must also remove $\{X\leq a\}$ and $\{Y\leq b\}$, then add back their overlap:

$$
\mathbb P(X>a,Y>b)=1-F_X(a)-F_Y(b)+F_{X,Y}(a,b).
$$

Again, this is property (v) of [Proposition](#proposition:joint-cdf-properties).

</div>
</details>


**Exercise 8.13 \***

Two pairs of variables have the same positive covariance. In the first pair, both standard deviations are twice the corresponding standard deviations in the second pair. Which pair has the larger correlation, and by what factor?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The second pair has four times the correlation of the first. Correlation divides covariance by the product of the two standard deviations. The first pair has the same numerator but a denominator four times as large.

</div>
</details>


**Exercise 8.14 \***

Suppose that, for random variables $(X, Y)$, they take the values $(1,-1)$ and $(-1,1)$ with probability $0.4$, $(0.5, -0.5)$ and $(-0.5, 0.5)$ with probability $0.05$, and $(4,4)$ and $(-4,-4)$ also with probability $0.05$. Most of the pairs listed here have opposite signs. Is the covariance necessarily negative?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. We can calculate that&mdash;or just observe that, by symmetry, it must be true that&mdash;we have $\mathbb E[X]=\mathbb E[Y]=0$. The opposite-sign pairs contribute a total of $-0.825$ to $\mathbb E[XY]$. The same-sign pairs have a product of $16$ and, with the probabiliaties both being $0.05$, contributes a total of $1.6$. Therefore,

$$
\operatorname{Cov}(X,Y)=\mathbb E[XY]=-0.825+1.6=0.775>0.
$$

In this case, the magnitude of $4 \cdot 4$ outweights the opposite-sign pairs having larger probability.

</div>
</details>



**Exercise 8.15 \***

The only possible pairs $(X,Y)$ are $(0,0)$, $(1,0)$, $(1,1)$, and $(2,1)$, with probabilities $0.30$, $0.25$, $0.25$, and $0.20$, respectively. The most probable pair has $X=0$. Is the probability that $X = 0$ therefore larger than $\mathbb P(X = 1)$ and $\mathbb P(X = 2)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Although $(0,0)$ is the most probable pair, the value $X=1$ occurs in two pairs. Their probabilities add to $0.50$, which exceeds $\mathbb P(X=0)=0.30$.

</div>
</details>


**Exercise 8.16 \*\***

A proposed joint CDF has the values

$$
F_{X,Y}(0,0)=0.2,\quad F_{X,Y}(1,0)=0.5,\quad
F_{X,Y}(0,1)=0.6,\quad F_{X,Y}(1,1)=0.8.
$$

Note that each displayed value increases when either input increases. Can we conclude that this is a valid joint cdf?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No, this is not a valid joint cdf. Using property (v) of [Proposition](#proposition:joint-cdf-properties), the probability of the rectangle $0<X\leq1$, $0<Y\leq1$ would be

$$
0.8-0.5-0.6+0.2=-0.1.
$$

The probability cannot be negative.

</div>
</details>


**Exercise 8.17 \*\***

The joint pdf of $X$ and $Y$ is constant on the rectangle $0<x<2$, $0<y<1$ and zero elsewhere. Without integrating, find $\mathbb P(X+2Y<2)$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The line $x+2y=2$ joins $(2,0)$ to $(0,1)$ and divides the rectangle into two triangles of equal area. A constant density assigns equal probability to regions of equal area. The line itself has probability zero, so

$$
\mathbb P(X+2Y<2)=\frac12.
$$

</div>
</details>


**Exercise 8.18 \*\***

For discrete $X$ and $Y$, suppose $p_{X,Y}(x,y)=p_{X,Y}(-x,-y)$ for every pair. Without finding either marginal distribution, determine $\mathbb E[X-Y]$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Each pair $(x,y)$ has the same probability as $(-x,-y)$. The corresponding values of $X-Y$ are $x-y$ and $-(x-y)$, so the corresponding terms in the expectation will cancel each other out. A pair at $(0,0)$ contributes zero. Therefore,

$$
\mathbb E[X-Y]=0.
$$

</div>
</details>



**Exercise 8.19 \*\***

Suppose $p_{X,Y}(x,y)=p_{X,Y}(y,x)$ for every pair, and $\mathbb P(X=Y)=0.2$. Find $\mathbb P(X>Y)$ without calculating any individual table entries.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Exchanging the coordinates matches each pair with $X>Y$ to an equally probable pair with $X<Y$. These two events therefore have equal probabilities. Together they have probability $1-0.2=0.8$, giving

$$
\mathbb P(X>Y)=0.4.
$$

The probability of a tie must be removed before dividing by two.

</div>
</details>


**Exercise 8.20 \*\***

Suppose $\operatorname{Var}(X+Y)<\operatorname{Var}(X-Y)$. What does this reveal about the sign of $\operatorname{Cov}(X,Y)$? Does it tell you which individual variable has the larger variance?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Using property (iii) of [Proposition](#proposition:covariance-properties), subtracting the two variance formulas gives

$$
\operatorname{Var}(X+Y)-\operatorname{Var}(X-Y)
=4\operatorname{Cov}(X,Y).
$$

The left side is negative, so the covariance is negative. The individual variances cancel in this comparison, so we are not able to compare $\operatorname{Var}(X)$ and $\operatorname{Var}(Y)$.

</div>
</details>



**Exercise 8.21 \*\*\***

Suppose $F_{X,Y}(a,b)=F_X(a)=0.7$. A student concludes that $Y\leq b$ with probability $1$. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Take the example that $a = 2, b = 3$ and $(X, Y)$ takes values $(0, 0), (1, 2), (2, 2), (3, 4)$ with probabilities $0.2, 0.3, 0.2, 0.3$, respectively. Then the probability that $X \leq 2$ and $Y \leq 3$ is the probability that $(X, Y)$ takes values $(0, 0)$, $(1, 2)$, or $(2, 2)$, which is $0.7$. The probability that $X \leq 2$ is also the probability that $(X, Y)$ takes values $(0, 0)$, $(1, 2)$, or $(2, 2)$, which is still $0.7$. The probability that $Y \leq 3$ is nevertheless not 1, since $(X, Y)$ takes value $(3, 4)$ with positive probability.

</div>
</details>


**Exercise 8.22 \*\*\***

You know $F_{X,Y}(t,t)$ for every real $t$. Which of $\max(X,Y)$ and $\min(X,Y)$ has a distribution that you can immediately determine? Does this information also then determine the joint distribution?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It gives the distribution of the maximum, because

$$
\mathbb P(\max(X,Y)\leq t)=\mathbb P(X\leq t,Y\leq t)=F_{X,Y}(t,t).
$$

It does not determine the full joint distribution. In a simple example, suppose that $X$ takes values $0$ and $1$ with equal probabilities and $Y$ takes values $1$, $2$ with equal probabilities. Then $\max\{X, Y\} = Y$. Now suppose the reverse: $Y$ takes values $0$ and $1$ with equal probabilities and $X$ takes values $1$, $2$ with equal probabilities. Then $\max\{X, Y\} = X$. In either of these two cases, the max has the same distribution. The joint distributions are different.

</div>
</details>


</div>
</details>



## Section 9: Marginal Distributions

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 9.1 \***

A joint probability table records $X$ and a category $Y$. One category of $Y$ is then split into two more detailed categories, with each original cell divided between the new columns. Must the marginal distribution of $X$ change?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Within each row, the two new probabilities add to the original cell probability. The row total is therefore unchanged. Since that total is $p_X(x)$, the distribution of $X$ stays the same.

</div>
</details>


**Exercise 9.2 \***

For discrete $X$ and $Y$, suppose $p_X(2)=0$. Could one of the joint probabilities $p_{X,Y}(2,y)$ be positive and be canceled by other entries in the row?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Every entry in a joint pmf is nonnegative, and

$$
p_X(2)=\sum_y p_{X,Y}(2,y)=0.
$$

The positive probabilities cannot be canceled out by negative probabilities.

</div>
</details>


**Exercise 9.3 \***

A student writes

$$
f_X(x)=\int_{-\infty}^{\infty}f_{X,Y}(x,y)\,\mathrm dx.
$$

Explain the error without performing any integration.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The integral removes $x$, so its result is a function of $y$, not a function of $x$. The expression on the right is $f_Y(y)$.

To obtain $f_X(x)$, we must keep $x$ fixed and integrate over $y$. 

</div>
</details>


**Exercise 9.4 \***

You know the marginal distributions of $X$ and $Y$ but not their joint distribution. Which of the following expectations can always be determined from this information?

<ol type="1">
  <li>$\mathbb E[X^2+3Y]$.</li>
  <li>$\mathbb E[XY]$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>It can be determined because
  $$
  \mathbb E[X^2+3Y]=\mathbb E[X^2]+3\mathbb E[Y].
  $$
  Each term uses only one marginal distribution.
  No independence assumption is needed for the first calculation.</li>
  <li>It cannot always be determined. If $X$ and $Y$ are not independent, the expectations don't factor, and we cannot calculate it. For example, independent $X, Y \sim \mathcal N(0, 1)$ and $X \sim \mathcal N(0, 1)$ and $Y = X$ produce very different $\mathbb E[XY]$.</li>
</ol>

</div>
</details>


**Exercise 9.5 \***

Two models have the same marginal distributions for $X$ and $Y$. Must they give the same $\mathbb E[X-Y]$? Must they give the same $\operatorname{Var}(X-Y)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The expectations must agree because $\mathbb E[X-Y]=\mathbb E[X]-\mathbb E[Y]$.

The variances need not agree because

$$
\operatorname{Var}(X-Y)
=\operatorname{Var}(X)+\operatorname{Var}(Y)-2\operatorname{Cov}(X,Y).
$$

The individual variances are fixed by the marginals, but the covariance can change with the joint distribution.

</div>
</details>



**Exercise 9.6 \***

You are told that $X\sim\mathcal N(0,1)$ and $Y\sim\mathcal N(0,1)$. Must $X+Y\sim\mathcal N(0,2)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The statements specify the two marginal distributions but do not specify their relationship. If $Y=X$, then $X+Y=2X$ has variance $4$. If $Y=-X$, the sum is always zero.

If $X$ and $Y$ were independent, their sum would be normal, with mean $0$ and variance $2$.

</div>
</details>


**Exercise 9.7 \***

A researcher replaces every recorded value of $Y$ by $|Y|$ while retaining the same observations of $X$. Is the marginal distribution of $X$ given the joint of $X, |Y|$ different than that given the joint of $X, Y$? Can the marginal distribution of $Y$ always be recovered from that of $|Y|$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The marginal distribution of $X$ is unchanged because no observations of $X$ are added, removed, or altered.

The original distribution of $Y$ cannot always be recovered. For example, a variable always equal to $1$ and a variable always equal to $-1$ both have absolute value always equal to $1$. Taking the absolute value loses information about the sign in this example.

</div>
</details>


**Exercise 9.8 \***

Given valid marginal pmfs $p_X$ and $p_Y$, a student constructs

$$
p_{X,Y}(x,y)=p_X(x)p_Y(y).
$$

Does this always produce a joint pmf with the specified marginals?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It always produces a valid joint pmf. Its entries are nonnegative, its total is one, and summing over $y$ gives

$$
\sum_y p_X(x)p_Y(y)=p_X(x).
$$

In particular, this would be the joint pmf if $X$ and $Y$ are independent.

</div>
</details>


**Exercise 9.9 \***

For discrete variables, suppose $p_X(x)>0$ and $p_Y(y)>0$. Must $p_{X,Y}(x,y)>0$? Give an example or explain why it must hold.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It need not hold. Suppose $(X,Y)$ is equally likely to be $(1,2)$ or $(2,1)$. Then both variables can equal $1$, but they can never both equal $1$ together:

$$
p_X(1)=p_Y(1)=\frac12,
\qquad p_{X,Y}(1,1)=0.
$$

Positive marginal probabilities say that each value occurs somewhere, not that the two values occur in the same pair.

</div>
</details>


**Exercise 9.10 \***

Suppose $X$ and $Y$ have the same marginal distribution. For a fixed function $g$, must $\mathbb E[g(X)-g(Y)]=0$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The expectation is indeed zero. Applying the same function to variables with the same distribution gives the same expected value, so

$$
\mathbb E[g(X)-g(Y)]=\mathbb E[g(X)]-\mathbb E[g(Y)]=0.
$$

</div>
</details>


**Exercise 9.11 \***

Suppose $a<b$ and $F_X(a)=F_X(b)$. What can you conclude about $\mathbb P(a<X\leq b,Y\in A)$ for any set $A$ of possible values of $Y$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It must be zero. The marginal equality gives

$$
\mathbb P(a<X\leq b)=F_X(b)-F_X(a)=0.
$$

The set $A$ chosen doesn't matter, the probability is still zero.

</div>
</details>


**Exercise 9.12 \*\***

Usually, two marginal distributions do not determine a joint distribution. Suppose instead that $Y=5$ with probability $1$ and the distribution of $X$ is known. Is any further information needed to determine the joint distribution?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Every pair must have second coordinate $5$. The probability that $X$ lies in any set $A$ and $Y=5$ is exactly $\mathbb P(X\in A)$.

Since $Y$ is a given constant, there is no additional joint information needed to determine the joint distribution completely.

Alternatively, we can claim that, since constants are independent of all random variables, it is independent of $X$, and hence knowing the marginals gives us the joint distribution, which is just the product of the marginals.

</div>
</details>



**Exercise 9.13 \*\***

Suppose $X\leq Y$ with probability $1$. Which inequality must hold for every $t$: $F_X(t)\leq F_Y(t)$ or $F_X(t)\geq F_Y(t)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We must have $F_X(t)\geq F_Y(t)$. Whenever $Y\leq t$, the inequality $X\leq Y$ also gives $X\leq t$. Thus,

$$
\{Y\leq t\}\subseteq\{X\leq t\},
$$

and monotonicity of probability proves the claim.

</div>
</details>


**Exercise 9.14 \*\*\***

A joint pdf is constant on the triangle $0<x<y<1$ and zero elsewhere. Without evaluating integrals, explain whether $f_X(x)$ increases or decreases on $(0,1)$, and whether $f_Y(y)$ increases or decreases there.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

For fixed $x$, the allowed values of $y$ range from $x$ to $1$. This interval has length $1-x$, which decreases as $x$ increases. Therefore, $f_X(x)$ decreases&mdash;the density is constant and the nonzero range we integrate over is shrinking.

For fixed $y$, the allowed values of $x$ range from $0$ to $y$. This interval has length $y$, which increases as $y$ increases. Therefore, $f_Y(y)$ increases.
</div>
</details>


**Exercise 9.15 \*\*\***

A point $(X,Y)$ is chosen with constant density inside the disk $x^2+y^2<1$. Is $X$ uniform on $(-1,1)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Near $x=0$, a vertical slice through the disk is long. Near $x=-1$ or $x=1$, it is short. Again, integrating a constant joint density over a smaller nonzero region means that the marginal density is smaller.

</div>
</details>


**Exercise 9.16 \*\*\***

You know only the marginal distributions of $X$ and $Y$. Can you determine

$$
\mathbb E[\max(X,Y)]+\mathbb E[\min(X,Y)]
$$

even if neither expectation can be determined separately?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes. For every pair of numbers, the larger plus the smaller equals their sum:

$$
\max(X,Y)+\min(X,Y)=X+Y.
$$

Taking expectations gives

$$
\mathbb E[\max(X,Y)]+\mathbb E[\min(X,Y)]
=\mathbb E[X]+\mathbb E[Y].
$$

The right side is completely determined by the marginals, regardless of the relationship between $X$ and $Y$.

</div>
</details>



**Exercise 9.17 \*\*\***

Suppose $X\leq Y$ with probability $1$ and $X$ and $Y$ have the same marginal distribution. Could $\mathbb P(X<Y)$ be positive?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Equal marginal distributions give equal expectations, so

$$
\mathbb E[Y-X]=\mathbb E[Y]-\mathbb E[X]=0.
$$

But $Y-X$ is nonnegative. If it were strictly positive with positive probability, its expectation would be positive. Therefore, $Y-X=0$ with probability $1$.

</div>
</details>


**Exercise 9.18 \*\*\***

Two joint models have exactly the same marginal distribution for $X$ but different distributions for $Y$. A procedure chooses one model at random and then draws a pair. Can changing the probabilities used to choose the model change the marginal distribution of $X$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. For any event involving only $X$, both models assign the same probability. A weighted average of two identical probabilities is that same probability, regardless of the weights.

The distribution of $Y$ and the relationship between $X$ and $Y$ may change, but the distribution of $X$ does not.

</div>
</details>


</div>
</details>



## Section 10: Conditional Distributions

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 10.1 \***

You are given the full conditional pmf $p_{Y\mid X}(y\mid x)$ for every possible $x$. Does this determine the probability $(X, Y)$ takes value $(x,y)$? What additional distribution could be used to determine the joint distribution?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The conditional pmfs describe the distribution within each group, but not the sizes of the groups. Different group probabilities can produce different joint distributions while leaving all these conditional pmfs unchanged.

Obtaining the marginal pmf of $X$ is sufficient, because

$$
p_{X,Y}(x,y)=p_{Y\mid X}(y\mid x)p_X(x).
$$

</div>
</details>


**Exercise 10.2 \***

Suppose $\mathbb P(X=1)=0.25$, $\mathbb P(Y=1)=0.5$, and $\mathbb P(Y=1\mid X=1)=0.8$. Does conditioning on $Y=1$ increase or decrease the probability that $X=1$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It raises the probability. The outcome $Y=1$ is more common in the group $X=1$ than in the population as a whole, so selecting outcomes with $Y=1$ increases the representation of that group.

By Bayes' rule,

$$
\mathbb P(X=1\mid Y=1)=\frac{0.8}{0.5}(0.25)=0.4>0.25.
$$

</div>
</details>


**Exercise 10.3 \***

A table has rows indexed by $X$ and columns indexed by $Y$. Each entry is divided by its column total. A student labels the result $p_{Y\mid X}(y\mid x)$. What is the correct interpretation, and over which variable should the resulting probabilities sum to one?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The result is $p_{X\mid Y}(x\mid y)$. Dividing by a column total fixes the value of $Y = y$.

Within each column, the probabilities sum to one over the possible values of $X$. To obtain $p_{Y\mid X}(y\mid x)$ instead, each entry would be divided by its row total.

</div>
</details>


**Exercise 10.4 \***

For discrete variables, must $p_{Y\mid X}(y\mid x)\geq p_{X,Y}(x,y)$ whenever $p_X(x)>0$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The discrete inequality holds because the joint probability is divided by $p_X(x)$, a number in $(0,1]$.

</div>
</details>


**Exercise 10.5 \*\***

Suppose $X$ takes the values $0$ and $1$, and

$$
\mathbb P(Y=1\mid X=0)=0.8,\qquad
\mathbb P(Y=1\mid X=1)=0.7.
$$

A student rejects these values because they sum to more than one. Is the objection valid?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. These probabilities describe different selected groups. For a fixed value of $X$, probabilities must sum to one over all possible values of $Y$. There is no requirement that probabilities of the same value of $Y$ sum to one across different conditions.

</div>
</details>

**Exercise 10.6 \*\***

The joint pdf of $X$ and $Y$ is constant on $0<x<y<1$ and zero elsewhere. For a fixed $0<x<1$, describe the conditional distribution of $Y$ given $X=x$. What happens to its interval and density height as $x$ increases?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

For this fixed $x$, the allowed values of $Y$ are between $x$ and $1$, and the joint density has the same height throughout that interval. Dividing by the total for the slice gives a uniform distribution on $(x,1)$, with density

$$
f_{Y\mid X}(y\mid x)=\frac{1}{1-x},\qquad x<y<1.
$$

As $x$ increases, the interval becomes shorter and the height becomes larger. The area remains one.

</div>
</details>


**Exercise 10.7 \*\***

Suppose

$$
\mathbb P(Y=1\mid X=1)=1,\qquad
\mathbb P(X=1)=0.2,\qquad
\mathbb P(Y=1)=0.5.
$$

Does learning $Y=1$ determine $X=1$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The first statement means that every outcome with $X=1$ also has $Y=1$, but there may be additional outcomes with $Y=1$. In fact,

$$
\mathbb P(X=1\mid Y=1)
=\frac{\mathbb P(X=1,Y=1)}{\mathbb P(Y=1)}
=\frac{0.2}{0.5}=0.4.
$$

</div>
</details>


**Exercise 10.8 \*\***

A conditional cdf $F_{Y\mid X}(y\mid x)$ must be nondecreasing in $y$. Must it also be nondecreasing in the conditioning value $x$? Hint: Consider models with $Y=X$ and with $Y=-X$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Increasing the threshold $y$ enlarges an event within a fixed group. Changing $x$ instead selects a different group.

For example, let $X$ be equally likely to be $-1$ or $1$, with $Y=-X$. Then

$$
F_{Y\mid X}(0\mid-1)=0,\qquad F_{Y\mid X}(0\mid1)=1.
$$

For $Y=X$ with the same distribution of $X$, these values are reversed. Thus, either direction is possible as $x$ changes.

</div>
</details>


**Exercise 10.9 \*\***

Two fair six-sided dice are rolled independently. Given that their sum is $7$, is the first die still uniform on $\{1,\ldots,6\}$? Given that their sum is $8$, is it still uniform on that set? Explain by identifying the allowed pairs.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

For sum $7$, the allowed pairs are $(1,6),(2,5),\ldots,(6,1)$. They are equally probable, and each first-die value appears once. Its conditional distribution is therefore still uniform on $\{1,\ldots,6\}$.

For sum $8$, the allowed pairs are $(2,6),(3,5),(4,4),(5,3),(6,2)$. The first die is now uniform on $\{2,\ldots,6\}$, and it cannot equal $1$.

A condition can leave one individual distribution unchanged in one case and alter it in another.

</div>
</details>


**Exercise 10.10 \*\*\***

Suppose $X$ takes finitely many values, each with positive probability. For every such $x$,

$$
\mathbb P(Y>10\mid X=x)>0.6.
$$

Could $\mathbb P(Y>10)=0.5$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The overall probability is the weighted average

$$
\mathbb P(Y>10)
=\sum_x\mathbb P(Y>10\mid X=x)p_X(x).
$$

The weights are positive and sum to one. Since every probability being averaged exceeds $0.6$, the average also exceeds $0.6$. It cannot equal $0.5$.

</div>
</details>


**Exercise 10.11 \*\*\***

The only values of $X$ are $0$ and $1$. Suppose

$$
\mathbb P(Y=1\mid X=0)=0.2,\quad
\mathbb P(Y=1\mid X=1)=0.8,\quad
\mathbb P(Y=1)=0.5.
$$

What must be true about the probabilities of the two values of $X$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

They must be equal. The overall probability satisfies

$$
0.5=0.2\bigl(1-p_X(1)\bigr)+0.8p_X(1),
$$

which gives $p_X(1)=1/2$ and $p_X(0)=1/2$. The overall value is exactly halfway between the two distinct conditional probabilities, so the two groups must receive equal weight.

</div>
</details>



**Exercise 10.12 \*\*\***

A point $(X,Y)$ is chosen uniformly from the unit square. Only points satisfying $X+Y<1$ are retained. Among retained points, is $Y$ still uniform on $(0,1)$? Explain without calculating a density.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. When $Y$ is near zero, almost all values of $X$ allow the point to be retained. When $Y$ is near one, only a short interval of values of $X$ is allowed.

The selection therefore keeps a larger fraction of the points with small $Y$ than of those with large $Y$. Equal-length intervals of $Y$ no longer have equal conditional probabilities.

</div>
</details>


</div>
</details>



## Section 11: Conditional Expectations

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 11.1 \***

For each possible value $x$ of $X$, $Y$ is equally likely to be $-c$ or $c$, with $c>0$, given $X=x$. A student writes $\mathbb E[Y\mid X]=X+Y$. Could this be true?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The conditional expectation of $Y$ given $X = x$ cannot be a nonconstant function of $Y$.

</div>
</details>

**Exercise 11.2 \***

Suppose $\mathbb E[Y\mid X]=2X+3$. Is knowing $\mathbb E[X]$ enough to find $\mathbb E[Y]$? Is it enough to find $\operatorname{Var}(Y)$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It is enough to find the mean:

$$
\mathbb E[Y]=\mathbb E[2X+3]=2\mathbb E[X]+3.
$$

It is not enough to find the variance. The conditional mean does not describe how much $Y$ varies within a group.

</div>
</details>


**Exercise 11.3 \***

Suppose $\mathbb P(X=0)=1/4$, $\mathbb P(X=1)=3/4$, and

$$
\mathbb E[Y\mid X=0]=2,\qquad
\mathbb E[Y\mid X=1]=6.
$$

Is $\mathbb E[Y\mid X]$ the number $5$, or a random variable?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It is a random variable. It equals $2$ when $X=0$ and $6$ when $X=1$, so it has probabilities $1/4$ and $3/4$ at those values.

The number $5$ is its expectation:

$$
\mathbb E[\mathbb E[Y\mid X]]
=\frac14(2)+\frac34(6)=5.
$$

</div>
</details>


**Exercise 11.4 \*\***

A student writes

$$
\mathbb E[X+Y\mid X = x]=\mathbb E[X]+\mathbb E[Y\mid X = x].
$$

What can we replace $\mathbb E[X]$ with, and why?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It should be $x$, since we've already fixed $X = x$. Therefore,

$$
\mathbb E[X+Y\mid X=x]=x+\mathbb E[Y\mid X=x],
$$

since $X = x$ is given.

</div>
</details>


**Exercise 11.5 \*\***

True or false: $\mathbb E[XY\mid X]=X\mathbb E[Y\mid X]$ requires $X$ and $Y$ to be independent. Explain.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

False. Given $X=x$, the multiplier $x$ is a constant, so it can be taken outside the average:

$$
\mathbb E[XY\mid X=x]=x\mathbb E[Y\mid X=x].
$$

This holds even if the conditional distribution of $Y$ changes with $x$.

</div>
</details>


**Exercise 11.6 \*\***

For a fixed $x$, compare

$$
\mathbb E[Y^2\mid X=x]
\qquad\text{and}\qquad
\bigl(\mathbb E[Y\mid X=x]\bigr)^2.
$$

Which is larger?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The first is at least as large as the second, since their difference is

$$
\operatorname{Var}(Y\mid X=x)\geq0.
$$

</div>
</details>


**Exercise 11.7 \*\***

Two equally likely groups have conditional means $-3$ and $3$, and conditional variance $1$ in each group. A student averages the two conditional variances and reports $\operatorname{Var}(Y)=1$. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The student omitted the separation between the group means. The overall mean is zero, but each group is centered three units away from it.

Within either group,

$$
\mathbb E[Y^2\mid X=x]
=\operatorname{Var}(Y\mid X=x)+\bigl(\mathbb E[Y\mid X=x]\bigr)^2
=1+9=10.
$$

Therefore, $\mathbb E[Y^2]=10$ and $\operatorname{Var}(Y)=10$.

</div>
</details>


**Exercise 11.8 \*\*\***

Every group in a finite population grouping has positive probability and conditional mean at least $10$. The overall mean is exactly $10$. What must be true about every group mean?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Every group mean must equal $10$. If even one group mean exceeded $10$, its positive weight would raise the weighted average above $10$, since no group mean is below $10$ to offset it.

</div>
</details>


**Exercise 11.9 \*\*\***

Suppose $\mathbb E[Y\mid X]=X$ and $X$ is not constant. Without knowing the distribution of $Y$ within each group, determine whether $\operatorname{Cov}(X,Y)$ is positive, negative, or zero.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It is positive. Averaging the conditional means gives $\mathbb E[Y]=\mathbb E[X]$. Also,

$$
\mathbb E[XY]
=\mathbb E\left[X\mathbb E[Y\mid X]\right]
=\mathbb E[X^2].
$$

Consequently,

$$
\operatorname{Cov}(X,Y)
=\mathbb E[X^2]-\bigl(\mathbb E[X]\bigr)^2
=\operatorname{Var}(X)>0.
$$

</div>
</details>



**Exercise 11.10 \*\*\***

Suppose $\operatorname{Var}(Y\mid X=x)=0$ for every possible $x$. Must $\operatorname{Var}(Y)=0$? 

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Not necessarily. Let $X$ be equally likely to be $0$ or $1$ and set $Y=10X$. Within either group, $Y$ is fixed, so every conditional variance is zero.

Across the population, $Y$ takes both $0$ and $10$, so its variance is positive. Variation between group means can remain even when there is no variation within any group.

</div>
</details>


</div>
</details>



## Section 12: Independence

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

**Exercise 12.1 \***

Suppose $X=3$ with probability $1$, while $Y$ has any distribution. Are $X$ and $Y$ independent? Explain using probabilities rather than correlation.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes. Knowing $Y$ does not give any information about $X$, as we already know that $X = 3$. In fact, constants are independent of all random variables.

</div>
</details>





**Exercise 12.2 \***

Let $X$ and $Y$ be independent fair $0$-$1$ variables. Define $Z=1$ if $X=Y$ and $Z=0$ otherwise.

<ol type="1">
  <li>Is $Z$ independent of $X$ alone? Of $Y$ alone?</li>
  <li>Are all three variables independent of one another?</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
  <li>Yes to both. Given either value of $X$, $Y$ is equal to it with probability of $1/2$. Thus, the distribution of $Z$ does not change with $X$. The opposite case, $Y$ alone, is the same by symmetry.</li>
  <li>No. Knowing both $X$ and $Y$ determines $Z$. More explicitly,
  $$
  \mathbb P(X=0,Y=0,Z=1)=\frac14,
  $$
  while the product of the three individual probabilities is $1/8$.
</li>
</ol>

</div>
</details>


**Exercise 12.3 \***

The four pairs $(1,0)$, $(-1,0)$, $(0,1)$, and $(0,-1)$ are equally likely. Are $X$ and $Y$ independent? Are we able to tell from the covariance alone?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

They are dependent. Each variable is nonzero with probability $1/2$, but they are never nonzero together. The joint probability zero differs from the product $(1/2)(1/2)$.

Their covariance is nevertheless zero. Both means are zero, and $XY=0$ for every possible pair. Thus,

$$
\operatorname{Cov}(X,Y)=\mathbb E[XY]-\mathbb E[X]\mathbb E[Y]=0.
$$


</div>
</details>


**Exercise 12.4 \***

A joint pdf equals $cxy$ on $0<x<y<1$ for some $c > 0$ and is zero elsewhere. A student factors $cxy$ into a function of $x$ times a function of $y$ and concludes independence. Is the argument valid?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The formula's region also matters. The condition $x<y$ links the possible values of the two variables.

For example, both $\mathbb P(X>3/4)$ and $\mathbb P(Y<1/4)$ are positive, but

$$
\mathbb P(X>3/4,Y<1/4)=0.
$$

Their joint probability therefore cannot equal the product of the two positive marginal probabilities, and we conclude that factoring an expression only inside a restricted region is not enough.

</div>
</details>


**Exercise 12.5 \***

A bag contains two cards labeled $0$ and two labeled $1$. Two cards are drawn uniformly without replacement. The first and second labels each have the same marginal distribution. Are they independent?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Each label is individually a fair $0$-$1$ variable, but learning that the first label is $1$ leaves only one card labeled $1$ among the three remaining cards. Thus,

$$
\mathbb P(\text{second label}=1\mid\text{first label}=1)=\frac13,
$$

which differs from the marginal probability $1/2$.

</div>
</details>


**Exercise 12.6 \*\***

Suppose $X$ and $Y$ take only the values $0$ and $1$, and $\operatorname{Cov}(X,Y)=0$. Are $X$ and $Y$ necessarily independent in this specific case?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes, in this case $X$ and $Y$ *are* independent. For $0$-$1$ variables, $\mathbb E[XY]=\mathbb P(X=1,Y=1)$. Zero covariance therefore gives

$$
\mathbb P(X=1,Y=1)=p_X(1)p_Y(1).
$$

Subtracting this from $p_X(1)$ gives $\mathbb P(X=1,Y=0)=p_X(1)p_Y(0)$. Subtracting it from $p_Y(1)$ gives the corresponding formula for $(0,1)$. The remaining probability gives the formula for $(0,0)$.

All probabilities therefore factor, so the pmfs fully factor, giving us that $X$ and $Y$ are independent.

</div>
</details>


**Exercise 12.7 \*\***

Suppose $X$ and $Y$ are independent. Only outcomes with $X>0$ are retained, where $\mathbb P(X>0)>0$. Does this selection change the distribution of $Y$? Are $X$ and $Y$ still independent within the retained group?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The distribution of $Y$ is unchanged, and the two variables remain independent within the retained group. The selection uses only $X$.

For any sets $A$ and $B$,

$$
\mathbb P(X\in A,Y\in B\mid X>0)
=\mathbb P(X\in A\mid X>0)\mathbb P(Y\in B).
$$

Independence supplies this factorization before division by $\mathbb P(X>0)$. Restricting $X$ alone changes its distribution but has no impact on $Y$.

</div>
</details>



**Exercise 12.8 \*\***

Suppose $X$ and $Y$ are independent fair $0$-$1$ variables. Only outcomes with $X+Y=1$ are retained. Are the variables still independent within the retained group?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The only remaining pairs are $(0,1)$ and $(1,0)$, with equal conditional probabilities. Within this group, knowing one variable determines the other.

For example, each variable equals one with conditional probability $1/2$, but they never both equal one. Their joint conditional probability zero is not the product $1/4$.

</div>
</details>


**Exercise 12.9 \*\***

Let $X\sim\mathcal N(0,1)$, let $Z$ be an independent fair choice of $-1$ or $1$, and let $Y=ZX$. Both $X$ and $Y$ have standard normal distributions. Are they independent? What is their covariance?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

They are not independent because $|Y|=|X|$. For example, knowing $|X|<1$ makes $|Y|<1$ certain, whereas if we don't know $|X| < 1$, $|Y| > 1$ is possible.

Their covariance is zero. Both means are zero, and independence of $Z$ and $X$ gives

$$
\mathbb E[XY]=\mathbb E[ZX^2]=\mathbb E[Z]\mathbb E[X^2]=0.
$$

The standard normal marginal for $Y$ follows because $X$ and $-X$ have the same distribution. Thus, normal individual distributions and zero covariance still do not guarantee independence.

</div>
</details>



**Exercise 12.10 \*\*\***

Suppose $X$ and $Y$ are independent and $X+Y=10$ with probability $1$. Could either variable have positive variance?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The constant sum has variance zero. Independence gives

$$
0=\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y).
$$

Both variances are nonnegative, so both must be zero. Each variable is therefore constant.

</div>
</details>

</div>
</details>



## Section 13: Sampling

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

Write $\bar X=(X_1+\cdots+X_n)/n$ for a sample mean, and $\hat p$ for the sample proportion of ones in a $0$-$1$ sample. The population mean and variance are denoted by $\mu$ and $\sigma^2$.


**Exercise 13.1 \***

A researcher collects two iid samples independently from the same distribution, one of size $n$ and the other of size $2n$. They calculate that the first sample mean is $\bar X_n = 0.8$ and that the second sample mean is $\widetilde X_{2n} = 0.8$. They then claim that these two estimators are equally good since they produced the same estimate. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

This is not necessarily correct. Both estimators are unbiased, and the latter has no larger variance for every possible value of the population mean. The estimators happened to produce the same estimate; this does not mean that, when we consider all possible samples of size $n$ and $2n$, the estimators are equally good.

</div>
</details>


**Exercise 13.2 \***

A dataset contains $n$ independent observations from one population. A researcher duplicates every row and claims that the sample mean, which is now calculated as the average over the $2n$ datapoints, has half its original variance. What is wrong?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Duplicating every row leaves the sample mean exactly unchanged for every possible dataset. Its variance therefore cannot change.

The formula $\sigma^2/(2n)$ would require $2n$ independent observations. Here each duplicated value is an exact copy of another value, so the new rows do not provide new independent information. The variance remains $\sigma^2/n$.

</div>
</details>


**Exercise 13.3 \***

Two independent samples from the same fixed population obtained one after another produce realized sample proportions equaling $0.45$ and $0.62$. A student says the population proportion must have changed between sampling the two different times. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The population proportion is fixed in the model, while the sample proportion changes with the selected observations. Different realizations of the sample will naturally produce different estimates.

The sampling distribution tells us the estimator is *random*, and will therefore fluctuate across realizations of the sample.

</div>
</details>


**Exercise 13.4 \***

For an independent sample of size $n>1$ from one population with mean $\mu$ and variance $\sigma^2>0$, which quantity has variance one?

<ol type="1">
  <li>$(\bar X-\mu)/\sigma$.</li>
  <li>$(\bar X-\mu)/(\sigma/\sqrt n)$.</li>
</ol>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The second quantity has variance one, because $\operatorname{Var}(\bar X)=\sigma^2/n$. The first has variance $1/n$.

</div>
</details>



**Exercise 13.5 \***

Using Chebyshev's inequality, a student obtains

$$
\mathbb P(|\bar X-\mu|\geq\varepsilon)\leq1.4.
$$

Is this result wrong? Is the estimator invalid?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The result is not wrong and the estimator could still be valid. An upper bound may be larger than the actual probability. The best upper bound we can get using Chebyshev in this case is the trivial bound that the probability is at most 1. For instance, the sample could be too small to get a meaningful bound, or the variance of the distribution could just be extremely large.

</div>
</details>


**Exercise 13.6 \***

A sample proportion from $1000$ independent $0$-$1$ observations has a good normal approximation. A student says its exact distribution is therefore continuous and assigns probability zero to every individual value. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Its exact possible values are still 

$$
0,\,\frac{1}{1000}, \,\frac{2}{1000}, \ldots, \frac{999}{1000}, \,1
$$

The probability the sample proportion takes each of these values is positive, and the probability the sample proportion takes any other value is zero.

A continuous normal distribution approximates probabilities over suitable intervals. It does not change the fact that the exact distribution is still discrete.

</div>
</details>


**Exercise 13.7 \*\***

Independent observations are equally likely to be $-1$ or $1$. Suppose that, after an even number of observations, their sample mean happens to be zero. Would taking the sample mean after one more observation bring our estimator closer to the truth? Does this contradict the law of large numbers?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The population mean is already zero, and the current sample mean equals it exactly. The next observation is either $-1$ or $1$, making the new sample mean either $-1/(n+1)$ or $1/(n+1)$.

This fact does *not* contradict the law of large numbers. The law of large numbers states that the sample mean has probability one of being arbitrarily close to the truth as $n \to \infty$. It doesn't say anything about whether, at specific $n$ and $n + 1$, the estimator must get closer. We therefore can see that the estimator can fluctuate in distance from the truth at each finite $n$, even as $n$ grows.

</div>
</details>


**Exercise 13.8 \*\***

For independent observations from a normal population with mean $\mu$ and positive variance, find $\mathbb P(\bar X>\mu)$ for any sample size. Does this probability need to tend to zero for the sample mean to become close to $\mu$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The probability is $1/2$ for every sample size, because the sample mean has a continuous normal distribution symmetric around $\mu$.

It need not tend to zero. Being above $\mu$ is compatible with being only slightly above it. As the sample size grows, the distance from $\mu$ becomes small with high probability, while either side of $\mu$ remains equally likely.

</div>
</details>


**Exercise 13.9 \*\***

For independent observations from a population with variance $\sigma^2>0$, the variance of their total increases with $n$, but the variance of their average decreases. Explain why these claims are compatible.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The total includes more variable terms, so its variance is $n\sigma^2$. The average divides that total by $n$, which divides its variance by $n^2$:

$$
\operatorname{Var}(\bar X)=\frac{n\sigma^2}{n^2}=\frac{\sigma^2}{n}.
$$


</div>
</details>



**Exercise 13.10 \*\***

A binomial count is based on $n=1000$ independent trials with success probability $p=0.001$. A student uses a normal approximation solely because $1000$ is much larger than $30$. What feature of this model makes that reasoning unreliable?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The expected number of successes is only $np=1$. The count is concentrated near zero and is far from a roughly symmetric normal shape.

A common rule of thumb for the normal approximation to a binomial distribution is to check both $np\geq10$ and $n(1-p)\geq10$. The first condition fails here. A large total number of trials does not by itself ensure enough successes for this approximation.

</div>
</details>




**Exercise 13.11 \*\***

Two independent samples of size $n$come from the same population with mean $\mu$ and variance $\sigma^2$. Their means are $\bar X$ and $\bar Y$. Does subtracting them cancel their sampling variation? Find the mean and variance of $\bar X-\bar Y$.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The common mean cancels, but the sampling variation does not:

$$
\mathbb E[\bar X-\bar Y]=0,
\qquad
\operatorname{Var}(\bar X-\bar Y)=\frac{\sigma^2}{n}+\frac{\sigma^2}{n} = \frac{2\sigma^2}{n}.
$$

Independence makes the covariance zero, and the coefficient $-1$ is squared in the variance calculation.

</div>
</details>





</div>
</details>



## Section 14: Estimation

<details class="collapsible">
<summary>Exercises</summary>
<div class="collapsible__content">

Write $\bar X$ for the sample mean and

$$
S^2=\frac{1}{n-1}\sum_{i=1}^n(X_i-\bar X)^2,\qquad n\geq2,
$$

for the sample variance. Their observed values are $\bar x$ and $s^2$, and $s=\sqrt{s^2}$. The population mean and variance are $\mu$ and $\sigma^2$; $\hat\theta$ denotes an estimator of a parameter $\theta$.

**Exercise 14.1 \***

For a sample of five observations, consider estimating the population mean using either $X_1$ or $\bar X$. In one observed sample, both estimates equal $4$. Does this show that the two estimators have the same sampling variability?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. An estimate is the value obtained from one sample; an estimator is the rule applied across possible samples. The two rules happen to agree for this sample.

For independent observations with common variance $\sigma^2>0$, $X_1$ has variance $\sigma^2$, while $\bar X$ has variance $\sigma^2/5$. Agreement of two observed estimates does not imply equivalence of their sampling distributions.

</div>
</details>


**Exercise 14.2 \***

An estimator always reports $5$, regardless of the data. When the true parameter happens to be $\theta=5$, its expectation equals $\theta$. Is it therefore an unbiased estimator for when we don't know that $\theta = 5$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Unbiasedness requires $\mathbb E[\hat\theta]=\theta$ for every possible parameter value. This estimator has expectation $5$ for every value of $\theta$, so it fails whenever $\theta\neq5$.

Being centered correctly at one particular parameter value does not satisfy the definition for the whole model.

</div>
</details>


**Exercise 14.3 \***

Suppose an estimator $\hat\theta$ has a known bias $b$, the same for every possible $\theta$. If you replace it by $\hat\theta-b$, what happens to its bias, variance, and standard error?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Its bias becomes zero because

$$
\mathbb E[\hat\theta-b]=(\theta+b)-b=\theta.
$$

Subtracting a constant changes neither variance nor standard error. The correction shifts the sampling distribution to the correct center without changing its variance.

</div>
</details>


**Exercise 14.4 \***

An estimator always reports zero, so its standard error is zero. A student concludes that it must estimate any population mean perfectly. Explain the mistake.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Standard error measures variation across repeated samples. An estimator that always reports the same value has no such variation, even if that value is wrong.

If the population mean is $\mu\neq0$, the estimator's bias is $-\mu$, and every estimate has that same error. 

</div>
</details>


**Exercise 14.5 \***

An observation $X$ equals $\theta-1$ or $\theta+1$ with equal probability, and $\hat\theta=X$ is used to estimate $\theta$. Is it unbiased? What is the probability that it equals the true parameter exactly?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It is unbiased because

$$
\mathbb E[\hat\theta]=\frac12(\theta-1)+\frac12(\theta+1)=\theta.
$$

However, it never equals $\theta$ exactly, so that probability is zero.

</div>
</details>


**Exercise 14.6 \***

One estimator of $\theta$ is unbiased and has variance $9$. Another has bias $1$ and variance $1$. Which has the smaller expected squared error $\mathbb E[(\hat\theta-\theta)^2]$? Explain why unbiasedness alone does not settle the comparison.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The second estimator has the smaller expected squared error. The variance identity gives

$$
\mathbb E[(\hat\theta-\theta)^2]
=\operatorname{Var}(\hat\theta)+\bigl(\mathbb E[\hat\theta]-\theta\bigr)^2.
$$

The two values are $9+0^2=9$ and $1+1^2=2$. In this comparison, the reduction in variation more than offsets the added bias.

</div>
</details>


**Exercise 14.7 \***

For an independent sample of size $n\geq2$ from one population, define an estimator with the $1/n$ scaling instead of the familiar $1/(n-1)$ from the sample variance:

$$
\hat\sigma^2=\frac1n\sum_{i=1}^n(X_i-\bar X)^2.
$$

Since this is smaller than $S^2$ whenever $S^2>0$, must it be smaller than the true $\sigma^2$ in every sample? What does its bias actually tell you?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It need not be smaller than the true variance in every sample. Both $\hat\sigma^2$ and our usual $S^2$ can exceed $\sigma^2$ in a sample whose observations happen to be unusually spread out.

The exact relationship is $\hat\sigma^2=((n-1)/n)S^2$, so

$$
\mathbb E[\hat\sigma^2]=\frac{n-1}{n}\sigma^2.
$$

Its negative bias for $\sigma^2>0$ describes underestimation on average, rather than in every sample.

</div>
</details>


**Exercise 14.8 \***

All observations in a dataset are copies of a single random variable $X$ with positive variance. A student computes $S^2$ using the denominator $n-1$ and claims it is unbiased for $\operatorname{Var}(X)$. Is this correct?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Every observation equals the sample mean, so every squared deviation is zero. Consequently, $S^2=0$ for every dataset, even though $\operatorname{Var}(X)>0$.

The unbiasedness result requires an *independent* sample of identically distributed random variables.

</div>
</details>


**Exercise 14.9 \***

For independent observations uniform on $(0,\theta)$, $2\bar X$ is unbiased for $\theta$. A sample of three observations is $1,1,10$. Could this unbiased estimator give an estimate below the largest observation? Explain what this says about using unbiasedness as the only criterion.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Yes. The sample mean is $4$, so $2\bar x=8$, below the observed maximum $10$. Yet the true endpoint must be at least as large as every observation.

The rule is unbiased because $\mathbb E[X_i]=\theta/2$, giving $\mathbb E[2\bar X]=\theta$.

Hence, unbiasedness doesn't fully capture what we want in an estimator.

</div>
</details>


**Exercise 14.10 \***

Two proposed estimators are unbiased for the same parameter. One has smaller variance for every parameter value. A student concludes that it must be a minimum variance unbiased estimator. What has the student not yet established?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The student has compared only two choices. To establish minimum variance unbiased estimation, the variance must be no larger than that of every unbiased estimator under the model.

</div>
</details>


**Exercise 14.11 \***

Two independent samples of the same size come from the same fixed population. Their sample standard deviations $s$ differ, so their estimated standard errors $s/\sqrt n$ differ. Have the true standard errors of their sample means also changed?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Under the fixed population model, both sample means have the same true standard error $\sigma/\sqrt n$. That quantity depends on the population standard deviation and sample size and does *not* depend on any random quantities.

</div>
</details>


**Exercise 14.12 \***

Population A has four times the standard deviation of Population B. An independent sample from A has sixteen times as many observations as an independent sample from B. What is the relationship between the two standard errors of the sample means? Is one larger than the other? If so, which?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

They have the same standard error. Multiplying the population standard deviation by four multiplies the numerator in $\sigma/\sqrt n$ by four. Multiplying the sample size by sixteen also multiplies the denominator by four.

</div>
</details>


**Exercise 14.13 \*\***

For an independent sample from one population, $S^2$ is unbiased for $\sigma^2$. Let $S=\sqrt{S^2}$ and suppose $\operatorname{Var}(S)>0$. Must $S$ be unbiased for $\sigma$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Taking a square root does not generally preserve unbiasedness. Since $\mathbb E[S^2]=\sigma^2$,

$$
\bigl(\mathbb E[S]\bigr)^2=\sigma^2-\operatorname{Var}(S)<\sigma^2.
$$

Both $S$ and its expectation are nonnegative, so $\mathbb E[S]<\sigma$. 

</div>
</details>


**Exercise 14.14 \*\***

For independent observations from a population with mean $\mu$ and positive variance $\sigma^2$, $\bar X$ is unbiased for $\mu$. Is $\bar X^2$ unbiased for $\mu^2$? Identify the extra term in its expectation.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. Using the relationship between variance and the expectation of a square,

$$
\mathbb E[\bar X^2]
=\operatorname{Var}(\bar X)+\bigl(\mathbb E[\bar X]\bigr)^2
=\frac{\sigma^2}{n}+\mu^2.
$$

The extra term is $\sigma^2/n$.

</div>
</details>




**Exercise 14.15 \*\***

For $n$ independent observations uniform on $(0,\theta)$, the corrected maximum

$$
\hat\theta=\frac{n+1}{n}\max(X_1,\ldots,X_n)
$$

is unbiased. Could it exceed the true endpoint $\theta$? Would that contradict its unbiasedness?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

It can exceed $\theta$. This happens whenever the sample maximum exceeds $n\theta/(n+1)$, an event with positive probability.

There is no contradiction. The uncorrected maximum falls below $\theta$, but multiplying it upward allows the corrected estimator to fall on either side. Unbiasedness says that its values average to $\theta$ across samples, not that it never overestimates.

</div>
</details>


**Exercise 14.16 \*\***

In an independent sample of size $20$ from a $0$-$1$ population (a population where individuals take values zero or one), every value is zero. The estimated standard error $\sqrt{\hat p(1-\hat p)/20}$ is therefore zero. Does this establish that the true standard error of $\hat p$ must be zero?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The estimated value replaces the unknown $p$ with $\hat p=0$. If the true population probability satisfies $0<p<1$, then the actual standard error is

$$
\sqrt{\frac{p(1-p)}{20}}>0.
$$

</div>
</details>


**Exercise 14.17 \*\***

The ten observations are $0,1,\ldots,9$. The largest observation is replaced by a number $M>9$. Which of the sample mean, sample median, and $10\%$ trimmed mean can be made arbitrarily large by increasing $M$? Here the trimmed mean removes the smallest and largest observation.

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

Only the sample mean can be made arbitrarily large. Its increase is $(M-9)/10$.

The median remains the average of the fifth and sixth ordered observations, $(4+5)/2=4.5$. The trimmed mean still averages $1,2,\ldots,8$, because the changed largest observation is discarded. It therefore also remains $4.5$.

</div>
</details>


**Exercise 14.18 \*\*\***

Two independent observations $X_1$ and $X_2$ come from the same population with mean $\mu$ and positive variance. Each observation is an unbiased estimator of $\mu$. A researcher reports the smaller observation. Must the resulting estimator also be unbiased?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

No. The smaller observation is always at most $X_1$, and it is strictly smaller whenever $X_2<X_1$. That event has positive probability because the two observations are independent and come from the same nonconstant distribution.

Therefore, $\mathbb E[\min(X_1,X_2)]<\mathbb E[X_1]=\mu$. Selecting the smaller value after seeing the observations introduces a downward bias, even though each observation on its own is unbiased.

</div>
</details>


**Exercise 14.19 \*\*\***

The population mean $\mu$ is known. For independent observations from that population, is

$$
\frac1n\sum_{i=1}^n(X_i-\mu)^2
$$

unbiased for $\sigma^2$, or must the denominator still be changed to $n-1$?

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The denominator $n$ is correct here. Each squared deviation is measured from the true mean and has expectation $\sigma^2$. Since the random variables $(X_i -\mu)^2$ are independent, linearity of expectation gives us that averaging the $n$ expectations is $\sigma^2$.
</div>
</details>


</div>
</details>



<!--

<ol type="1">
  <li>property 1.</li>
  <li>property 2.</li>
  <li>property 3.</li>
</ol>








<details class="collapsible">
<summary>Proof</summary>
<div class="collapsible__content">

Here is the proof of the above proposition.

<details class="collapsible">
<summary>Proof of the sub-proposition</summary>
<div class="collapsible__content">

Here is the sub-proof.

</div>
</details>

</div>
</details>


-->
