<div align="center">

# 🎨 Deep Dive in Graph Coloring Algorithms (`gcol`)

**Experimental Analysis and Optimization of Greedy Graph Coloring Algorithms**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-8%20DIMACS%20%2B%2031%20Synthetic-1F4E79?style=for-the-badge)](#experimental-results)
[![Web UI](https://img.shields.io/badge/Web%20UI-Zero--Dependency%20HTTP%20%2B%20HTML5%20Canvas-0D9488?style=for-the-badge)](#interactive-web-workbench)
[![Tests](https://img.shields.io/badge/Pytest-Verified-16A34A?style=for-the-badge)](#quick-start)

*Advanced Algorithms Lab `[17M15CS111]` — Department of Computer Science and Engineering, Jaypee Institute of Information Technology (JIIT), Sector 62, Noida*

</div>

---

## 📌 Overview

The **Graph Vertex Coloring Problem (GCP)** assigns discrete color labels to the vertices of a simple undirected graph $G = (V, E)$ with $n = |V|$ vertices and $m = |E|$ edges such that no two adjacent vertices share the same color. Computing the minimum number of colors—the **chromatic number** $\chi(G)$—is **NP-hard**, and even approximating $\chi(G)$ within $n^{1-\varepsilon}$ is NP-hard unless $\text{P} = \text{NP}$.

This repository delivers a modular Python graph coloring library (`gcol`), an automated multi-seed benchmarking suite, an exact DSATUR-based Branch-and-Bound solver, a zero-dependency interactive Web Visualization Workbench (`app.py` + `web/index.html`), and the complete 17-page academic research report comparing four constructive heuristics:

| # | Algorithm | Ordering Strategy | Preprocessing & Tie-Breaking | Time Complexity | Space |
|---|---|---|---|---|---|
| 1 | **Basic Greedy (First-Fit)** | Static natural / seed-permuted | None | $\mathcal{O}(n + m)$ | $\mathcal{O}(n + m)$ |
| 2 | **Welsh-Powell** | Static non-increasing degree $d(v)$ | Degree Timsort (First-Fit & Sweep) | $\mathcal{O}(n \log n + m)$ | $\mathcal{O}(n + m)$ |
| 3 | **Standard DSATUR** | Dynamic max `sat(v)`, `udeg(v)` | Lazy-deletion binary heap (+ naive $\mathcal{O}(n^2)$ verifier) | $\mathcal{O}((n + m) \log n)$ | $\mathcal{O}(n + m)$ |
| 4 | **Improved DSATUR** | Dynamic `sat(v)`, `udeg(v)` + **Sewell Rule** | **Multi-start Clique LB** ($\omega_g$), **LB-Core Peeling**, **Non-Adjacent Domination** | $\mathcal{O}((n + m)\log n + R)$ | $\mathcal{O}(n + m)$ |
| ★ | **Exact Solver (Verifier)** | Clique-seeded DSATUR Branch-and-Bound | Exact $\chi(G)$ certification for small graphs ($n \le 51$) | Exponential (exact) | $\mathcal{O}(n + m)$ |

---

## 🖥️ Interactive Web Workbench

Launch the built-in Python server (`python app.py`) to run all four algorithms side by side on any DIMACS or synthetic graph and explore proper vertex colorings directly on an interactive HTML5 Canvas.

<p align="center">
  <img src="Figures/ui_screenshot1_dashboard.png" alt="Interactive Web Dashboard comparing all four algorithms on ER(n=24, p=0.25)" width="92%"/>
  <br/>
  <em>Live Web Dashboard: Welsh-Powell, DSATUR, and Improved DSATUR achieve optimal k = χ = 4 colors on ER(24, 0.25) — a 20% gain over Basic Greedy's 5 colors.</em>
</p>

| Random Graph Proper 4-Coloring (`ER(24, 0.25)`) | Odd Cycle Graph Coloring (`C_5`, $\chi = 3$) |
|---|---|
| <img src="Figures/ui_screenshot2_er_canvas.png" alt="HTML5 Canvas rendering of ER(24, 0.25) 4-coloring" width="100%"/> | <img src="Figures/ui_screenshot3_cycle_canvas.png" alt="Circular layout visualization of Odd Cycle C_5" width="100%"/> |

---

## 🏗️ System Architecture & Improved DSATUR Pipeline

`gcol` uses a custom slot-based adjacency-set representation (`gcol.graph.Graph` with `__slots__ = ('n', 'adj', 'name')`) to eliminate NetworkX dictionary overhead during benchmarking, paired with an Improved DSATUR pipeline inspired by **Schidler & Szeider (2023)** and **Sewell (1996)**.

| Modular System Architecture | Five-Stage Improved DSATUR Pipeline |
|---|---|
| <img src="Figures/diag1_architecture.png" alt="Overall System Architecture of gcol" width="100%"/> | <img src="Figures/diag7_improved_dsatur.png" alt="Five-Stage Pipeline of Improved DSATUR" width="100%"/> |

### Key Optimizations in Improved DSATUR (`gcol/algorithms/improved_dsatur.py`)
1. **Multi-Start Greedy Maximal Clique Lower Bound (`greedy_clique`)**: Discovers a strong clique $Q$ from top-degree starts ($\omega_g = |Q| \le \omega(G) \le \chi(G)$) and pre-colors $Q$ with $\{0, \dots, |Q|-1\}$.
2. **Iterative Low-Degree LB-Core Peeling (`reduce_graph`)**: Repeatedly removes vertices with $\deg(v) < \text{LB}$ onto a LIFO reconstruction stack (guaranteed colorable without increasing the color count).
3. **Pivot-Accelerated Non-Adjacent Domination Reduction**: Eliminates vertex $u$ whenever a non-adjacent vertex $v$ satisfies $N(u) \subseteq N(v)$ within a bounded operation budget.
4. **Sewell's Maximum-Constraint Tie-Breaking**: Breaks equal `(sat(v), udeg(v))` ties by maximizing shared available colors with uncolored neighbors: $\text{SewellScore}(v) = \sum_{u \in N(v) \cap U} |A(v) \cap A(u)|$.

---

## 📊 Experimental Results

All four heuristics were benchmarked over **10 independent tie-breaking seeds** across **8 standard DIMACS instances** and **31 synthetic graph configurations** (Erdős–Rényi, Barabási–Albert, Random Geometric, Cycle, Complete, and adversarial Crown graphs).

| DIMACS Colors Used vs. Known $\chi(G)$ | Runtime Scaling & Heap vs. Naive Speedup |
|---|---|
| <img src="Figures/fig1_dimacs_colors.png" alt="DIMACS Colors Used vs Known Chromatic Number" width="100%"/> | <img src="Figures/fig4_time_vs_n.png" alt="Runtime Scaling and Heap vs Naive DSATUR Speedup" width="100%"/> |

| Edge Density Impact on Erdős–Rényi Graphs | Ablation Study & Reduction Shrinkage (%) |
|---|---|
| <img src="Figures/fig5_density_impact.png" alt="Impact of Edge Density p on ER Graphs" width="100%"/> | <img src="Figures/fig10_ablation_and_reduction.png" alt="Ablation Study and Vertex Reduction Shrinkage" width="100%"/> |

### Highlighted Benchmark Summary

| Benchmark Graph | $n$ | $m$ | Known $\chi$ | Basic Greedy $k$ | Welsh-Powell $k$ | Std DSATUR $k$ | **Improved DSATUR $k$** | Reduction Shrinkage |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `queen5_5` | 25 | 160 | 5 | 7.40 | 6.40 | **5.00** | **5.00** (min 5) | 0.0% |
| `queen8_8` | 64 | 728 | 9 | 12.40 | 13.50 | 11.40 | **11.00** (min 10) | 0.0% |
| `jean` | 80 | 254 | 10 | 10.40 | 10.00 | 10.00 | **10.00** (min 10) | **100.0%** |
| `anna` | 138 | 493 | 11 | 11.30 | 11.00 | 11.00 | **11.00** (min 11) | **100.0%** |
| `huck` | 74 | 301 | 11 | 11.00 | 11.00 | 11.00 | **11.00** (min 11) | **100.0%** |
| `le450_15a` | 450 | 8,168 | 15 | 22.30 | 18.10 | **16.90** | **16.90** (min 16) | 9.6% |
| `BA(500, m=2)` | 500 | 996 | — | 6.23 | 4.00 | 3.10 | **3.00** (-51.87%) | **100.0%** |
| `RGG(1000, r=0.1)` | 1,000 | 14,288 | — | 24.67 | 22.37 | 21.37 | **21.33** (-13.51%) | **73.5%** |

- **Up to 51.87% fewer colors** than Basic Greedy on scale-free networks (`BA(500, 2)`) and **24.22% fewer colors** on `le450_15a`.
- **100% vertex reduction** prior to DSATUR on sparse real-world benchmarks (`anna`, `jean`, `huck`), cutting peak memory by **$6\times\text{–}8\times$** (10.8 KB vs. 64.1 KB on `anna`).
- **3.44× runtime speedup** from our Lazy Binary Heap DSATUR over Naive $\mathcal{O}(n^2)$ DSATUR at $n = 2000$.
- **Exact Chromatic Certification**: Verified $k / \chi(G) = 1.00$ for Improved DSATUR across all tested small benchmarks ($n \le 51$) via our Branch-and-Bound solver.

---

## 🚀 Quick Start

### 1. Clone the Repository
```powershell
git clone https://github.com/ahsansabeeh910/Deep-Dive-in-Graph-Coloring-Algorithms.git
cd Deep-Dive-in-Graph-Coloring-Algorithms
```

### 2. Configure Environment Variables (Safe `.env` Setup)
Copy the safe template to your local `.env` file (automatically ignored by `.gitignore` so API keys and secrets are never pushed to GitHub):
```powershell
Copy-Item .env.example .env
```

### 3. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 4. Launch the Interactive Web Application
```powershell
python app.py
```
Open **`http://127.0.0.1:8000`** in your browser.

### 5. Run Benchmarks & Automated Tests
```powershell
# Run the full DIMACS + synthetic benchmark suite
python run_experiments.py

# Run unit & correctness tests (zero edge conflicts verified)
pytest -v
```

---

## 🔒 Environment & Secret Protection

- Local secrets and runtime settings live in `.env`, which is strictly excluded in [`.gitignore`](.gitignore) (alongside `.env.*`, `*.env`, `*.key`, `*.pem`, `secrets.json`, and `credentials.json`).
- Only the placeholder template [`.env.example`](.env.example) is tracked in Git—**zero API keys or credentials are committed**.

---

## 📁 Repository Structure

```text
├── gcol/                           # Core Python Graph Coloring Package
│   ├── graph.py                    # Slot-based undirected Graph & induced subgraph extraction
│   ├── coloring.py                 # First-Fit primitives, tie-break ranks & properness verifier
│   ├── bounds.py                   # Multi-start greedy clique LB & degree/domination reductions
│   ├── dimacs.py                   # DIMACS (.col) benchmark loader
│   ├── generators.py               # Synthetic graph generators (ER, BA, RGG, Cycle, Complete, Crown)
│   └── algorithms/
│       ├── greedy.py               # Basic Greedy (First-Fit)
│       ├── welsh_powell.py         # Welsh-Powell (First-Fit & Classical Sweep)
│       ├── dsatur.py               # Standard DSATUR (Lazy Heap & Naive O(n^2) Verifier)
│       ├── improved_dsatur.py      # Improved DSATUR (Clique LB + Reductions + Sewell Rule)
│       └── exact.py                # Exact DSATUR-based Branch-and-Bound Solver
├── data/                           # 8 DIMACS .col Benchmark Instances
├── web/index.html                  # Interactive HTML5 Canvas & Comparison UI
├── app.py                          # Zero-dependency Python REST Backend (loads .env)
├── run_experiments.py              # Main multi-seed experimental benchmark runner
├── generate_report_data.py         # CSV metrics, ablation tables & exact B&B runner
├── generate_report_figures.py      # High-DPI diagrams, flowcharts & empirical plot generator
├── build_final_report.py           # Automated builder for the final 17-page academic report
├── Advanced_Algorithms_Mini_Project_Report.pdf   # Final 17-Page Research Report (PDF)
├── Experimental_Results/           # Exported CSV experimental datasets & ablations
├── Figures/                        # High-DPI architecture diagrams, plots & Web UI screenshots
├── tests/test_algorithms.py        # Automated Pytest verification suite
├── .env.example                    # Safe environment variable template
├── .gitignore                      # Strict secret, cache & build artifact exclusions
└── LICENSE                         # MIT License
```

---

## 👥 Authors & Acknowledgments

| Student Name | Roll Number |
|---|---|
| **Sabeeh Ahsan** | 22803006 |
| **Harleen Kaur** | 22803009 |
| **Tanmay Butta** | 22803014 |
| **Aryan Khanna** | 22803028 |

**Faculty Advisors:** Dr. Taj Alam and Deepti Singh, Assistant Professors, Department of CSE, JIIT Noida.

### Key References
- A. Schidler and S. Szeider, *"SAT-boosted tabu search for coloring massive graphs,"* ACM J. Exp. Algorithmics, vol. 28, art. 1.5, 2023.
- D. Brélaz, *"New methods to color the vertices of a graph,"* Communications of the ACM, vol. 22, no. 4, pp. 251–256, 1979.
- D. J. A. Welsh and M. B. Powell, *"An upper bound for the chromatic number of a graph and its application to timetabling problems,"* The Computer Journal, vol. 10, no. 1, pp. 85–86, 1967.
- E. C. Sewell, *"An exact algorithm for the graph coloring problem,"* Second DIMACS Implementation Challenge, AMS, vol. 26, pp. 359–373, 1996.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.
