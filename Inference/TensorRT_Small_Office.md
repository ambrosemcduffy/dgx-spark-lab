# TensorRT-LLM on NVIDIA DGX Spark: Stability and Small-Office Serving Benchmarks

This note documents my testing of TensorRT-LLM on an NVIDIA DGX Spark using `nvidia/Llama-3.1-8B-Instruct-NVFP4` inside the `nvcr.io/nvidia/tensorrt-llm/release:1.2.0rc6` container.

My goal was to solve two practical problems:

1. Fix garbled or degraded chat responses.
2. Find the fastest stable serving setup for a small office environment with only 1–3 users.

I treated the work as both a correctness investigation and a performance tuning exercise.

---

## Test Environment

| Item | Value |
|---|---|
| Hardware | NVIDIA DGX Spark |
| Model | `nvidia/Llama-3.1-8B-Instruct-NVFP4` |
| Container | `nvcr.io/nvidia/tensorrt-llm/release:1.2.0rc6` |
| Serving stack | TensorRT-LLM / `trtllm-serve` |
| Benchmark tool | `trtllm-bench` |
| Main benchmark shape | 512 input tokens / 256 output tokens |
| Target deployment | Small office, roughly 1–3 users |

One important detail from the logs: these tests were using the PyTorch backend path inside TensorRT-LLM rather than a separately built TensorRT engine. That matters when interpreting the numbers.

---

## Initial Problem: Degraded Output

I started from a serving setup that used:

- Chunked prefill enabled
- Overlap scheduling enabled
- Aggressive memory settings
- Fairly large runtime limits

Early generations were clearly broken. The model would often start normally, then drift into nonsense, multilingual fragments, or token soup. This looked more like runtime instability than ordinary creative output.

My working suspicion was that the issue came from a combination of:

- Aggressive scheduling
- Chunked prefill interactions
- Memory pressure
- Sampling settings that made instability more visible

---

## Temperature and Output Quality

Temperature had a major effect on quality.

Higher temperature made degradation much easier to trigger. Lowering temperature immediately improved answer quality and consistency. I do not think temperature was the original root cause of the worst corruption, but it clearly amplified instability.

For practical use, lower temperatures produced cleaner responses and better answers, especially for coding and technical prompts.

---

## Benchmarking Method

After output quality improved, I moved into performance benchmarking with `trtllm-bench`.

I used synthetic fixed-shape datasets so I could compare settings fairly. Most tests used:

- 512 input tokens
- 256 output tokens

This removed much of the noise from variable prompt sizes and made throughput and latency comparisons cleaner.

---

## Baseline Performance

My early low-concurrency baseline was in the low-40 tokens/sec range. Later, I measured about **44 tokens/sec** in an offline benchmark.

That gave me a rough single-user ceiling for this stack.

---

## Concurrency Scaling Results

I then scaled concurrency and runtime batch size together to see how well the system packed work.

| Concurrency | Max Batch Size | Total Output Throughput | Per-User Throughput | Avg. Latency | Notes |
|---:|---:|---:|---:|---:|---|
| 1 | Low-concurrency baseline | ~44 tok/s | ~44 tok/s | — | Offline benchmark ceiling |
| 4 | 8 | ~166–167 tok/s | ~41–42 tok/s | ~6.1 sec | Best small-office balance |
| 8 | 16 | ~298 tok/s | ~37 tok/s | — | Higher aggregate throughput, lower per-user speed |
| 12 | 24 | ~427 tok/s | ~35.6 tok/s | — | Strong scaling, but worse responsiveness |

The 4-way concurrency test was the first strong sign of a good operating point. It preserved near-single-user responsiveness while supporting multiple simultaneous users.

For my actual environment, this was more useful than chasing maximum aggregate throughput.

---

## Runtime Knob Testing

I A/B tested several runtime settings.

### Overlap Scheduler

Overlap scheduling helped slightly. It was not a major lever, but I kept it enabled in the final configuration because it gave a small improvement without harming stability in the later setup.

### Runtime Token Budget

I compared:

- `max_num_tokens=4096`
- `max_num_tokens=2048`

