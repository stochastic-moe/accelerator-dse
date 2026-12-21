# Accelerator Design Space Exploration

A research and engineering framework for AI accelerator architecture
modeling, performance analysis, and design space exploration using
AccelForge and HWComponents.

## Research Objectives

- Analytical modeling of spatial accelerator architectures
- Tensor computation and workload characterization
- Spatial and temporal mapping optimization
- Dataflow and memory hierarchy exploration
- Computational utilization and bandwidth analysis
- Power, performance, and area (PPA) optimization
- Multi-objective optimization and Pareto analysis
- Reinforcement learning for architecture exploration
- RTL implementation and analytical model validation

## Repository Structure

| Directory | Description |
|-----------|-------------|
| architectures | Hardware architecture specifications |
| components | Hardware component cost models |
| workloads | CNN, GEMM and transformer workloads |
| mappings | Dataflow and scheduling specifications |
| experiments | Design space exploration experiments |
| notebooks | Interactive analysis and derivations |
| scripts | Automation and optimization algorithms |
| results | Generated experimental results |
| rtl | SystemVerilog implementations |
| tests | Verification and model validation |
| docs | Technical documentation |

## Planned Architecture Studies

- Eyeriss and row-stationary dataflow
- Systolic arrays
- Weight-stationary and output-stationary architectures
- Custom spatial accelerators

## Development Environment

- Python 3.12
- AccelForge 1.0.569
- HWComponents 1.0.114
- Ubuntu 24.04 / WSL2

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Project Status

Initial development. The repository establishes the foundation
for progressive architecture studies and reproducible experiments.
