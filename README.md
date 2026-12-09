# Project: Network Physiology 


A signed, directed network of human physiological regulation, and an inference engine that reads medicinal plants through it.

A plant enters as the set of effects documented for it in a systematic review. The engine propagates them across the network and returns the routes that link them to regulatory systems, each with its sign and evidence grade. The model supports expert group interpretation; it does not give a single verdict.

## Status

- Available: network v1.0 (model/: 218 nodes, 491 edges), graph builder and inference engine (src/netphy/).
- In progress: tabular reports, propagation through integrator nodes, joint abduction across several effects, and a web interface.

## Model

- **Nodes:** biomolecules (M) and physiological processes (P), grouped into 15 systems.
- **Edges:** sign (+, −, ±), evidence grade (1–3), channel, feedback flag and timescale. See `docs/schema.md`.
- **Routes:** the sign of a route is the product of its edge signs; its grade is that of its weakest edge.

## Structure

```
model/        network tables
src/netphy/   code
docs/         table schema
legacy/       earlier exploratory notebook
```

## Installation

```bash
conda create -n ppeb python=3.12
conda activate ppeb
pip install -r requirements.txt
pip install -e .
```
