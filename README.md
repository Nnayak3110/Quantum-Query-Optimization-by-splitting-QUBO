# Quantum Join Ordering by Splitting the Search Space of QUBO Problems

This repository provides the reference implementation and experimental artifacts
for the paper:

Nayak, N., Winker, T., Çalıkyılmaz, U. et al. Quantum Join Ordering by Splitting the Search Space of QUBO Problems. Datenbank Spektrum 24, 21–32 (2024). https://doi.org/10.1007/s13222-024-00468-3

The work investigates join-order optimization in relational database systems by
formulating the problem as a Quadratic Unconstrained Binary Optimization (QUBO)
model and solving it using quantum and hybrid quantum–classical approaches.

---

## Overview

Join-order optimization is a core component of cost-based query optimization and
is known to be NP-hard. This project explores how quantum computing techniques—
including quantum annealing, simulated annealing, and circuit-based quantum
algorithms—can be used to accelerate the search for optimal bushy join trees.

The key contribution of this repository is an approach that **splits the QUBO
search space into smaller subproblems**, enabling join-order optimization for a
larger number of relations than previously possible on current quantum hardware.

---

## Key Contributions

- QUBO formulation for bushy join-order optimization
- Search-space splitting strategy for scalable optimization
- Support for:
  - Quantum Annealing (D-Wave)
  - Simulated Annealing
  - QAOA and VQE on circuit-based simulators
- Integration with PostgreSQL cost estimates
- Experimental evaluation on real-world and synthetic queries

## Citation

```bibtex
@article{nayak2024quantum,
  title={Quantum Join Ordering by Splitting the Search Space of QUBO Problems},
  author={Nayak, Nitin and Winker, Tobias and {\c{C}}al{\i}ky{\i}lmaz, Umut and Groppe, Sven and Groppe, Jinghua},
  journal={Datenbank-Spektrum},
  volume={24},
  number={1},
  pages={21--32},
  year={2024},
  publisher={Springer}
}
