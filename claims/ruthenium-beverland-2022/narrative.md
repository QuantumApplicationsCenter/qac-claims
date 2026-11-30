# Reproducing the ruthenium catalyst resource estimate

*Mahnoor Khan and Stella, PlexTech. Prepared for review.*

## The claim

[Beverland et al.]({{ source.url }}) estimate the energy of Complex XVIII of a ruthenium catalyst
using double-factorized qubitization. The precision target is
{{ assertion.workload.target_precision.value | g }} Ha (Sec. III.1).
Table I reports {{ reported.figures.logical_qubits.value | n }} compiled logical qubits,
at least {{ assumptions_as_reported.logical_steps.value | sci }} logical steps and
{{ reported.figures.t_count.value | sci }} T states.
The headline Table IV case is {{ assumptions_as_reported.reported_gate_ns_e4_label.value }}:
{{ reported.figures.physical_qubits.value | million }} physical qubits for
{{ assumptions_as_reported.reported_gate_ns_e4_runtime.value }}.

## What we did

The notebook passes the published Appendix F counts to the Azure-compatible estimator interface
in QDK {{ reproductions.0.results.tooling.packages.qdk }}. It uses the Table II hardware models,
surface-code protection and the paper's equal error-budget allocation. Distances and factory
counts are selected by the estimator. No inputs were adjusted to force agreement.

This checks compilation and resource costing from supplied counts. We did not rebuild the
chemistry circuit. It also does not test the newer `qdk.qre` engine used in the FeMoCo example.

## Compiled resource comparison

| Figure | Paper, Table I | Calculated from supplied counts |
|---|---:|---:|
| Logical qubits | {{ reported.figures.logical_qubits.value | n }} | {{ reproductions.0.results.compiled_logical.num_qubits | n }} |
| Minimum logical steps | {{ assumptions_as_reported.logical_steps.value | sci }} | {{ reproductions.0.results.compiled_logical.logical_depth | sci }} |
| T states | {{ reported.figures.t_count.value | sci }} | {{ reproductions.0.results.compiled_logical.t_count | sci }} |

The `logical` block in the results contains the supplied pre-compilation counts;
the comparison above uses calculated `compiled_logical` values. Appendix F gives the
T-state total more precisely as {{ assumptions_as_reported.appendix_f_t_states.value | sci }}.

## Physical resource comparison

Reported values below are from the gate-based quantum-chemistry rows of Table IV.
Calculated values come directly from the executed notebook's results.

| Hardware case | Paper qubits | Calculated qubits | Paper runtime | Calculated runtime |
|---|---:|---:|---|---|
| {{ assumptions_as_reported.reported_gate_us_e3_label.value }} | {{ assumptions_as_reported.reported_gate_us_e3_physical_qubits.value | n }} | {{ reproductions.0.results.physical.0.physical_qubits | n }} | {{ assumptions_as_reported.reported_gate_us_e3_runtime.value }} | {{ reproductions.0.results.physical.0.runtime_seconds | hours }} |
| {{ assumptions_as_reported.reported_gate_us_e4_label.value }} | {{ assumptions_as_reported.reported_gate_us_e4_physical_qubits.value | n }} | {{ reproductions.0.results.physical.1.physical_qubits | n }} | {{ assumptions_as_reported.reported_gate_us_e4_runtime.value }} | {{ reproductions.0.results.physical.1.runtime_seconds | hours }} |
| {{ assumptions_as_reported.reported_gate_ns_e3_label.value }} | {{ assumptions_as_reported.reported_gate_ns_e3_physical_qubits.value | n }} | {{ reproductions.0.results.physical.2.physical_qubits | n }} | {{ assumptions_as_reported.reported_gate_ns_e3_runtime.value }} | {{ reproductions.0.results.physical.2.runtime_seconds | hours }} |
| {{ assumptions_as_reported.reported_gate_ns_e4_label.value }} | {{ assumptions_as_reported.reported_gate_ns_e4_physical_qubits.value | n }} | {{ reproductions.0.results.physical.3.physical_qubits | n }} | {{ assumptions_as_reported.reported_gate_ns_e4_runtime.value }} | {{ reproductions.0.results.physical.3.runtime_seconds | hours }} |

| Hardware case | Paper distance | Selected distance | Paper factories | Selected factories |
|---|---:|---:|---:|---|
| {{ assumptions_as_reported.reported_gate_us_e3_label.value }} | {{ assumptions_as_reported.reported_gate_us_e3_code_distance.value | n }} | {{ reproductions.0.results.physical.0.code.distance | n }} | {{ assumptions_as_reported.reported_gate_us_e3_factories.value | n }} | {{ reproductions.0.results.physical.0.factories }} |
| {{ assumptions_as_reported.reported_gate_us_e4_label.value }} | {{ assumptions_as_reported.reported_gate_us_e4_code_distance.value | n }} | {{ reproductions.0.results.physical.1.code.distance | n }} | {{ assumptions_as_reported.reported_gate_us_e4_factories.value | n }} | {{ reproductions.0.results.physical.1.factories }} |
| {{ assumptions_as_reported.reported_gate_ns_e3_label.value }} | {{ assumptions_as_reported.reported_gate_ns_e3_code_distance.value | n }} | {{ reproductions.0.results.physical.2.code.distance | n }} | {{ assumptions_as_reported.reported_gate_ns_e3_factories.value | n }} | {{ reproductions.0.results.physical.2.factories }} |
| {{ assumptions_as_reported.reported_gate_ns_e4_label.value }} | {{ assumptions_as_reported.reported_gate_ns_e4_code_distance.value | n }} | {{ reproductions.0.results.physical.3.code.distance | n }} | {{ assumptions_as_reported.reported_gate_ns_e4_factories.value | n }} | {{ reproductions.0.results.physical.3.factories }} |

The compiled qubit count, distances and factory counts match. Other counts and physical costs
are close to the rounded targets. Small gaps remain; input rounding and estimator-version changes
are possible contributors, but their individual effects have not been isolated.

The headline runtime ratio is {{ comparisons[aspect=runtime_seconds].ratio | x }}, using an
explicit thirty-day month to convert Table IV's approximate duration to seconds. That convention
does not turn the paper's duration into an exact value. Appendix F instead describes
{{ assumptions_as_reported.appendix_f_runtime.value }} and
{{ assumptions_as_reported.appendix_f_physical_qubits.value | million }} qubits for this case.

## Limits and rerunning

This does not independently verify the chemistry, state preparation, repeated-sampling overhead
or classical intractability. The error value exported by the notebook is a conservative failure
union bound, including the allocated synthesis bound; it is not an observed failure rate.

The executed notebook and its final tagged export cell generate `results.json`.
`run.json` records the operator and file checksums; `requirements.lock.txt` pins the environment.
Use Python {{ reproductions.0.results.tooling.python }} and the pinned dependencies, then run
`qacclaims execute` on the reproduction folder to check whether the saved results recur.
