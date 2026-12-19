# Integer quotients of ternary Cantor numbers: linear growth and oscillation in Lagarias's Problem 1.10

**Timofei Iuzhakov · Current preprint v4.0.0 · 19 December 2026** · [Contact](mailto:yuzhakovtimofei@gmail.com)

[**Read version 4 (PDF)**](v4/ternary-cantor-quotients-v4.pdf) · [DOI 10.5281/zenodo.25409432](https://doi.org/10.5281/zenodo.25409432) · [Article and abstract](https://ppadfoot.github.io/lagarias-ternary-quotients/) · [Source and Python checks](https://github.com/ppadfoot/lagarias-ternary-quotients) · [BibTeX](CITATION.bib) · [Verification log](v4/verification.txt)

The number of integer quotients of sums of distinct powers of three grows linearly. Their proportion oscillates by at least 1/12. This gives the order of growth in [Lagarias's Problem 1.10](https://doi.org/10.1112/jlms/jdn080). Version 4 proves an exact criterion on the first interval at every scale and classifies local and universal representations of $3^n+3^k-2$ for all $n>k\ge1$.

![Cumulative count of integer quotients between 81 and 242](v4/count.svg)

The [complete v4 package](v4/) includes the preprint, the full proofs, five verification programs, citation metadata and checksums. The [companion paper on 3-adic exceptional sets](https://github.com/ppadfoot/lagarias-zero-dimension) supplies a comparison in Section 3.4.

## Previous versions

The original source directories outside `v4/` and the [v1–v3 releases](https://github.com/ppadfoot/ternary-cantor-quotients/releases) preserve the earlier work. See the [archived version 3 README](https://github.com/ppadfoot/ternary-cantor-quotients/blob/9878c51339eb30b7d2475222b62dd24e097dd0c8/README.md). The power lower bound in version 3 is superseded by the linear estimate in version 4.

## Citation

~~~bibtex
@unpublished{iuzhakov2026cantorquotients,
  author  = {Iuzhakov, Timofei},
  title   = {Integer quotients of ternary {Cantor} numbers: linear growth and oscillation in {Lagarias}'s {Problem 1.10}},
  year    = {2026},
  month   = dec,
  note    = {Preprint, version 4.0.0, 19 December 2026},
  doi     = {10.5281/zenodo.25409432},
  url     = {https://doi.org/10.5281/zenodo.25409432},
  keywords = {Cantor integers, ternary expansions, natural density, 3-adic Cantor set}
}
~~~
