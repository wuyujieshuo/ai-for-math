# Square dissections into noncongruent polyominoes (A144876)

**wuyu and max** · Research manuscript, version 1 · Not peer reviewed

[Read the paper](A144876-v1.pdf) · [LaTeX sources](A144876-LaTeX.zip) · [Certificates and code](A144876-certificates.zip) · [Results (CSV)](terms.csv) · [Proposed OEIS b-file](b144876.txt)

How many distinct, edge-connected pieces can be cut from an $n\times n$ square along grid lines? Holes are allowed. Translations, rotations and reflections identify the same type. Let $a(n)$ be the maximum and $U(n)$ the maximum subject only to distinctness and total area.

## Results

- The area bound is attained for sides 1 through 63 and precisely those sides 64 through 123 congruent to 0, 1, 3, 6 or 8 modulo 9. No larger side attains it.
- The first failure is $a(65)=556<557=U(65)$. The last equality is at side 123.
- For sides at least 125 the minimum gap is four, first attained at side 129. The certificates give all exact values through 129, not beyond.

![An optimal 65 by 65 dissection with 556 pieces](board65.png)

The gold cell near the upper-left corner is a forced monomino. Boundaries distinguish pieces; colours may repeat. [See all types with holes through area nine](cavities.png).

## Verify the certificates

Extract `A144876-certificates.zip`, open a terminal in the directory containing `verify.py`, and run with Python 3.12 (standard library only):

```sh
python -B check_hashes.py
python -B verify.py
python -B -O audit.py boards --compare verified.txt
```

Both full checks should report `PASS: 129 boards, 723905 cells, 88786 pieces.` For side 65 alone run `python -B verify.py 65`. The archive README explains the two algorithms, negative controls and optional Java replay. Search failures are not used as upper bounds. [File checksums](SHA256SUMS) are provided separately.

## Prior work and disclosure

The question is [OEIS A144876](https://oeis.org/A144876). Side 65 was [already mentioned](https://github.com/lefttosolve2/open-math-agents/pull/3947); [certificates for sides 15–17](https://github.com/lefttosolve2/open-math-agents/pull/29635) and a [Lean disproof](https://github.com/lefttosolve2/open-math-agents/pull/72234) precede this manuscript. [Mapika's notes](https://github.com/Mapika/open-math-agents/tree/38b590d2dd556950bceb88af5a90b4f8d300bf2d/research/distinct-polyomino-square-gap) give the upper bound at 65 and asymptotic gap results. We do not claim the first refutation.

OpenAI Codex and additional AI agents contributed substantially to the mathematical audit, search extension, software, literature review, figures and drafting. See the manuscript for the disclosure. Independent implementations are not human peer review.
