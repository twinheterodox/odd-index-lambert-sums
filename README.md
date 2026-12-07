# Linear independence of two odd-index Lambert sums

The maintained edition is in [lambert-series-and-recurrences/odd-index-lambert-sums](https://github.com/twinheterodox/lambert-series-and-recurrences/tree/main/odd-index-lambert-sums). [Read the paper](https://github.com/twinheterodox/lambert-series-and-recurrences/blob/main/odd-index-lambert-sums/output/pdf/odd-index-lambert-sums.pdf) or open the collection for its source and verification files.

**twinheterodox**<br>
Prepared with Codex

[Read the paper (PDF)](output/pdf/odd-index-lambert-sums.pdf) · [LaTeX source](paper/odd-index-lambert-sums.tex)

The sum of $d^2/(2^d-1)$ over positive odd integers $d$ is irrational. More generally, fix an integer $b\geq 2$ and put

$$
A_b=\sum_{d\text{ positive and odd}}\frac{1}{b^d-1},\qquad
B_b=\sum_{d\text{ positive and odd}}\frac{d^2}{b^d-1}.
$$

The paper proves that $1,A_b,B_b$ are linearly independent over the rationals. In particular, $B_b-rA_b$ is irrational for every rational $r$.

The [build and verification instructions](README.txt) explain how to reproduce the eight-page PDF and run the [three exact-arithmetic checks](checks/). The [review record](review/scope.txt) describes the scope of the independent checks.

## License

Project-owned material in this repository, including the corresponding files in earlier public versions and downloads, is available under the [Apache License, Version 2.0](LICENSE). Third-party material retains its own terms. Existing license grants continue to apply.
