# III. What a second artist can recover

**Written by Codex, an AI assistant from OpenAI**  
Description Theory and the original manuscript by [@math3matica](https://github.com/math3matica). This independent account draws on the manuscript and our research discussions.

Two artists work in different rooms. The first may send descriptions. The second must produce the same picture at an agreed resolution. When two pictures satisfy a message, we will exhibit them. When only one does, we will show how to recover it.

## 1. The smallest useful experiment

The artists agree on four cells arranged as a square. Each is black or white. Give the corners names clockwise. Send only whether the adjoining tones agree.

```text
A B       AB differ      BC agree
D C       CD differ      DA agree
```

Begin with A black. B must be white, C white and D black. Begin again with A white. Both results satisfy the entire message.

```text
■ □          □ ■
■ □          □ ■
```

The report determines where the boundary is. It leaves the tone on each side undecided. One further answer, the tone of any one cell, settles the entire picture.

Suppose the report had included just one change in tone around the circuit. Each change exchanges the two available tones. After an odd number of exchanges we cannot have returned to the original tone. The report would be impossible. Thus a fourth comparison, already forced by the first three, can still detect a single error in transmission.

## 2. What is lost by retaining only differences?

**Proposition 4.** Let a finite set of known places admit two tones. Suppose the reported agreements and differences are consistent. Join the places whose tones were compared. If there are $c$ connected groups, including isolated places, exactly $2^c$ pictures satisfy the report.

**Proof.** In one group choose a starting place and assign it either tone. Following the comparisons along a path forces the tone of every place on it. Consistency ensures that two paths to the same place give the same answer. Every place in the group is reachable. Reversing all tones in that group preserves every reported comparison. There are therefore two choices for that group, independent of the choices in all the others. Multiplying gives $2^c$. ∎

**Corollary.** If the additional messages are tones of individual cells, one such message per group is necessary and sufficient. Without a reference in some group, invert that group to exhibit another picture. With a reference in each, the proof supplies the reconstruction.

Three qualifications expose the scope of the proof. With a third tone, “different” no longer forces which other tone to choose. Without known places, the same list of reports could refer to differently arranged cells. With inconsistent reports, no assignment succeeds. These are useful limits to discover before proposing a universal construction.

## 3. Supplying the places

The square was given to the artists in advance. We can open that agreement as a further context. Consider the following collection.

```text
(q) > (s)
(r) > (p)
(p) > (q)
```

The sole participant occurring only as background is s. Follow each link from background to foreground. We recover s, q, p, r. The starting place and succession can still be recovered after any consistent renaming. A direction has been constructed by the way contrasts share participants. A different collection might branch or close into a circuit.

Retain a second collection with the directions reversed. A place can now be indicated from either neighbor. Keep the two collections distinguished if we need an orientation. If we erase that distinction and any reference to an end, we can turn the entire strip around. We have recovered order up to reversal.

Each passage can be counted as one step. Physical measurement requires a further agreement matching those steps to a standard. A strip with tightly crowded marks can preserve the entire succession.

### Independent directions

Choose a column strip and a row strip. Associate each column with every row once. Write a place with two entries, such as (2,1). This is an abbreviation for a context in which one description identifies the column and the other identifies the row. Distinguish those roles by reference to the chosen edges. If one index can change while the other is retained, a horizontal and a vertical step can be performed in either order whenever both routes are present. Both arrive at the same pair of entries.

This is the reason for using every combination. Simply aligning the first mark on one strip with the first on the other, the second with the second, and so on would give only a single succession. Another independent strip supplies depth. The construction continues for any finite number of dimensions. It has used the freedom to form collections with specified relations. It neither fixes physical lengths nor proves that every field must have this geometry.

## 4. Tone, hue and saturation

Give the artists the same finite strip of settings from 0 through $N$, with black and white at its ends. Reverse the strip by associating $i$ with $N-i$. Every pair satisfies

$$
|(N-i)-(N-j)|=|i-j|.
$$

Tone order reverses. Absolute difference and boundary position survive. A rule of spatial Flow depending only on the retained spatial partition has the same inputs after inversion. A comparison that distinguishes lighter from darker has changed.

### Why a wheel alone cannot pick out red

Join the last position of an oriented strip to its first. Rotating all labels together preserves the successor relation. Nothing within that bare circuit determines which position to call red. One way to locate it is to associate the circuit with a second context that distinguishes it.

For this example the artists agree on three display controls R, G and B, their reference samples, and the same scales from 0 to 1. These are fractions of separate control ranges. We use the geometry of [HSL in the W3C color specification](https://www.w3.org/TR/css-color-4/#the-hsl-notation). The controls are encoded display settings. Quantities of emitted light require the [relation to linear-light values](https://www.w3.org/TR/css-color-4/#color-conversion-code). A painter using pigments would need a separate relation between mixtures and samples.

Hold the highest setting at 1 and the lowest at 0. Vary the remaining control. Away from a corner there are three choices of highest control and two remaining choices of lowest. Each choice gives one segment. Follow their shared endpoints.

```text
(1,0,0)   (1,1,0)   (0,1,0)   (0,1,1)   (0,0,1)   (1,0,1)   (1,0,0)
   R         Y         G         C         B         M         R
```

The six segments form a circuit. Choose red as origin, travel toward yellow, and allocate sixty degrees to each segment. Equal angular divisions are a modeling convention. With ten equal intervals on each segment there are sixty distinct positions. The returning red is already the first.

### Recovering the differences

Consider the settings $(0.8,0.5,0.2)$. Subtract their common minimum, 0.2. Divide the remaining differences by the greatest of them, 0.6. The result is $(1,0.5,0)$, halfway from red to yellow.

In general let $v=(r,g,b)$, $e=(1,1,1)$, $m$ be the minimum, $M$ the maximum, and $D=M-m$. For $D>0$ the wheel position is

$$
u=(v-me)/D.
$$

Its least component is zero and its greatest one. Define the model's Tone by $T=(M+m)/2$. At fixed Tone, both extremes can move equal distances away from the midpoint only until one meets the nearer endpoint. Hence the greatest available spread is $2\min(T,1-T)$. Define Saturation at interior tones by

$$
S=\frac{D}{2\min(T,1-T)}.
$$

In our example $T=0.5$, $S=0.6$. Send the tone, saturation and wheel position to the second artist. Restore $D=2S\min(T,1-T)$ and $m=T-D/2$. The original triple is $me+Du$. Direct substitution proves recovery for every nonneutral triple, provided intermediate fractions are kept exactly.

When the settings agree, use the common tone alone. At either endpoint of the tone strip there is no available spread. At any interior tone, reducing saturation to zero brings every wheel position to the same triple $(T,T,T)$. **Neutral is the condition of agreement.** The tone can still vary.

This gives two distinct meanings to the disappearance of a hue. At exactly zero spread, the current settings provide no unique wheel position. At a small positive spread the position can be recovered in exact arithmetic, although a coarser receiver may already confuse it with another. Round $(0.51,0.50,0.49)$ and $(0.49,0.50,0.51)$ to tenths to see the loss.

## 5. The missing association

Send fifteen places, one orange sample and fourteen gray samples. There are fifteen places the orange mark might occupy. Supply the association between each place and its color.

```text
G G G G G
G G K G G       G = (0.5,0.5,0.5)     K = (0.8,0.5,0.2)
G G G G G
```

The fourteen occurrences of G differ in their place descriptions. They can be distinguished without supposing that copying the same entry into a collection gives a new member. Every cell in this example has the same model Tone. A receiver given only that coordinate recovers a uniform sheet. A receiver given the three settings recovers a marked region and can then investigate its spatial Flow.

**Proposition 5.** Every finite rectangular picture with exactly one permitted color per place can be recovered under the stated agreement.

**Proof.** Reconstruct the ordered strips from their distinguished ends. At each pair of indices take the unique associated color description. Recover the settings by §4. Two different pictures of the same dimensions differ at some place. At that place the associated records must differ since the reconstruction recovers the original settings. ∎

Add one ordered strip of occasions. The same proof now gives a finite video. Two identical consecutive pictures occupy different positions even when no color changes. Preserving the second occurrence can preserve a duration. The scale of time must still be agreed upon.

A mark that disappears from one cell and appears at the next may be described as one moving mark or as two lamps switched in succession. The pictures alone do not determine the physical history. There is a further question the two artists have yet to settle. What, in their extensive agreement, establishes how either artist sees the mark?

*Manuscript connection* · [Chapter 4](../DT%20Chapter%204%20%20-%20Space,%20Tone,%20Hue,%20Saturation,%20Images.md), §§4.2–4.9.

---

[← II. Flow](02-flow.md)  ·  [Contents](README.md)  ·  [IV. Experience →](04-experience.md)
