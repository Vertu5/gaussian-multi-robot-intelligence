# Gaussian-based Uncertainty-Aware Modelling for Multi-Robot Intelligence

A series of **7 interactive Jupyter notebooks** that build, from first principles, the mathematical and computational foundations for uncertainty-aware multi-robot systems — spanning Gaussian distributions, Gaussian Processes, 3D Gaussian Splatting, SLAM, consensus protocols, and blockchain-based decentralised coordination.

---

## Overview

This project provides a progressive, self-contained curriculum where each notebook builds on the previous ones. The unifying thread is the **Gaussian distribution** and its remarkable properties — closure under conditioning, marginalisation, and products — which enable principled uncertainty quantification across all layers of a multi-robot system.

## Notebooks

| # | Notebook | Topics |
|---|----------|--------|
| 1 | [Gaussian Distribution](01_Gaussian_Distribution.ipynb) | Random variables, PDF/CDF, univariate & multivariate Gaussians, Central Limit Theorem, marginal & conditional distributions, Bayesian updates, KL divergence |
| 2 | [Gaussian Processes](02_Gaussian_Processes.ipynb) | GP prior & posterior, kernel functions (RBF, Matérn, periodic), GP regression, hyperparameter optimisation, noisy observations, computational considerations |
| 3 | [Gaussian Processes for Robot Swarms](03_Gaussian_Processes_for_Swarm.ipynb) | Multi-robot mapping, centralised & decentralised GP fusion, Product of Experts, consensus algorithms for distributed GPs, uncertainty-driven exploration, outlier rejection |
| 4 | [Gaussian Splatting](04_Gaussian_Splatting.ipynb) | 3D Gaussian primitives, splatting projection, alpha compositing, differentiable rendering, adaptive density control, multi-robot perception, uncertainty in splatting |
| 5 | [SLAM & Gaussian State Estimation](05_SLAM_Gaussian_State_Estimation.ipynb) | Kalman Filter, Extended Kalman Filter, EKF-SLAM, graph-based SLAM, loop closure, multi-robot SLAM, GPs for SLAM |
| 6 | [Consensus Protocols](06_Consensus_Protocols.ipynb) | Communication graphs, average consensus, convergence analysis, consensus on Gaussian beliefs, Metropolis-Hastings weights, dynamic topologies, Byzantine fault tolerance, formation control |
| 7 | [Blockchain & Smart Contracts](07_Blockchain_Smart_Contracts.ipynb) | Distributed ledgers, blockchain data structures, consensus mechanisms, smart contracts, Gaussian-based trust/reputation on-chain, decentralised decision making, reward & incentive design |

## Visual Highlights

The notebooks include rich visualisations and animations stored in the `gifs/` folder:

- **3D Gaussian scene rotation** — visualising Gaussian primitives in 3D space
- **Alpha compositing layers** — differentiable rendering pipeline
- **EKF-SLAM building** — real-time state estimation with landmark discovery
- **Kalman filter predict-update** — the core Bayesian filtering cycle
- **Loop closure correction** — correcting drift in graph-based SLAM
- **Splatting optimisation progress** — iterative scene reconstruction
- **Full pipeline orbit** — end-to-end Gaussian splatting rendering

## Getting Started

### Prerequisites

- Python 3.10+
- Jupyter Notebook or JupyterLab

### Installation

```bash
# Clone the repository
git clone https://github.com/Vertu5/gaussian-multi-robot-intelligence.git
cd gaussian-multi-robot-intelligence

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt
```

### Run the notebooks

```bash
jupyter lab
```

Then open the notebooks in order, starting with `01_Gaussian_Distribution.ipynb`.

## Dependencies

Core libraries used across the notebooks:

| Library | Purpose |
|---------|---------|
| **NumPy** | Numerical computation, linear algebra |
| **SciPy** | Statistical distributions, optimisation |
| **Matplotlib** | Visualisation, animations |
| **Pillow** | Image processing for GIF generation |
| **IPyWidgets** | Interactive widgets in notebooks |

See [requirements.txt](requirements.txt) for the full pinned dependency list.

## Project Structure

```
├── 01_Gaussian_Distribution.ipynb          # Foundations of Gaussian distributions
├── 02_Gaussian_Processes.ipynb             # GP regression and kernels
├── 03_Gaussian_Processes_for_Swarm.ipynb   # Decentralised GP fusion for swarms
├── 04_Gaussian_Splatting.ipynb             # 3D Gaussian Splatting rendering
├── 05_SLAM_Gaussian_State_Estimation.ipynb # Kalman filtering and SLAM
├── 06_Consensus_Protocols.ipynb            # Distributed consensus theory
├── 07_Blockchain_Smart_Contracts.ipynb     # Blockchain-based coordination
├── gifs/                                   # Generated animations
├── requirements.txt                        # Python dependencies
└── README.md
```

## Recommended Reading Order

The notebooks are designed to be read **sequentially**. Each notebook references concepts and formulas from earlier ones:

1. **Notebook 1** lays the mathematical bedrock (Gaussian conditioning, products)
2. **Notebook 2** extends to infinite dimensions (Gaussian Processes)
3. **Notebook 3** applies GPs to the multi-robot setting
4. **Notebook 4** uses Gaussians for 3D scene representation
5. **Notebook 5** applies Gaussian state estimation to SLAM
6. **Notebook 6** formalises distributed consensus theory
7. **Notebook 7** adds blockchain infrastructure for trust and coordination

## License

This project is released under the [MIT License](LICENSE).

## Acknowledgements

This notebook series is part of a PhD research project on uncertainty-aware multi-robot intelligence, exploring the intersection of Gaussian probabilistic models, distributed systems, and decentralised coordination.
