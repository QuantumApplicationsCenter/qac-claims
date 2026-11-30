<!-- Rendered by `qacclaims build` from narrative.md. Edit narrative.md; this file is regenerated. -->

# Reproducing the ruthenium catalyst resource estimate

*Mahnoor Khan and Stella, PlexTech. Prepared for review.*

## The claim

[Beverland et al.](https://arxiv.org/abs/2211.07629v1) estimate the energy of Complex XVIII of a ruthenium catalyst
using double-factorized qubitization. The precision target is
0.001 Ha (Sec. III.1).
Table I reports 2,740 compiled logical qubits,
at least 4.1 × 10¹¹ logical steps and
5.4 × 10¹¹ T states.
The headline Table IV case is Nanosecond, error 10^-4:
1.9 million physical qubits for
1.0 month.

## What we did

The notebook passes the published Appendix F counts to the Azure-compatible estimator interface
in QDK 1.33.1. It uses the Table II hardware models,
surface-code protection and the paper's equal error-budget allocation. Distances and factory
counts are selected by the estimator. No inputs were adjusted to force agreement.

This checks compilation and resource costing from supplied counts. We did not rebuild the
chemistry circuit. It also does not test the newer `qdk.qre` engine used in the FeMoCo example.

## Compiled resource comparison

| Figure | Paper, Table I | Calculated from supplied counts |
|---|---:|---:|
| Logical qubits | 2,740 | 2,740 |
| Minimum logical steps | 4.1 × 10¹¹ | 4.12 × 10¹¹ |
| T states | 5.4 × 10¹¹ | 5.45 × 10¹¹ |

The `logical` block in the results contains the supplied pre-compilation counts;
the comparison above uses calculated `compiled_logical` values. Appendix F gives the
T-state total more precisely as 5.44 × 10¹¹.

## Physical resource comparison

Reported values below are from the gate-based quantum-chemistry rows of Table IV.
Calculated values come directly from the executed notebook's results.

| Hardware case | Paper qubits | Calculated qubits | Paper runtime | Calculated runtime |
|---|---:|---:|---|---|
| Microsecond, error 10^-3 | 6,400,000 | 6,405,120 | 260 years | 94313.8 days |
| Microsecond, error 10^-4 | 1,600,000 | 1,678,360 | 130 years | 48585.9 days |
| Nanosecond, error 10^-3 | 6,900,000 | 6,904,080 | 2.0 months | 62.9 days |
| Nanosecond, error 10^-4 | 1,900,000 | 1,855,720 | 1.0 month | 32.4 days |

| Hardware case | Paper distance | Selected distance | Paper factories | Selected factories |
|---|---:|---:|---:|---|
| Microsecond, error 10^-3 | 33 | 33 | 15 | 15 T factories; distances [27] |
| Microsecond, error 10^-4 | 17 | 17 | 14 | 14 T factories; distances [13] |
| Nanosecond, error 10^-3 | 33 | 33 | 17 | 17 T factories; distances [9, 27] |
| Nanosecond, error 10^-4 | 17 | 17 | 17 | 17 T factories; distances [5, 13] |

The compiled qubit count, distances and factory counts match. Other counts and physical costs
are close to the rounded targets. Small gaps remain; input rounding and estimator-version changes
are possible contributors, but their individual effects have not been isolated.

The headline runtime ratio is 1.08×, using an
explicit thirty-day month to convert Table IV's approximate duration to seconds. That convention
does not turn the paper's duration into an exact value. Appendix F instead describes
one month and one day and
1.86 million qubits for this case.

## Limits and rerunning

This does not independently verify the chemistry, state preparation, repeated-sampling overhead
or classical intractability. The error value exported by the notebook is a conservative failure
union bound, including the allocated synthesis bound; it is not an observed failure rate.

The executed notebook and its final tagged export cell generate `results.json`.
`run.json` records the operator and file checksums; `requirements.lock.txt` pins the environment.
Use Python 3.10.22 and the pinned dependencies, then run
`qacclaims execute` on the reproduction folder to check whether the saved results recur.
