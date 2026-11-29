# Which file produces which figure or table

All files are in `results/`. Block designs: `large` = 200 pilot qubits per link and 10,000 payload qubits; `small` = 100 pilot qubits per link and 500 payload qubits. Scenarios: `A_S2_attacked`, `B_S1_attacked`, `C_both_attacked`, and `A_S2_attacked_res002` (2% residual interception on S1, sensitivity). In the `summary` files the column `policy` selects the scheme.

| Manuscript element | File (and columns) |
|---|---|
| Net key yield, Eve attacks S2 / S1 / both links (realistic block) | `DA_QKD_v9_large_summary_{A_S2_attacked, B_S1_attacked, C_both_attacked}.csv` (`net_bits_per_block`, `net_bits_per_block_ci`) |
| QBER of the accepted blocks | `DA_QKD_v9_large_summary_A_S2_attacked.csv` (`qber_accepted_blocks`) |
| Share of blocks routed over S1 | `DA_QKD_v9_large_summary_{A_S2_attacked, B_S1_attacked}.csv` (`S1_selected_rate`, policy DA-QKD) |
| Short block table | `DA_QKD_v9_small_summary_{A_S2_attacked, B_S1_attacked}.csv` (`net_bits_per_block`) |
| Screening table (acceptance, false acceptance) | `DA_QKD_v9_{large, small}_summary_{A_S2_attacked, B_S1_attacked, C_both_attacked}.csv` (`audit_accept_rate`, `false_accept_rate`) |
| Gap to the genie-aided oracle | `DA_QKD_v9_{large, small}_oracle_gap_*.csv` |
| Paired differences between schemes | `DA_QKD_v9_{large, small}_paired_*.csv` |
| Residual interception on S1 (sensitivity) | `DA_QKD_v9_{large, small}_summary_A_S2_attacked_res002.csv` |
| Pilot and payload size table | `DA_QKD_v9_block_design_sweep.csv` |
| Exact coverage table | `DA_QKD_v9_CI_coverage.csv` |
| Attacks that change over time (table and per-block series) | `DA_QKD_v9_dyn_attacks.csv`, `DA_QKD_v9_dyn_attacks_timeseries.csv` |
| Pilot-to-payload drift table | `DA_QKD_v9_dyn_drift.csv` |
| Validation of the sampler against Qiskit Aer | `DA_QKD_v9_qiskit_validation.csv` (written by the last cell of `model_v9.ipynb`; add it to `results/`) |
