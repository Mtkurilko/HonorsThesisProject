# Post-Quantum Cryptography in Practice

This is the code, data, paper, and poster for my Honors Thesis at Marist University. The full title is *Post-Quantum Cryptography in Practice: Benchmarking, Protocol Integration, and Migration Strategy for Real Systems*, and my thesis mentor was Dr. Joseph Kirtland.

- Paper: [`paper/paper.pdf`](paper/paper.pdf)
- Poster: [`poster/Kurilko_Honors_Thesis_Poster.pdf`](poster/Kurilko_Honors_Thesis_Poster.pdf)

## What this is about

Almost everything we do online (banking, messaging, logging in, installing updates) is protected by RSA and elliptic-curve cryptography. A large enough quantum computer could break both. That computer doesn't exist yet, but data that gets recorded today could be decrypted later, so the switch to quantum-resistant algorithms has to start before it shows up.

In 2024 NIST standardized replacements: ML-KEM (FIPS 203) for setting up shared keys and ML-DSA (FIPS 204) for signatures. I wanted to know what it actually costs to swap them into a real system. Not just "which algorithm is fastest," but where the cost shows up, whether it matters once an app is doing real work, and what a sensible migration plan looks like.

So I built a small benchmarking framework in Python that runs the same tests with old and new algorithms side by side, and then used the results to put together a phased migration roadmap.

## What's in here

```
crypto/       RSA, ECC, ML-KEM (Kyber), ML-DSA (Dilithium), and a hybrid ECC + ML-KEM
              key exchange, all behind one shared interface so they can be swapped
benchmarks/   timing, size, and memory measurements, plus the main experiment runner
workloads/    a simulated messaging app, a file transfer, and a TLS-style handshake
analysis/     scripts that turn the CSV results into graphs
results/      the raw and summary CSVs from the final run, plus generated graphs
paper/        the thesis (Markdown source, LaTeX template, references, build script)
poster/       the 48" x 36" exhibit poster and the script that builds it
```

The three-layer split (crypto, benchmarks, workloads) was on purpose. It let me change the algorithm without touching the workload code, which is basically the "crypto-agility" idea that the migration roadmap is built around.

## What I tested

- **Key exchange:** RSA-2048, ECDH on P-256, ML-KEM-512, and a hybrid of ECDH + ML-KEM
- **Signatures:** ECDSA on P-256 vs. ML-DSA-44
- **Workloads:** 1,000 messaging sessions of 1,000 messages each (one handshake reused across six sessions), and 100 transfers of a 5 MB file

Microbenchmarks were run 1,000 times each. Everything ran on one machine (Apple M4 Pro, macOS 15.7, Python 3.11.2).

## Results in short

| What | Result |
|---|---|
| ML-KEM handshake vs. ECDH | about **3.8x faster** (0.052 ms vs. 0.195 ms) |
| Bytes sent per handshake | ML-KEM **1,568 B**, hybrid **1,940 B**, ECDH **356 B** |
| Hybrid vs. ECDH latency | about **1.3x** (0.251 ms) |
| ML-DSA vs. ECDSA verify | about the **same** (0.042 ms vs. 0.040 ms) |
| ML-DSA vs. ECDSA sign | about **8.5x slower** |
| ML-DSA signature size | **2,420 B** vs. 71 B (34x larger) |
| Handshake share of messaging time | ML-KEM **0.03%**, hybrid **0.14%**, RSA **16.4%** |
| File transfer throughput | about **42 Mbps** for every algorithm |

The short version: the post-quantum algorithms are already fast enough. The real costs are bigger keys and signatures, and the engineering work of migrating without breaking things. Once a session is set up and reused, the post-quantum handshake barely shows up at all.

One honest note: an earlier version of the signature benchmark passed the ML-DSA verify arguments in the wrong order, so it was timing a rejected signature and made verification look 47x faster than it is. That's fixed now (the benchmark checks that the signature actually verifies before timing it), and all the numbers above come from the corrected rerun.

## Limitations

This is a comparison between algorithms, not a prediction of how a live system will behave:

- Everything runs in one process with no real network, so bigger handshakes never cost any transmission time here.
- The messaging and file-transfer workloads use a simple SHA-256 based stream cipher instead of something like AES-GCM, which makes the handshake look smaller in proportion than it would in production.
- Each RSA handshake generates a fresh 2048-bit key, which makes RSA look worse than it would with a long-term key.
- ML-KEM-512 and P-256 are lighter than what most real TLS deployments use today (ML-KEM-768 with X25519).

The paper goes into these in more detail, along with what I'd do next (network emulation, AES-GCM, heavier parameter sets, more hardware).

## Running it yourself

You'll need Python 3.11.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the full experiment from the repo root. It asks how many runs you want; I used 1,000 runs, 100 file transfers, and included the hybrid. At those settings it takes several minutes.

```bash
python benchmarks/run_refined_experiments.py
```

That writes `results/refined_experiment_summary.csv` and `results/refined_experiment_raw.csv`. To make the graphs:

```bash
python analysis/export_vector_plots.py   # general graphs in results/graphs/
python analysis/paper_figures.py         # the figures used in the paper
```

To rebuild the paper you need `pandoc`, `pandoc-crossref`, and a LaTeX install with `pdflatex`:

```bash
cd paper && ./build.sh
```

The poster is an HTML page printed to PDF with Google Chrome (it expects Chrome in the default macOS location):

```bash
python3 poster/build_poster.py
```

## Thanks

Thank you to Dr. Joseph Kirtland for his support throughout this project, from explaining the core math to helping me shape the direction of the paper, and to the Marist Honors Program.
