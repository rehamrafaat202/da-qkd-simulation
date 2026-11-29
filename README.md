# DA-QKD: simulation code and results

Companion repository of the manuscript *DA-QKD: Dynamic Adaptive Link Selection for Dual-Satellite Quantum Key Distribution* (under review, Digital Communications and Networks).

The study is a protocol-level simulation of pilot-based link selection and QBER screening for BB84 over two satellite links. It does not provide a composable finite-key security proof and does not model turbulence, pointing errors or detector effects (see Section 6.3 of the manuscript).

## Contents

| Path | What it is |
|---|---|
| `notebooks/model_v9.ipynb` | Main study: exact coverage of the interval estimators, all schemes (DA-QKD, original rule, point-estimate rule, static links, genie-aided oracle) on the same random draws, four attack scenarios, two block designs, the pilot x payload sweep, figures and CSV export. Optional last cell: validation of the sampler against Qiskit Aer. |
| `notebooks/model_v9_dynamics.ipynb` | Pilot-to-payload drift study and time-varying attacks (step, burst, target switch, reactive, pilot evasion). |
| `results/` | The CSV files behind every figure and table of the manuscript. |
| `docs/FIGURES_AND_TABLES.md` | Which file and column produces which figure or table. |

## Requirements

Python 3 with the packages in `requirements.txt`. Qiskit and Qiskit Aer are needed only for the validation cell.

## How to reproduce

1. Install the requirements: `pip install -r requirements.txt`.
2. Open `notebooks/model_v9.ipynb` and run all cells (about 15 seconds). The CSV files and figures are written to the working directory. A zip with all CSV files is created at the end of the console-summary cell.
3. Optional (about 5 minutes, needs Qiskit): the last cell runs the Qiskit Aer circuit simulation for four settings and compares it with the sampler (`DA_QKD_v9_qiskit_validation.csv`). The criterion is |z| < 3 in every row.
4. Open `notebooks/model_v9_dynamics.ipynb` and run all cells (about 2 seconds).

## Reproducibility notes

- **Sampler.** Each BB84 qubit is an independent Clifford experiment. For n transmitted qubits the number of sifted bits is Binomial(n, 1/2) and the number of errors among them is Binomial(N_sift, q) with q = nu/2 + p/4 - p nu/4 (nu: bit-flip noise, p: interception probability). The notebooks sample these distributions directly.
- **Seeds.** `numpy.random.default_rng([42, block design, scenario, attack level])`, so every setting has its own stream and does not depend on the order of execution.
- **Random streams.** The generated numbers may differ in the last digits between NumPy versions. Two independent runs of the main notebook agreed within Monte Carlo error (largest deviation 1.3 standard errors over all 8 summary files).
- **Monte Carlo.** 1000 runs per attack level (main study) and 2000 runs or repetitions (dynamics); 95% confidence intervals are 1.96 s / sqrt(M).

## Software versions used for the reported results

Python [version], NumPy [version], pandas [version], SciPy [version], Matplotlib [version], Qiskit [version], Qiskit Aer [version].

## Citation and license

Code: MIT license (see `LICENSE`). Please cite the manuscript, and the archived release [Zenodo DOI to be added].
