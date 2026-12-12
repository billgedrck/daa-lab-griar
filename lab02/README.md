
# Lab 02: Benchmarking Basics — Watching Big-O Happen

**Course:** BSCS 2206L — Design, Analysis and Algorithm Technologies (Lab)  

## Key Benchmark Findings
- **Operation Counts & Doubling Test:** `linear_ops` doubled (~2x ratio), `nlogn_ops` grew slightly faster than 2x (~2.1x–2.3x), and `quadratic_ops` quadrupled (~4x ratio) whenever $n$ doubled. `constant_ops` and `log_ops` produced noisy timing ratios due to microsecond-scale Python overhead.
- **Growth Visualization (`growth.png`):** Plotting on a log-log scale cleanly separates all five growth rates, showing $\Theta(n^2)$ with a steeper slope (slope 2) than $\Theta(n)$ (slope 1).
- **Duplicate Checker Showdown:**
  - `all_unique` (nested loops) and `all_unique_ai` (list slicing `A[i+1:]` inside a loop) both scaled quadratically ($\Theta(n^2)$, ~4x doubling ratio) in the worst case.
  - `all_unique_set` scaled linearly ($\Theta(n)$) by trading $\Theta(n)$ extra memory for $O(1)$ hash-set lookups.
- **Linear Search Cases ($n = 1,000$):** Best case took `1` check, worst case took `1,000` checks, and 1,000 random trials averaged `[YOUR_AVERAGE]` checks (matching the theoretical $(n + 1) / 2 = 500.5$).
