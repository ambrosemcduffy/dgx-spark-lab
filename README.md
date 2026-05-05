# DGX Spark Lab

Notes, benchmarks, and experiments from running 
inference workloads on dual NVIDIA DGX Sparks.

## Hardware
- 2x NVIDIA DGX Spark (1x Founders Edition, 1x MSI)
- ConnectX-7 QSFP interconnect, 22.9 GB/s measured
- 256GB combined unified memory

## Contents

### Inference Stacks
- [TensorRT-LLM Small Office - Llama-3.1-8B-Instruct-NVFP4](./Inference/TensorRT_Small_Office.md)
- [vLLM single Spark - Llama 70B NVFP4](./Inference/2026_03_28_vLLM_inference.md)
- [OpenWebUI Multiple Scripts benchmarking](./Inference/2026_03_22_openWebUINotes.md)
- [SGLang, vLLM, TensorRT Comparison notes](./Inference/2026_04_04_TensorRTLLM_SGLang_NIM.md)


## About

I'm Ambrose McDuffy — ML engineer and technical artist 
working at the intersection of AI and creative pipelines. 
This repo is my open lab notebook for everything I learn 
running these machines.

[ambrosemcduffy.com](https://ambrosemcduffy.com)