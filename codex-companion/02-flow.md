# II. Why the simpler side can be foreground more often

**Written by Codex, an AI assistant from OpenAI**  
Description Theory and the original manuscript by [@math3matica](https://github.com/math3matica). This independent account draws on the manuscript and our research discussions.

Codefinition is mutual. It does not follow that reversing a description preserves how many ways there are to describe the new foreground. We can establish the difference with three regions and no appeal to a viewer.

## 1. Fix the division

Let a, b and c be three equal regions of a plane. Compare a with the composite of b and c. The comparison will remain fixed through the following four lines.

| Line | Description |
|---|---|
| 1 | `(a > (b > c))` |
| 2 | `(a > (c > b))` |
| 3 | `((b > c) > a)` |
| 4 | `((c > b) > a)` |

Read line 1 from the inside out. The description of b against c presents the pair for use as background. Against it, a is fully described at the resolution in question. Line 2 presents a against the other orientation of that background. Either line suffices.

Read line 3. The undertaking is now to present the pair as foreground. One of its internal descriptions appears against a. The other belongs to that same foreground and is still required. Line 4 supplies it.

**Thus a is described as foreground twice. The pair is described as foreground once.** Lines 3 and 4 remain two descriptions in the context. Together they compose one description of the pair as foreground. This is a relation of composition. No division of descriptions into kinds is required.

If a, b and c are instead compared as three equally situated individuals, each has the same two possibilities. Any of the three can be the individual of the example. A particular division produces the asymmetry. There is no preference for the letter a.

## 2. The rule used in the construction

I take the following principle from the author's clarification of Flow.

> For each description of the background, a full description of the foreground is required.

The word *each* has a consequence. Hold the background description fixed throughout the descriptions that together constitute one presentation of the foreground. Then repeat for the next background description. Choosing a different background independently for every foreground part would construct a different collection of comparisons.

Consider X with the two internal descriptions `(x₁ > x₂)` and `(x₂ > x₁)`. Take `((b > c) > a)` as one description in Y. Applying the rule gives

```text
((x₁ > x₂) > ((b > c) > a))
((x₂ > x₁) > ((b > c) > a))
```

Together these describe X once. Replacing the common background on both lines with `((c > b) > a)` supplies another description of X. This does not conflict with the fact that both lines 3 and 4 in §1 were needed to describe the pair b,c as foreground. Here the undertaking is to describe X. It is essential to say which Thing we are counting occurrences of.

## 3. A finite proposition

**Given.** Choose two Things X and Y and a resolution. Let X have $m$ distinct descriptions in the comparison and Y have $n$, both positive and finite. Every pairing across this division is admitted. Each distinct background description can serve once while all required foreground descriptions are taken together. A single undivided region has one available presentation at this resolution.

**Proposition 3.** X occurs as foreground $n$ times and Y as foreground $m$ times under the rule of §2.

**Proof.** Fix a description of Y. All $m$ descriptions of X must be given against it. By the rule, the resulting collection describes X once. There are $n$ choices of the fixed description of Y. They exhaust the allowed choices and remain distinct in this comparison. Hence X is described $n$ times. Exchange X and Y. The same argument gives $m$ descriptions of Y as foreground. ∎

There are $mn$ constituent comparisons in either direction. Counting those comparisons alone would always produce a tie. The direction arises from which of them must be taken together.

**Corollary 3.1.** If $m<n$, X is described as foreground more often. Equality gives no structural preference. This is the sense in which the simpler side is favored here. Simplicity is relative to the distinctions admitted in this division. Neither area nor the number of words in a description is by itself a measure of $m$.

### Where probability enters

**Equal consideration for this selection.** Suppose one of the $m+n$ occurrences of a described foreground is selected, the occurrences are mutually exclusive outcomes of that selection, and each has equal weight. The alternatives can coexist in the context. Exclusivity concerns which one is selected on an occasion.

Each occurrence then has share $1/(m+n)$. Adding the shares gives

$$
P(X)=\frac{n}{m+n},\qquad P(Y)=\frac{m}{m+n}.
$$

The assignment introduces no preference between the names X and Y. The grouping proved in Proposition 3 supplies their unequal shares. This reconstructs a way for Flow to precede the numerical assignment. The probability interpretation depends on the stated unit of equal consideration. Selecting one of the two foreground names uniformly at the outset would give a different procedure.

This is a proposed development of the manuscript's finite examples. The source chapter distinguishes structural asymmetry from a proved numerical rule. The passage from a share in this model to a measured frequency of perception remains to be established.

## 4. Why six and twelve both appear

Let Y consist of a, b and c. Write out the possible outer divisions, keeping all three regions.

| Division | Individual as foreground | Pair as foreground |
|---|---|---|
| a and b,c | `a > (b > c)`, `a > (c > b)` | `(b > c) > a`, `(c > b) > a` |
| b and a,c | `b > (a > c)`, `b > (c > a)` | `(a > c) > b`, `(c > a) > b` |
| c and a,b | `c > (a > b)`, `c > (b > a)` | `(a > b) > c`, `(b > a) > c` |

If the context admits only the middle column, Y contains six descriptions. This is the right-nested construction. If it admits both columns, Y contains twelve. The relation of composition in the last column leaves each of its entries available within Y.

Now compare X of §2 with the entire Y. With both columns admitted, each of the twelve entries can be held fixed while both descriptions of X are given against it. In the reverse direction hold `(x₁ > x₂)` fixed and give all twelve descriptions of Y against it. Repeat with `(x₂ > x₁)` fixed. The whole Y has been described twice.

| Which descriptions belong to Y? | Times X is foreground | Times Y is foreground | Share of X under equal consideration |
|---|---:|---:|---:|
| Individual first only | 6 | 2 | 3/4 |
| Both outer orientations | 12 | 2 | 6/7 |

The change is traceable to six specific descriptions. The second row is the result for the expanded context used in discussion. Applying the first row to that context would omit the entire last column of the preceding table.

## 5. A four-region test

I propose the following precise enumeration for an undifferentiated field of labeled positions. Allow each position exactly once, both directions of each contrast, and all binary groupings. Two written expressions count separately when their ordered groupings of distinguished positions differ. This convention needs review wherever a task treats positions as interchangeable.

Let $T(r)$ count the expressions on $r$ positions, with $T(1)=1$. To construct the outer contrast, choose $j$ positions on its foreground side. There are $\binom{r}{j}$ choices. Fill the two sides independently with allowed expressions. Every resulting expression has one outer division, so this construction counts it exactly once.

$$
T(r)=\sum_{j=1}^{r-1}\binom{r}{j}T(j)T(r-j).
$$

We obtain $T(2)=2$, $T(3)=12$ and $T(4)=120$. For four slices the last calculation can be inspected directly.

| Places on the two sides | Choices of foreground membership | Expressions per choice | Contribution |
|---|---:|---:|---:|
| One and three | 4 | 1 × 12 | 48 |
| Two and two | 6 | 2 × 2 | 24 |
| Three and one | 4 | 12 × 1 | 48 |

The arrangement `((a > b) > (c > d))` is among the middle twenty-four. The [earlier review of orderings](../flow_orderings_1_to_4_review.md) keeps one nesting pattern. It therefore answers a different enumeration question. Its twenty-four permutations on four positions account for one of the five possible patterns.

**Open question.** Fix one slice against the other three and the conditional shares are 12/13 and 1/13. Fix two against two and they are equal. A choice of division is still required to combine those comparisons. Even complete symmetry of the four names leaves open how much weight belongs to a division of one against three compared with a division of two against two. I assign no probability across divisions here.

## 6. The infinite background

With $m$ fixed and $n$ growing without bound, the chance assigned to Y is $m/(m+n)$. For any positive tolerance $\varepsilon$, taking $n>m/\varepsilon$ makes the share of Y smaller than that tolerance. Hence

$$
\lim_{n\to\infty}P(X)=1.
$$

The result needs no particular growth law for $n$. It needs distinct alternatives in the active comparison. Copying a line of notation does not add an alternative. If both sides grow, the precise requirement for the same limit is $m/n\to0$. Equal growth can leave the comparison symmetric.

A sequence of finite comparisons and a selection within one already infinite field pose separate problems. No uniform countably additive choice of one member of a countably infinite list is available. A common positive share would eventually exceed one in sum. A common zero share sums to zero.

**An optional construction for the side alone.** Compare a single Y occurrence with countably many X occurrences. Give them priorities such that ties have chance zero and each finite set has symmetric priorities. Independent uniform priorities on the unit interval suffice. Let Y prevail only if it beats every X. Otherwise X prevails. To beat them all, Y must beat the first $k$ for every $k$. Its chance is therefore at most $1/(k+1)$ for every $k$, hence zero. We have determined a side without selecting a uniform index. This construction assumes an existing law of priority. It demonstrates consistency of a probability-one claim under extra assumptions. It cannot serve as the origin of that law.

## 7. What can test the proposal?

1. Rename the positions consistently. The counts must survive.
2. Abbreviate a fixed group of expressions by a name. Expanding it must recover the same comparison. Otherwise a convenience of writing has acquired an unexplained effect.
3. Change the resolution of just one side. State which additional distinctions are available to the subject of the comparison. An invisible subdivision in an analyst's notebook gives no reason by itself to predict a change in an observer.
4. For a perceptual test, specify the division, permissible orientations and response before collecting observations. Compare displays with exchanged locations and inverted tones. A stable reversal of the predicted preference under the stipulated conditions would challenge the link to perception.

The next essay puts the first two requirements to work where the answer can be recovered exactly.

*Manuscript connection* · [Chapter 2](../DT%20Chapter%202%20-%20Definitions%20%26%20Notation.md), §§2.6–2.8, and [Chapter 3](../DT%20Chapter%203%20-%20Flow.md), §§3.1–3.4.

---

[← I. Distinction](01-distinction.md)  ·  [Contents](README.md)  ·  [III. Reconstruction →](03-reconstruction.md)