In the 4-user sweet spot, the results were basically a wash. The smaller token budget did not materially improve performance, so I stayed with `4096` because it left more room for real use.

### KV Cache Reuse

I tested KV cache block reuse on and off. In my synthetic benchmark runs, disabling block reuse produced the best result.

For this workload shape, simpler cache behavior was slightly better than trying to be clever with reuse.

---

## Best Benchmarked Small-Office Configuration

The best balanced benchmark result used:

| Setting | Value |
|---|---|
| Concurrency | 4 |
| Max batch size | 8 |
| Max runtime tokens | 4096 |
| Overlap scheduler | Enabled |
| Chunked prefill | Enabled |
| Free GPU memory fraction | 0.90 |
| Block reuse | Disabled |
| Partial reuse | Disabled |

Result:

| Metric | Value |
|---|---:|
| Total output throughput | ~167.18 tok/s |
| Per-user throughput | ~41.82 tok/s |
| Average latency | ~6122 ms |
| Benchmark shape | 512 input / 256 output |

This became my best balanced configuration because it stayed very close to single-user speed while still supporting multiple users cleanly.

---

## Live Serving Results

After benchmarking, I moved back to live serving with `trtllm-serve`.

At first, served speed was below the benchmark numbers, closer to **39 tok/s**. That was expected because live serving includes overhead that the offline benchmark does not fully capture, including:

- HTTP overhead
- Request parsing
- Streaming
- Tokenizer and chat template work
- Real request irregularity

The gap between benchmark and serving was around **7–12%**, which seemed normal.

I then tightened the serving configuration to better match the benchmark shape, especially by reducing `max_seq_len` from `8192` to `4096`. My actual office chat use case was not near an 8k context in normal use, and this change helped bring served speed closer to benchmark speed.

---

## Final Serving Configuration

The final serving setup used:

```bash
--max_batch_size 8 \
--max_num_tokens 4096 \
--max_seq_len 4096
```

Extra YAML configuration:

```yaml
free_gpu_memory_fraction: 0.90
enable_block_reuse: false
enable_partial_reuse: false
disable_overlap_scheduler: false
enable_chunked_prefill: true
cuda_graph_config:
  enable_padding: true
```

With this setup, served performance improved first to around **41 tok/s**, and eventually to about **43 tok/s**.

At that point, I was essentially at the practical ceiling for this stack in my real usage.

---

## Main Lesson: Batch Size Helps Concurrency, Not Single-User Speed

The biggest conceptual lesson was that higher batch size mainly helps concurrency scale. It does not magically make a single user much faster.

Increasing `max_batch_size` gave the scheduler room to batch concurrent requests more efficiently and improved aggregate throughput. But once concurrency got too high, per-user responsiveness fell.

Because my office has only 1–3 users, the right goal was not maximum total throughput. The right goal was near-single-user speed with enough headroom for a few simultaneous requests.

That is why the 4-concurrent / batch-8 region won, while the higher-concurrency runs were useful for understanding scaling but not ideal for production.

---

## Theoretical Decode Ceiling

I also estimated the theoretical decode ceiling with a simple bandwidth model:

```text
decode upper bound ≈ memory bandwidth / loaded model size
```

For this setup:

| Item | Value |
|---|---:|
| DGX Spark advertised memory bandwidth | ~273 GB/s |
| Loaded NVFP4 model weights in TensorRT-LLM logs | ~5.61 GB |
| Idealized upper bound | ~48.7 tok/s |
| Observed live result | ~43 tok/s |

Real efficiency is lower because of KV-cache traffic, runtime overhead, scheduling overhead, and serving overhead.

Given that, an observed live result around **43 tok/s** is very close to the practical ceiling for this path. I do not appear to be leaving much obvious performance on the table with the current backend and settings.

---

## Final Conclusion

I successfully solved both the correctness and performance issues for my real deployment scenario.

The original degraded output was fixed by backing away from unstable operating conditions and using more conservative generation settings. Serving performance was then tuned into the low-40 tok/s range, which appears to be near the practical limit for this model and hardware combination on the current stack.

The final configuration is not the absolute maximum aggregate throughput configuration. Instead, it is the best balance for a small office where per-user responsiveness matters more than serving a large number of concurrent users.
