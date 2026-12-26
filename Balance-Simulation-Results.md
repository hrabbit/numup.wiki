# Balance Simulation Results (2–6 Players)


NumUp's ruleset was calibrated using a Monte Carlo **BODMAS / PEMDAS** simulation engine across 2 to 6 players, targeting **8–12 rounds (~15–20 minutes)**, manageable no-calculator targets, zero deck starvations, and fair mixed-skill play.


## Recommended Balanced Configuration


- **Table Layout**: `NN_OP_N` (Standard, 4 cards) or `NN_OP_N_OP_N` (Advanced BODMAS, 6 cards)
- **Hand Size**: **4 Numbers + 2 Operations** (with optional discard of up to 1N + 1O before refilling)
- **Deck**: 60 Number cards (`6× 0–9`) + 44 Operation cards (`14+, 14-, 10*, 6/`)
- **Scoring**: Exact = **3 pts**, Closest = **1 pt** (ties get full points), First to **15 pts**
- **Table Replacement**: **`loser_last`** (furthest-from-target goes last for catch-up)
- **Team Play**: `shared_sum` to `10 × team_size` (`20` for 2v2/2v2v2, `30` for 3v3)


## 1. 2–6 Player Scaling (Mid-Range Layouts, 4N/2O, 3/1 → 15)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles |
| --- | --- | --- | --- | --- | --- |
| **N_OP_N_OP_N (2p)** | 7.7 ± 1.5 | 75.2% | 7 / 42 | 0.83 | 0.5 |
| **N_OP_N_OP_N (3p)** | 7.7 ± 1.2 | 86.2% | 7 / 35 | 0.86 | 1.7 |
| **N_OP_N_OP_N (4p)** | 7.3 ± 1.4 | 91.1% | 6 / 37 | 0.77 | 2.7 |
| **N_OP_N_OP_N (5p)** | 7.0 ± 1.4 | 97.2% | 7 / 28 | 0.31 | 3.7 |
| **N_OP_N_OP_N (6p)** | 7.2 ± 1.0 | 96.4% | 7 / 40 | 0.51 | 5.5 |
| **NN_OP_N (2p)** | 10.0 ± 1.9 | 59.8% | 42 / 207 | 1.00 | 1.4 |
| **NN_OP_N (3p)** | 10.1 ± 2.5 | 68.2% | 37 / 177 | 1.14 | 2.8 |
| **NN_OP_N (4p)** | 9.9 ± 1.9 | 74.6% | 42 / 260 | 1.29 | 4.3 |
| **NN_OP_N (5p)** | 9.1 ± 2.2 | 81.8% | 40 / 180 | 0.89 | 5.7 |
| **NN_OP_N (6p)** | 9.4 ± 2.2 | 85.7% | 41 / 192 | 1.34 | 8.1 |
| **NN_OP_N_OP_N (2p)** | 8.7 ± 2.2 | 65.3% | 36 / 115 | 0.71 | 1.0 |
| **NN_OP_N_OP_N (3p)** | 9.0 ± 2.0 | 76.6% | 35 / 101 | 1.17 | 2.4 |
| **NN_OP_N_OP_N (4p)** | 9.7 ± 2.0 | 82.8% | 38 / 126 | 1.63 | 4.4 |
| **NN_OP_N_OP_N (5p)** | 9.0 ± 1.9 | 88.3% | 38 / 92 | 1.11 | 5.9 |
| **NN_OP_N_OP_N (6p)** | 9.5 ± 2.1 | 87.4% | 39 / 96 | 1.43 | 8.4 |


## 2. Hand Size Split on `NN_OP_N` (4p)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles |
| --- | --- | --- | --- | --- | --- |
| **3N / 2O** | 16.8 ± 3.5 | 42.1% | 32 / 189 | 1.80 | 6.8 |
| **4N / 1O** | 14.3 ± 3.4 | 56.1% | 35 / 168 | 2.26 | 5.6 |
| **4N / 2O** | 9.9 ± 1.9 | 74.6% | 42 / 260 | 1.29 | 4.3 |
| **4N / 3O** | 8.3 ± 1.8 | 84.1% | 43 / 250 | 1.14 | 4.1 |


## 3. Replacement Order & Scaling (6p, `NN_OP_N`)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles |
| --- | --- | --- | --- | --- | --- |
| **3N/2O loser_last/fixed** | 17.9 ± 5.1 | 54.1% | 29 / 132 | 2.86 | 13.1 |
| **3N/2O loser_last/scaled** | 16.5 ± 4.2 | 55.9% | 24 / 97 | 2.23 | 11.6 |
| **3N/2O winner_last/fixed** | 14.7 ± 3.8 | 56.2% | 28 / 140 | 2.03 | 10.5 |
| **3N/2O winner_last/scaled** | 15.4 ± 4.6 | 55.7% | 25 / 144 | 2.29 | 10.7 |
| **4N/2O loser_last/fixed** | 9.4 ± 2.2 | 85.7% | 41 / 192 | 1.34 | 8.1 |
| **4N/2O loser_last/scaled** | 9.0 ± 1.7 | 86.7% | 44 / 153 | 1.09 | 7.3 |
| **4N/2O winner_last/fixed** | 8.2 ± 2.0 | 88.2% | 37 / 140 | 1.09 | 6.8 |
| **4N/2O winner_last/scaled** | 9.1 ± 1.9 | 85.8% | 46 / 245 | 1.49 | 7.2 |


