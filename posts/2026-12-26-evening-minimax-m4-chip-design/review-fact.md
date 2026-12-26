# Fact review, round 2: PASS

Source opened with scripts/article.mjs (https://minimax.io/blog/eda-chip-design). Title matches the published title (Dec 22, 2026).

Checked and matching: cover "6% to 88.7%" (M3 6.0% in June, M4 88.7% in December, single-attempt pass rate on Analog Design Bench). Slide 1 (M4, Chinese EDA tools, RTL to physical layout, million-gate accelerator). Slide 2 (about 4.275M gates, 7.406M with memory macros, 55 nm, two FPGA platforms, 100 MHz, 49.2M stimuli, bit-for-bit identical). Slide 3 (M3.1-Flash 24.0% in October; the benchmark was built by MiniMax's 10x Team with 12 institutions). Slide 4 (up to 7.86x, RTX PRO 6000 Blackwell, 32K context, same latency, cannot be directly generalized). Slide 5 (full-chip physical implementation and tapeout signoff are future work; engineers define the top-level architecture). Caption and threads_caption match.

Minor notes, no fix required:
- The cover and the "6% to 88.7%" framing compare different models (M3, M3.1-Flash, M4). The slide 3 body says so, and "SAYS" keeps the hedge on the cover.
- "Nothing was sent to a factory" and "none independently verified" are the writer's inferences. They are consistent with the article, which lists tapeout as future work.
