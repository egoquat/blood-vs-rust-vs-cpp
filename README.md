# Blood vs Rust vs C++ — Runtime Benchmark Prompt

Compare 35 workloads on one machine using matched implementations and optimized real-world code. This repository contains the prompt. Your coding agent builds and runs the suite.

**Copy the entire prompt** using the copy button in the top-right corner of the block below. Paste it into a coding agent with terminal access on the machine you want to test. No edits are required.

The full run can take hours. It includes 1 GB file writes and repeated trials. The report defaults to Korean. For English results, append `Write the report and results in English.`

## Copy and paste

```text
Build and run a reproducible benchmark suite comparing Anomaly's Blood
(https://github.com/anomalyco/blood), Rust, and C++ on the same machine. Evaluate runtime
performance only. Exclude compilation time, developer productivity, syntax, and ease of use.

Report elapsed time for each workload. Lower is faster. Save code, raw measurements, and
commands locally under benchmark/. Do not upload anything.

Execution plan
- Start by checking shell access, available toolchains, CPU limits, memory, free disk space,
  and time budget. If you cannot run commands, say "Not run", provide runnable setup
  instructions, and make no performance claims.
- Default to the full suite. First verify the harness with small untimed checks for IDs 03, 06,
  and 08. Then run all 35 workloads in both tracks. Never mix smoke checks with timed results.
- Save progress after each configuration. If interrupted, report completed, failed,
  unsupported, and pending cases separately. Provide a command to resume. Never extrapolate
  missing results.
- Use a separate working directory for each run. Keep file I/O inside it and use loopback for
  network workloads. Do not change system-wide settings.

Section 1. Test environment

- Run all three languages on the same physical machine. Record the CPU, cache sizes, RAM, OS,
  and exact compiler versions.
- Use the latest official stable releases available at the time of testing for Rust and Clang.
  Use the latest public release of Anomaly's Blood.
- Use C++23 with Clang as the primary C++ configuration. If possible, report GCC separately.
- Use release builds with equivalent optimization levels (O3), the same target architecture and
  SIMD instruction sets, and consistent link-time optimization settings. Disable LTO for all
  three if equivalent support is unavailable.
- Pin single-threaded runs to the same CPU core. Use the same set of cores for each parallel
  configuration. Minimize interference from background activity, thermal throttling, and clock
  fluctuations.
- Report single-threaded and multithreaded results separately. Include the exact build commands
  and disclose any differences in compiler settings.

Section 2. Two comparison tracks

Run each workload in two tracks. Keep their results separate throughout the report.

A. Matched implementations

Use the same algorithms, data structures, memory layouts, numeric types, precision, input data,
random seeds, operation counts, allocation policies, and thread counts. Match error handling
and safety requirements. Avoid giving one implementation exclusive access to an optimized
external native library.

B. Optimized real-world implementations

Use idiomatic optimizations and high-performance standard or third-party libraries in each
language. Give each implementation comparable tuning effort. Document all libraries, versions,
and optimizations. Flag calls into external C or C++ libraries so readers can identify shared
implementations.

Section 3. Workloads

Use identical inputs across languages. Before timing, save a machine-readable manifest of all
parameters, including data distributions, image formats, and network payloads. Use seed 42 for
a single shared input generator. Record its algorithm and input checksums. Use the same
fixtures across tracks and preserve the manifest for reruns. Fix 4K at 3840 × 2160 and use
decimal MB and GB.

01. [CPU] 1 billion 64-bit integer operations
02. [CPU] 1 billion 64-bit floating-point operations
03. [CPU] Find primes up to 100 million using the Sieve of Eratosthenes
04. [CPU] Multiply two 2,048 × 2,048 matrices
05. [CPU] Render a 4,096 × 4,096 Mandelbrot image
06. [Algorithms] Sort 10 million random integers
07. [Algorithms] Perform 10 million binary searches
08. [Algorithms] Run Dijkstra's algorithm on one graph with 1 million nodes, 5 million directed
    edges, and 100 fixed source–destination pairs
09. [Algorithms] A* pathfinding
10. [Algorithms] Breadth-first and depth-first graph traversal
11. [Algorithms] 10 million hash table insertions and lookups
12. [Memory] Sequential reads and writes over 1 GB
13. [Memory] Random memory access
14. [Memory] 10 million allocation and deallocation cycles
15. [Memory] Traverse a large array
16. [Memory] Copy 1 GB of memory
17. [Data] Parse 100 MB of JSON
18. [Data] Serialize a dataset to 100 MB of JSON
19. [Data] Aggregate 10 million CSV rows
20. [Data] Search 1 GB of text
21. [Data] Regular expression search
22. [Data] Compress and decompress data
23. [Images and video] Apply a Gaussian blur to a 4K image
24. [Images and video] Convert a 4K image to grayscale
25. [Images and video] Apply Sobel edge detection to a 4K image
26. [Images and video] Resize a 4K image
27. [Images and video] Process 300 consecutive frames
28. [Files and networking] Sequentially read and write a 1 GB file
29. [Files and networking] Random file reads
30. [Files and networking] Serve HTTP requests
31. [Files and networking] Run a TCP echo server
32. [Parallel] Matrix multiplication
33. [Parallel] Sorting
34. [Parallel] Image processing
35. [Parallel] Data aggregation

For ID 08, use positive integer weights, identical directed edges and a fixed query list. In
Track A, use CSR adjacency, a binary min-heap ordered by (distance, node ID), and stop when the
destination is settled. Time all 100 queries together, including workspace resets and path
reconstruction. Exclude graph loading, tracing, and validation. Check distances and path costs
against an independent reference.

For parallel workloads, test 1, 2, 4, 8, 16, and 32 threads where the hardware allows. Report
each thread count separately.

Section 4. Measurement protocol

- Perform at least 10 warm-up runs per configuration. Exclude them from the measured samples.
- Aim for 100 independent timed runs per configuration. For long workloads, run at least 10
  trials and explain any reduction.
- Randomize and interleave the execution order of the three languages in each round.
- Use a high-resolution monotonic clock. Cross-check with the same external measurement tool
  where possible.
- Exclude installation, compilation, input generation, logging, and result printing. Separate
  initialization from the timed operation. Include I/O when it is the operation under test.
- Avoid unnecessary timing calls inside algorithms. For example, time the full path search
  without timestamping each visited node.
- Batch very short operations until timer overhead is negligible. Record the batch size and
  time per operation. Use identical batch sizes across languages. Count each independent batch
  as one observation.
- Separate cold-cache and warm-cache file tests. Document how cache state was established.
- Use the same network load generator, concurrency, and request payloads. Identify CPU, GPU,
  disk, and network bottlenecks.
- Retain all raw observations. Document failed runs and explain any exclusions.

Section 5. Correctness and optimization checks

- Verify equivalent results across all three implementations. Compare checksums for
  deterministic integer and byte outputs. Define floating-point tolerances before running the
  tests.
- Consume outputs outside the timed section to prevent dead-code elimination. Use runtime
  inputs to avoid constant folding of the benchmark. Never precompute or hard-code answers.
- Inspect generated assembly when necessary. Check SIMD auto-vectorization and record relevant
  differences.
- Avoid undefined behavior in C++. Do not selectively bypass safety checks in one language.
- Invalidate mismatched results, fix the implementation, and rerun the affected comparison.

Section 6. Metrics

Use median elapsed time as the primary metric. For each configuration, report the following
where available.

- Sample count, minimum, maximum, mean, median, standard deviation, P95, P99, and a 95%
  confidence interval for the median
- Peak resident memory (RSS), CPU utilization, CPU cycles, retired instructions, instructions
  per cycle (IPC), cache misses, and branch misses
- Memory bandwidth and throughput in operations or units per second

State how confidence intervals were computed. Report P95 only with at least 20 independent
samples and P99 only with at least 100. Flag unstable tail estimates. Mark unavailable hardware
counters as N/A. Never estimate missing measurements.

Section 7. Report and visualizations

Write the results and final report in Korean unless the user requests another language. Show
elapsed times in ns, µs, ms, or seconds. Use minutes for longer runs. Keep the same units and a
common zero-based axis for all three languages within each chart. Shorter bars indicate faster
execution.

Use red for Blood, orange for Rust, and blue for C++. Label each bar with the language and
measured time.

For each workload, show a horizontal bar chart and a table with columns for workload, Blood,
Rust, C++, and verdict. Highlight the lowest observed median. Distinguish it from a
statistically supported winner.

Use complete randomized rounds for paired comparisons. Resample whole rounds 10,000 times with
a recorded seed. For each pair, compute a 95% bootstrap interval for the ratio of median times.
Within each workload configuration, use Bonferroni-adjusted intervals (approximately 98.33% for
three pairs) for verdicts. Declare a winner only if its upper time-ratio bound against each
rival is below 1. Otherwise report "inconclusive". Do not infer equivalence from uncertainty.
Label these verdicts as per-configuration findings.

Include charts for all workloads, CPU computation, algorithms, memory, data processing, image
processing, networking, thread scaling, peak RSS, and runtime distributions with confidence
intervals.

Section 8. Overall comparison

- Use each workload's median. Summarize only comparable, validated runs shared by all three
  languages. List omitted workloads and explain why.
- For each workload, divide each language's median time by the corresponding C++ median time.
  Combine ratios using geometric means. Never add raw durations across unrelated workloads.
- Give categories equal weight. Combine variants within each workload first, then workloads
  within each category, then categories within each track.
- For a complete suite, show the overall result as an equivalent duration on a 100-second C++
  baseline. Label it as a normalized time derived from measurements. Keep it separate from
  observed wall-clock times.
- Report wins, losses, and inconclusive comparisons separately for each language. Exclude
  missing or invalid cases from verdict counts. State the decision rule and distinguish
  measurable differences from noise.
- Explain performance differences using evidence from profiling, counters, or generated code.
  Label unresolved causes as hypotheses.

Section 9. Deliverables

Provide a reproducible project with the following structure.

benchmark/
├── blood/
├── rust/
├── cpp/
├── datasets/
├── scripts/
├── results/
│   ├── raw_results.csv
│   ├── summary.csv
│   └── environment.json
├── charts/
├── dashboard.html
├── report.md
├── README.md
└── run_all.sh

Include the complete source code, dataset generation instructions, raw measurements, an
interactive HTML dashboard, and the final report. Include the input manifest, validation status,
configuration IDs, round numbers, execution order, and elapsed nanoseconds in the saved
artifacts. Document prerequisites and make the entire suite reproducible with one command.

bash run_all.sh

Section 10. Integrity requirements

- Prioritize objectivity and reproducibility. Do not assume a winner.
- Use only measurements from the current experiment. Never substitute published benchmarks,
  estimates, synthetic results, or arbitrary scores for missing data.
- Mark unsupported Blood features as N/A. Apply the same rule to Rust and C++. Attempt to
  resolve installation and execution failures, then document any remaining blockers precisely.
- If resources are insufficient, scale the workload down equally for all three languages and
  record every change.
- Compile, run, and verify the implementations. Deliver the measured results alongside the
  benchmark code.
```
