# DGX Spark Lab

Notes, benchmarks, and experiments from running 
inference workloads on dual NVIDIA DGX Sparks.

## Hardware
- 2x NVIDIA DGX Spark (1x Founders Edition, 1x MSI)
- ConnectX-7 QSFP interconnect, 22.9 GB/s measured
- 256GB combined unified memory

## Contents

### Inference Stacks
- [TensorRT-LLM benchmarking for small office](./tensorrt-llm/...)
- [SGLang notes](./sglang/...)
- [vLLM single Spark - Llama 70B NVFP4](./vllm/...)
- [vLLM dual Spark - Qwen 397B Int4](./vllm/...)

### Networking
- [NCCL multi-node setup](./nccl/...)

### Quantization
- [NVFP4 quick reference](./quantization/...)
- [Int4 AutoRound on dual Sparks](./quantization/...)

## About

I'm Ambrose McDuffy — ML engineer and technical artist 
working at the intersection of AI and creative pipelines. 
This repo is my open lab notebook for everything I learn 
running these machines.

[ambrosemcduffy.com](https://ambrosemcduffy.com)