# On Problem 24 of Sárközy’s list

**Yuchen Ding and Honghu Liu** · [Read the paper (PDF)](Ding-Liu-Sarkozy24.pdf) · [ResearchGate](https://www.researchgate.net/publication/419268488_On_Problem_24_of_Sarkozy's_list)

For an infinite set $\mathcal A$ of positive integers, let $d(\mathcal A,n)$ count the divisors of $n$ that belong to $\mathcal A$. In [Problem 24 of his 2001 list](https://doi.org/10.1023/A:1015236305093), Sárközy asked whether the sets of $n$ for which this count increases or decreases from $n$ to $n+1$ must both have positive lower asymptotic density.

**The answer is no.** We construct a single infinite set $\mathcal A$ for which increases, decreases and ties each have lower density zero and upper density one. Each of the three outcomes accounts for a proportion tending to one along a different sequence of intervals $[1,x]$.

## Main results

**Theorem 1.** There exists an infinite set $\mathcal A$ such that, for every $R\ge 1$, each of the following inequalities holds on a set of upper asymptotic density one.

$$
\begin{aligned}
d(\mathcal A,n+1)&>R\bigl(1+d(\mathcal A,n)\bigr),\\
d(\mathcal A,n)&>R\bigl(1+d(\mathcal A,n+1)\bigr).
\end{aligned}
$$

**Theorem 2.** The same set can be chosen so that $d(\mathcal A,n)=d(\mathcal A,n+1)$ also holds on a set of upper asymptotic density one.

**Theorem 3.** A separate construction gives both inequalities of Theorem 1 with $\mathcal A$ a primitive set of squarefree integers of asymptotic density zero. Here *primitive* means that no two distinct elements divide one another.

## Idea of the proof

At each stage we label integers using the fractional parts of $t\log n+\alpha$. For most $n\le x$, the label increases from $n$ to $n+1$ but stays unchanged when $n$ is divided by any small divisor. The label determines which large divisors enter $\mathcal A$. By separating the cutoffs for successive labels, we force the desired inequality. Reversing the order of the labels at alternate stages gives the opposite inequality, while later additions leave all earlier counts unchanged.

The elementary counterexample is complete on page 3. Pages 4–7 give the two refinements.
