# 2026-03-22 - Open WebUI + Ollama on DGX Spark

## Overview

I got Open WebUI running on the DGX Spark. It had already been installed previously, so this was mainly a test of model loading, memory usage, power draw, temperatures, and long-context performance.

## Memory Usage

The 120B model used about 58% of total system memory, which was approximately 75.1GB.

After the model finished responding, memory usage stayed around 75.1GB instead of dropping back down.

## CPU Usage

CPU usage appeared to be limited mostly to one core during high-compute tasks, according to HTOP.

## Power and Temperatures

During normal inference, temperatures stayed around 55°C, and power usage was around 35W.

After inference finished, power quickly dropped back to around 10W, and the system settled around 48°C.

## GPU Usage

While prompting, GPU utilization reached around 95%, according to the DGX Dashboard.

## Long-Context Test

I tested the model with a full movie script. The model handled the input, and memory usage only increased from 75.1GB to about 77.06GB.

Power usage increased to 83W, and temperatures reached around 80°C. Processing the longer input took noticeably more time.

The GPU clock stayed around 2.359GHz during the test.

## Test 2: Terminator 1, 2, and 3 Script Summary

Before the model loaded, memory usage was around 4GB, power was around 3W, and temperatures were around 48°C.

Once the prompt started processing, memory jumped to 75.6GB, power increased to 74W, and temperatures rose to 72°C.

Peak readings during this test:

- GPU utilization: 96%
- Peak power: 87W
- Peak temperature: 80°C
- Peak memory usage: 78.3GB

GPU usage dipped after running for a while. It is unclear whether this was due to temperature, scheduling, or another bottleneck.

The model did not successfully process the full prompt during this test.

## Qwen 3.5 122B Test

Qwen 3.5 122B used significantly more memory than the previous 120B model. Memory usage reached about 103.18GB while computing.

Peak GPU utilization was around 96%.

During computation, power reached around 80W, and temperatures reached around 80°C.

After the model started generating the response, power dropped to around 36W, and temperatures settled around 67°C.

Qwen 3.5 122B successfully completed the long-context prompt that the previous 120B model was not able to finish.