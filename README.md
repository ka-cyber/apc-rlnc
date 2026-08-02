# APC-RLNC: Adaptive Peer Clustering with Hierarchical Random Linear Network Coding for Resilient Decentralized Wireless Networks

Official open-source implementation and hardware validation testbed artifacts for **APC-RLNC**, an adaptive clustering and hierarchical network coding framework for AI-native 6G decentralized wireless networks and Open-RAN (O-RAN) architectures.

> **Rebuild notice:** this repository was reconstructed from the accompanying manuscript after the original repo/data were lost. The algorithms are implemented faithfully from the paper's equations and are tested against the paper's own closed-form formulas — see `docs/reference_results/README.md` for exactly what is a verbatim transcription of the manuscript, what is freshly regenerated, and two arithmetic discrepancies between the manuscript's formulas and its worked examples that are worth fixing before submission.

---

## 💡 Overview

Decentralized wireless collectives (vehicular swarms, edge AI networks, IoT clusters) face link quality heterogeneity and dynamic topology churn. Classic Random Linear Network Coding (RLNC) scales poorly under these asymmetric channel conditions because reliable peers waste bandwidth on excessive redundancy, while unreliable peers experience throughput collapse.

**APC-RLNC** addresses this by dynamically clustering wireless peers according to an Exponentially Weighted Moving Average (EWMA) link reliability metric, then applying multi-tier RLNC within and across clusters.

### Key Contributions
1. **Online Optimization Framework:** Clustering as an online convex optimization problem with provable regret bounds under Follow-the-Regularized-Leader (FTRL) (Theorem 2).
2. **Hierarchical RLNC Architecture:** Intra-cluster local RLNC over GF(256), plus inter-cluster "bridge" packet exchanges for cross-cluster resilience (Theorem 1).
3. **Dual-Validation Engine:** A discrete-event Python simulator plus a testbed deployment stack for edge hardware (Go clustering daemon + C++ RLNC coding layer, orchestrated with Kubernetes).

---

## 🛠 Repository Architecture

```text
├── simulation/                # High-fidelity discrete-event Python simulator
│   ├── core/                  # EWMA scoring, clustering (Algorithm 1), FTRL regret, channel models
│   ├── networks/               # Topology (churn) and mobility (random waypoint) models
│   ├── coding/                 # GF(256) arithmetic, RLNC encode/decode, hierarchical coding
│   ├── tests/                  # pytest suite validating every equation against the manuscript
│   ├── run_sim.py               # Simulation entry point (CLI)
│   └── setup.py                 # Builds the optional Cython-accelerated GF(256) extension
│
├── testbed/                    # Embedded system deployment stack for edge devices
│   ├── clustering-go/           # Go implementation of Algorithm 1 over real UDP gossip
│   ├── rlnc-cpp/                 # C++ GF(256)/RLNC library (self-contained kodo-cpp substitute)
│   ├── orchestration/            # Kubernetes manifests (DaemonSet, Deployment, xApp scaffold)
│   └── network-emulation/         # tc/netem script emulating the paper's 2-state Markov channel
│
└── docs/
    └── reference_results/         # Tables 1-4 (transcribed) + Figures 3-4 (see provenance README)
```

---

## 📊 Reported Performance (from the manuscript — see `docs/reference_results/`)

* **Nominal Conditions (30 Nodes, 2% Churn):** 10% lower latency, 20% higher cluster retention vs. Random.
* **High-Mobility Vehicular Networks:** 5.2 percentage point PDR gain over uniform RLNC.
* **Burst-Error Channels (50-packet bursts):** >98% PDR vs. baselines collapsing to 90-92%.
* **Energy Draw:** 12.7% reduction per successfully delivered generation vs. Random.

These are the manuscript's own published numbers. The rebuilt simulator can regenerate comparable (not bit-identical — the original random seeds/run logs were lost) results; see `docs/reference_results/README.md` for exactly what's verbatim vs. regenerated.

---

## 🚀 Getting Started

### Prerequisites

* **Simulation:** Python 3.12+, a C/C++ compiler (only needed for the optional Cython acceleration — the pure-Python path works out of the box).
* **Testbed Stack:** Go 1.22+, CMake 3.22+, and a Linux kernel with `iproute2` (`tc`/`netem` enabled).

### 1. Running the Simulation Platform

```bash
cd simulation
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Optional: compile the Cython-accelerated GF(256) extension (~5x speedup
# on the encode/decode hot loop). The pure-Python path works fine without
# this step.
python setup.py build_ext --inplace
```

Run a single simulation configuration or sweep:

