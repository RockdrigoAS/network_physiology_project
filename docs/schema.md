# Table schema (network v1.0)

The network lives in two CSV tables in `model/`. Code only loads and checks them; every change to the network is a change to these tables.

## nodes.csv (218 rows)

| Column | Meaning | Values |
|---|---|---|
| `id` | Node name, unique | M nodes as names (`Cortisol`, `Angiotensin II`); P nodes in snake_case (`glomerular_filtration`) |
| `stratum` | Ontological stratum | `M` biomolecule (103), `P` physiological process (113), `endpoint` host-external quantity (2) |
| `layer` | Source of the node | `physiological`, or `endobiogenic` for interpretive constructs (α/β-sympathetic, parasympathetic, terrain readings) |
| `module` | Fine-grained module | e.g. `corticotropic`, `vascular_volume`, `renal`, `metabolic` |
| `system` | Canonical grouping | 15 physiological systems (`corticotropic`, `gonadotropic_reproductive`, `thyrotropic`, `somatotropic`, `autonomic`, `pancreas_metabolism`, `digestive`, `hepatobiliary`, `cardiovascular`, `renal`, `hematological`, `inflammation_redox_tissue`, `mineral_musculoskeletal`, `respiratory`, `neuro_thermoregulation`), plus `terrain` and `endpoint` |
| `integrator` | Node derived by aggregation of its components | `True` for `blood_pressure`, `glycemia`, `plasma_lipids`, `adiposity` |
| `node_type` | Kind of variable | P: `state`, `flow`, `parameter`, `integrity`. M: biochemical class (`hormone`, `enzyme`, `neurotransmitter`, …) |
| `role` | M nodes only | `readout` (used as a measured output) or `internal` (intermediate) |
| `emunctory` | P processes of elimination | `liver`, `kidney`, `gut`, `skin`, `lung`; empty otherwise (17 nodes) |
| `notes` | Free text | |

## edges.csv (491 rows)

| Column | Meaning | Values |
|---|---|---|
| `source`, `target` | Node ids | One edge per ordered pair |
| `sign` | Effect of the source on the target | `1` increases (319), `-1` decreases (160), `0` modulates without a fixed direction (12) |
| `timescale` | When the effect holds | `acute`, `chronic` or `both` (default) |
| `feedback` | The edge closes a homeostatic loop, carrying a controlled variable back to its controller | `True` (46: 23 endocrine feedbacks, 23 sensors) |
| `grade` | Evidence | `1` independent and strong (294), `2` independent and weak (133), `3` hypothesis without independent corroboration (64) |
| `channel_type` | How the effect travels | `humoral`, `wiring` (neural), `functional`, `stock-flow` (flow → state), `aggregation` (component → integrator) |
| `edge_kind` | Strata of the two ends | `M-M`, `M-P`, `P-P`, `P-M` (endpoints count as P) |
| `layer` | Source of the assertion | `physiological` (441) or `endobiogenic` (50, kept as a separate hypothesis layer) |
| `block` | System of the target node (of the source when the target is an endpoint) | Same values as `nodes.system` |
| `mechanism` | Short mechanistic description | Free text |
| `source_ref` | Reference, where recorded | Free text |
| `status` | Review state | `audited` (physiological layer) or `proposed` (hypothesis layer) |
| `note` | Version or curation note | Free text |

## Propagation rules

- **Sign of a route:** product of its edge signs. A `0` edge leaves the whole route undefined.
- **Grade of a route:** the worst (highest) grade along it.
- **Aggregation edges:** they define integrators from their components and are excluded from structural metrics, so an integrator is not counted twice.
- **Direction:** molecular perturbations (M) propagate downstream; observed processes (P) are traced upstream.
