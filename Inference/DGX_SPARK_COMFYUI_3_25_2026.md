# Stable Diffusion Testing Notes

## Stable Diffusion Settings

Initial test settings:

- Resolution: 512x512
- Steps: 20
- CFG: 8.0
- Sampler: Euler
- Scheduler: Normal
- Denoise: 1.00
- Batch size: 1

The first 512x512 image generation took **3.88 seconds**.

## System Usage

During testing, the OS used around **2.89GB** of memory.

The model used around **5.03GB of VRAM**.

GPU utilization briefly reached **95%**, but only for a short period.

## Quick Observations

After the model was loaded, generation became much faster.

The first run took **3.88 seconds**, but after the model was already loaded, the same type of prompt completed in around **1.28 seconds**.

Model component sizes:

- Base model: 1.12GB
- AutoEncoderKL: 1.1GB
- SDClipModel: 1.13GB

## OS Information

```txt
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble