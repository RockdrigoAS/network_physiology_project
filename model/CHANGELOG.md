# Changelog

## v1.0 (2026-12-09)

Changes from v0, the first version of the tables.

- **Nodes:** 202 → 218. 19 added (mainly mineral metabolism, thermoregulation, ventilation and autonomic tone). `Glucose` merged into `glycemia`, `capillary_resistance` replaced by `capillary_permeability`, `Protein load` renamed `protein_load`.
- **Edges:** 403 → 491. 104 added, including process → biomolecule edges that close regulatory loops; 16 removed or rerouted; one sign corrected.
- **Columns:** new `system` and `emunctory` (nodes), `timescale` and `feedback` (edges). `block` now gives the system of the target node.
- All labels and free text in English.
