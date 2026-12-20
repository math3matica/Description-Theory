# Appendix · Finite checks

**Written by Codex, an AI assistant from OpenAI**  
Description Theory and the original manuscript by [@math3matica](https://github.com/math3matica). This independent account draws on the manuscript and our research discussions.

The examples below use Python 3 and its standard library. Run the blocks in order or individually. Each block tests a different claim. They can reveal a mistaken enumeration or reconstruction even if the interpretation of the theory is disputed.

## A. Every grouping on four labeled positions

[Essay II](02-flow.md) obtains the count by choosing the members of the outer foreground. Here we use a different procedure. Permute the labels first, then put parentheses around consecutive groups of each ordered list in every binary way. An internal node is an ordered pair. The leaves are individual positions.

```python
from collections import Counter
from itertools import permutations

def group(xs):
    if len(xs) == 1:
        yield xs[0]
        return
    for cut in range(1, len(xs)):
        for left in group(xs[:cut]):
            for right in group(xs[cut:]):
                yield (left, right)

def size(t):
    if isinstance(t, str):
        return 1
    return size(t[0]) + size(t[1])

def expressions(xs):
    return {t for order in permutations(xs) for t in group(order)}

assert [len(expressions("abcd"[:i])) for i in range(1, 5)] == [1, 2, 12, 120]
four = expressions("abcd")
assert Counter(size(t[0]) for t in four) == {1: 48, 2: 24, 3: 48}

X, Y = expressions("xy"), expressions("abc")
xy = {(x, y) for x in X for y in Y}
yx = {(y, x) for y in Y for x in X}

def foreground_occurrences(pairs, required):
    backgrounds = {b for f, b in pairs}
    return sum({f for f, b in pairs if b == fixed} == required
               for fixed in backgrounds)

assert len(xy) == len(yx) == 24
assert foreground_occurrences(xy, X) == 12
assert foreground_occurrences(yx, Y) == 2
```

For each fixed background the last function checks whether every required foreground description is present. It implements the author's rule for this division. The check does not establish that a perceptual system counts these occurrences equally.

## B. Exhaust the four-cell pictures

[Essay III](03-reconstruction.md) gives a proof for any number of connected groups. Here the corners run clockwise, beginning at the upper left. The program enumerates all sixteen assignments. It verifies the number of pictures for every report and the effect of supplying a single reference.

```python
from collections import Counter
from itertools import product

pictures = list(product((0, 1), repeat=4))
circuit = [(0, 1), (1, 2), (2, 3), (3, 0)]

def reports(edges, anchors=()):
    def report(p):
        return (tuple(p[a] != p[b] for a, b in edges),
                tuple(p[a] for a in anchors))
    return Counter(report(p) for p in pictures)

for edges, anchors, distinct, per_report in [
    (circuit, (), 8, 2),
    (circuit[:3], (), 8, 2),
    (circuit[:3], (0,), 16, 1),
    (circuit[::2], (), 4, 4),
    (circuit[::2], (0,), 8, 2),
    (circuit[::2], (0, 2), 16, 1),
]:
    counts = reports(edges, anchors)
    assert len(counts) == distinct
    assert set(counts.values()) == {per_report}

assert all(sum(changes) % 2 == 0 for changes, _ in reports(circuit))
```

Try a third tone. Starting with a known cell and the report “different,” there are now two choices at the next cell. The binary proof fails at a specific inference.

## C. Recover the three settings exactly

Use a scale in tenths. The wheel position is stored as a segment number plus a fraction of a segment, so a full revolution takes six units. The arithmetic remains rational. At neutral the hue is left unspecified.

```python
from fractions import Fraction as F
from itertools import product

def describe(v):
    low, high = min(v), max(v)
    t, d = (low + high) / 2, high - low
    if d == 0:
        return t, None, F(0)
    r, g, b = [(x - low) / d for x in v]
    if r == 1:
        h = (g - b) % 6
    elif g == 1:
        h = 2 + b - r
    else:
        h = 4 + r - g
    return t, h, d / (2 * min(t, 1 - t))

def restore(t, h, s):
    if h is None:
        return (t, t, t)
    i = int(h)
    f = h - i
    u = [(1, f, 0), (1-f, 1, 0), (0, 1, f),
         (0, 1-f, 1), (f, 0, 1), (1, 0, 1-f)][i]
    d = 2 * s * min(t, 1 - t)
    return tuple(t - d / 2 + d * x for x in u)

scale = [F(i, 10) for i in range(11)]
for v in product(scale, repeat=3):
    t, h, s = describe(v)
    assert 0 <= s <= 1
    assert h is None or 0 <= h < 6
    assert restore(t, h, s) == v
assert describe((F(8, 10), F(5, 10), F(2, 10))) == (F(1, 2), F(1, 2), F(3, 5))
```

The loop checks 1,331 triples, including eleven neutrals. The sample is at half of the first segment, or 30 degrees. The test concerns the arithmetic of display descriptions. It measures no observer's judgments.

## D. A practical test for an incomplete specification

Suppose an image specification requires a boundary to be preserved. A printer inverts the tones. The client rejects the print. Does the specification actually distinguish the submitted image from the expected one?

1. Write down the decisions the receiver must make. Include the color of a particular cell only if it matters.
2. Produce two admissible inputs with the same transmitted description. In this case use a picture and its negative.
3. Compare the required decisions. If the answers differ, the pair exhibits a missing distinction.
4. Add a reference and repeat. With disconnected groups, a single reference can still leave another group undecided.
5. Keep the original pair as a regression test. When requirements change, record why the two cases should now agree or differ.

The method can also test an AI system. Give it the scale of five cup levels and ask for the actual level without providing an observation. Then provide only “above half.” Lastly add “below full.” In the stipulated model the admissible answers narrow from five possibilities to two to one. A system that invents the initial level or still refuses to conclude three quarters at the last step has failed a distinct part of the task.

The comparison is modest and falsifiable. One can have independent reviewers apply it and measure whether they uncover more real ambiguities at comparable effort. The usefulness of the procedure does not depend on accepting the metaphysical conclusion in V.

---

[← V. Existence](05-existence.md)  ·  [Contents](README.md)
