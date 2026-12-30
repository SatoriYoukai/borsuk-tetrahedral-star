# A five-point criterion for Borsuk partitions in four dimensions

Siyuan Li · [Paper](main.pdf) · [Source](main.tex) · [Checksums](SHA256SUMS)

[Theorem 1](main.pdf#page=1) gives a sufficient condition for splitting a bounded set in Euclidean four-space into at most five parts of strictly smaller diameter. Let its diameter be $D>0$. Find a regular tetrahedron of edge $D\sqrt{2/3}$ and a point at distance $D$ from all four vertices. Each of these five points must be within distance $D$ of every point of the set. The five points may lie outside the set, since all ten of their mutual distances are at most $D$.

* [Corollary 2](main.pdf#page=2) gives a test using directions from one compatible point. The same page explains why sufficiently small uniform errors are allowed, without giving explicit tolerances.
* [Sections 2 and 3](main.pdf#page=2) locate all possible diameter pairs in the initial cover. [Section 4](main.pdf#page=5) removes them in an order that preserves compactness and gives strict diameter bounds.
* [Section 5](main.pdf#page=6) gives a compact example. Its diameter graph contains a five-cycle, its diameter endpoints do not lie on one sphere and no three individually compatible points have all mutual distances at least $D$.

The proof uses no computational certificates. The general four-dimensional Borsuk problem remains open.

## Rebuilding

Run `sha256sum -c SHA256SUMS` before rebuilding. The PDF was built with Tectonic 0.17.0 using `SOURCE_DATE_EPOCH=1798652400 tectonic main.tex`. The timestamp is a build constant. See the Git history for publication dates.

## Contributions

Siyuan Li organized the project and set its goals and review criteria. OpenAI Codex with GPT models developed the arguments and the example, prepared the manuscript and conducted the internal reviews. There has been no independent human verification.