```bash
# Matches the paper's burst-error evaluation (Section 7.4)
python run_sim.py --nodes 100 --channel markov --burst-duration 50 --runs 50

# Compare schemes directly
python run_sim.py --nodes 30 --channel bernoulli --scheme random --runs 20
python run_sim.py --nodes 30 --channel bernoulli --scheme apc    --runs 20
```

Run the test suite (validates GF(256), RLNC round-trips, EWMA, clustering, and FTRL regret against the manuscript's equations):

```bash
python -m pytest tests/ -v
```

Validate the paper's Theorem 1 / Theorem 2 closed-form claims directly:

```bash
python -m core.analytical_check
```

### 2. Deploying the Testbed Stack (Edge Hardware)

#### Build and run the distributed gossip clustering daemon:
```bash
cd testbed/clustering-go
go build -o apc-cluster-daemon .
./apc-cluster-daemon --interface=wlan0 --epoch-duration=1.5s
```

#### Build and run the RLNC coding library demo:
```bash
cd testbed/rlnc-cpp
mkdir build && cd build && cmake .. && make
./rlnc_demo --K 32 --R 16 --p 0.225 --trials 2000
```
> `testbed/rlnc-cpp` is a self-contained, MIT-licensed GF(256)/RLNC
> implementation that mirrors `simulation/coding/rlnc.py` bit-for-bit. It is
> **not** kodo-cpp — kodo-cpp (Steinwurf ApS) is commercially licensed and
> its source can't be bundled here. If you hold a kodo-cpp license, see the
> `USE_KODO_CPP` option in `testbed/rlnc-cpp/CMakeLists.txt`.

#### Emulate lossy channel conditions via `tc/netem`:
```bash
cd testbed/network-emulation
sudo ./emulate_channels.sh apply --interface wlan0 \
    --loss-good 0.05 --loss-bad 0.40 --transition 0.10
```

#### Deploy on Kubernetes:
```bash
kubectl apply -f testbed/orchestration/namespace.yaml
kubectl apply -f testbed/orchestration/configmap.yaml
kubectl apply -f testbed/orchestration/clustering-daemonset.yaml
kubectl apply -f testbed/orchestration/rlnc-service-deployment.yaml
# Conceptual O-RAN near-RT RIC xApp scaffold (see file header for scope notes):
kubectl apply -f testbed/orchestration/xapp-emulation.yaml
```

---

## 📐 Mathematical Grounding & Verifications

`simulation/core/analytical_check.py` validates the closed-form claims in Section 4 against both direct numerical evaluation and Monte Carlo simulation:

* **Theorem 1 (Hierarchical Success Probability):** the closed-form and Monte Carlo estimates agree to within ~0.2-2% of each other. They do **not** currently agree with the manuscript's own worked example (0.989 vs. ~0.971 at R_c=16) — see the script's output for the exact discrepancy and what R_c would be needed to match.
* **Theorem 2 (Online Optimization Regret):** the FTRL implementation in `core/ftrl.py` empirically tracks the `G²√(2T)` bound; the manuscript's "~0.25" worked example appears to use a different, undeclared formula — also flagged by the script.

---

## 📑 Citation & References

```bibtex
@article{krishnan2026adaptive,
  title={Adaptive Peer Clustering with Hierarchical Random Linear Network Coding for Resilient Decentralized Wireless Networks},
  author={Krishnan K, Navaneetha and Geetha, B. T.},
  journal={Submitted to IEEE Transactions on Wireless Communications},
  year={2026}
}
```

### Key Literature Baselines Referenced
* **[Pandi2017]** S. Pandi et al., "PACE: Redundancy engineering in RLNC for low-latency communication," *IEEE Access*.
* **[Dilanchian2024]** R. Dilanchian et al., "Adjustable random linear network coding (ARLNC)," *Digital Communications and Networks*.
* **[Boyd2004]** S. Boyd and L. Xiao, "Optimal distributed averaging," *IEEE Transactions on Information Theory*.

Note: `simulation/run_sim.py` implements the `random`, `static`, and `apc` schemes described in this repository. It does not reimplement PACE or ARLNC themselves (those are separate published algorithms) — Table 1/2's PACE/ARLNC rows are transcribed from the manuscript in `docs/reference_results/`, not regenerated by this code.

---

## 📄 License

MIT License — see [LICENSE](LICENSE). `testbed/rlnc-cpp` substitutes a self-contained MIT-licensed implementation in place of the commercially-licensed `kodo-cpp` library referenced in the manuscript; see that directory's notes for details.