## 4. Mixed-Skill Families (Optimal Adults vs. Casual/Kid 1-Op)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles | Adult Win % |
| --- | --- | --- | --- | --- | --- | --- |
| **optimal (2p)** | 10.0 ± 1.9 | 59.8% | 42 / 207 | 1.00 | 1.4 | 45.7% |
| **optimal (4p)** | 9.9 ± 1.9 | 74.6% | 42 / 260 | 1.29 | 4.3 | 42.9% |
| **optimal (6p)** | 9.4 ± 2.2 | 85.7% | 41 / 192 | 1.34 | 8.1 | 47.1% |
| **casual (2p)** | 10.7 ± 2.4 | 49.2% | 47 / 232 | 0.83 | 1.2 | 40.0% |
| **casual (4p)** | 11.3 ± 2.6 | 69.8% | 40 / 288 | 1.83 | 4.6 | 38.6% |
| **casual (6p)** | 10.8 ± 2.2 | 81.5% | 42 / 230 | 1.89 | 8.7 | 47.1% |
| **mixed (2p)** | 9.9 ± 2.0 | 60.1% | 45 / 260 | 1.17 | 1.1 | 58.6% |
| **mixed (4p)** | 10.0 ± 2.8 | 71.1% | 40 / 196 | 1.66 | 4.1 | 62.9% |
| **mixed (6p)** | 10.6 ± 2.2 | 81.4% | 43 / 296 | 1.34 | 8.9 | 57.1% |


## 5. Team Play Modes (`NN_OP_N`, 4N/2O)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles |
| --- | --- | --- | --- | --- | --- |
| **shared_best (2v2, tgt=15)** | 7.7 ± 1.4 | 73.1% | 43 / 260 | 0.74 | 3.2 |
| **shared_best (2v2v2, tgt=15)** | 7.1 ± 1.4 | 86.3% | 41 / 245 | 0.63 | 5.5 |
| **shared_best (3v3, tgt=15)** | 6.3 ± 1.4 | 85.6% | 41 / 245 | 0.31 | 4.7 |
| **shared_sum (2v2, tgt=20)** | 8.2 ± 2.0 | 72.2% | 43 / 296 | 1.26 | 3.4 |
| **shared_sum (2v2v2, tgt=20)** | 7.6 ± 1.8 | 85.4% | 42 / 231 | 1.20 | 6.1 |
| **shared_sum (3v3, tgt=30)** | 8.6 ± 2.0 | 86.7% | 39 / 225 | 1.00 | 7.2 |
| **partner_assist (2v2, tgt=15)** | 5.2 ± 0.4 | 97.8% | 46 / 196 | 0.00 | 1.0 |
| **partner_assist (2v2v2, tgt=15)** | 5.1 ± 0.3 | 99.4% | 45 / 182 | 0.00 | 2.9 |
| **partner_assist (3v3, tgt=15)** | 5.0 ± 0.2 | 99.4% | 41 / 150 | 0.00 | 1.7 |


## Baseline (v1) Layout Comparison (5N/3O)


| Configuration | Rounds | Exact-Hit % | Abs. Target (p50 / p95) | Lead Changes | Reshuffles |
| --- | --- | --- | --- | --- | --- |
| **N_OP_N (2p)** | 5.5 ± 0.8 | 95.7% | 6 / 20 | 0.13 | 0.0 |
| **N_OP_N (4p)** | 5.1 ± 0.3 | 100.0% | 5 / 32 | 0.00 | 2.1 |
| **N_OP_N (6p)** | 5.1 ± 0.3 | 99.3% | 5 / 16 | 0.00 | 4.8 |
| **N_OP_N_OP_N (2p)** | 5.5 ± 0.9 | 96.4% | 8 / 54 | 0.17 | 0.1 |
| **N_OP_N_OP_N (4p)** | 5.2 ± 0.4 | 99.4% | 9 / 45 | 0.00 | 2.4 |
| **N_OP_N_OP_N (6p)** | 5.1 ± 0.3 | 100.0% | 8 / 48 | 0.00 | 5.2 |
| **NN_OP_NN (2p)** | 7.4 ± 1.6 | 73.1% | 62 / 1775 | 0.70 | 1.2 |
| **NN_OP_NN (4p)** | 6.9 ± 1.3 | 81.6% | 68 / 2546 | 0.47 | 4.0 |
| **NN_OP_NN (6p)** | 6.5 ± 1.2 | 88.3% | 64 / 2000 | 0.37 | 8.2 |
